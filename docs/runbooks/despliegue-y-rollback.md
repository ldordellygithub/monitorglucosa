# Runbook: Despliegue controlado y rollback

| Campo | Valor |
| --- | --- |
| Cuándo se usa | En cada cambio fusionado a `main` que toca `backend/`, `infra/`, `scripts/` o `.github/workflows/deploy.yml`, o ante un despliegue fallido que requiera volver a un digest anterior en ECR |
| Quién lo ejecuta | Titular / operador único (`ldordellygithub`) con aprobación manual en GitHub (`prod`) y perfil SSO `mg-admin` en emergencias |
| Tiempo esperado | 10–20 minutos (rollback manual < 15 min; holgado dentro del RTO ≤ 24 h) |
| Última prueba | Pendiente del primer despliegue real en AWS `us-east-1` (`scripts/tests/test_deploy.py` verificado offline con 39/39 pruebas en verde el 2026-12-02) |

## Antes de empezar

- Confirmar que estamos **fuera de la ventana crítica diaria** (`20:00–23:00` COT) y fuera de las **48 h previas a una consulta médica** (salvo emergencia de seguridad).
- Para despliegue normal: cuenta GitHub `ldordellygithub` con 2FA activo y aprobación pendiente en el entorno `prod` (`G-2`).
- Para rollback manual desde local: AWS CLI v2, Terraform `1.16.6`, `uv 0.13.5` y sesión temporal SSO activa:

```bash
aws sso login --profile mg-admin
export AWS_PROFILE=mg-admin
export AWS_REGION=us-east-1
aws sts get-caller-identity --query Account --output text >/dev/null
```

## Pasos

### A. Despliegue normal (vía GitHub Actions `deploy.yml`)

1. Confirmar que el job `build` de `.github/workflows/deploy.yml` terminó en verde sobre el commit esperado de `main`:

```bash
gh run list --workflow deploy.yml --branch main --limit 3
```

2. Revisar en **GitHub → Actions → deploy → Review deployments** que el commit coincide con `git rev-parse origin/main` y aprobar el entorno `prod`.
3. Seguir la ejecución en vivo y confirmar que el log no filtra ID de cuenta, ARNs, bucket ni secretos (ADR 0008):

```bash
gh run watch
```

4. Si `scripts/deploy.py` falla durante Fase 2 o `smoke_test.py`, **revisar primero si el rollback automático a `D_prev` ya se ejecutó** (el log indicará `rolled_back=True` y dejará `monitorglucosa-api` en el digest anterior).

### B. Rollback manual a un digest anterior en ECR

Usar únicamente si el rollback automático no se completó o si una regresión se detecta minutos u horas después de un despliegue exitoso.

1. Inicializar Terraform contra el backend remoto S3 (sin imprimir el nombre del bucket en logs compartidos):

```bash
ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
TF_STATE_BUCKET="monitorglucosa-tfstate-${ACCOUNT_ID}"
terraform -chdir=infra/terraform init -input=false -backend-config="bucket=${TF_STATE_BUCKET}"
```

2. Consultar el digest actual desplegado y listar las últimas imágenes disponibles en ECR (`monitorglucosa-api`, retención de 10 imágenes):

```bash
terraform -chdir=infra/terraform output -raw api_image_digest
aws ecr describe-images \
  --region us-east-1 \
  --repository-name monitorglucosa-api \
  --query 'reverse(sort_by(imageDetails, &imagePushedAt))[0:5].{pushed:imagePushedAt,tags:imageTags,digest:imageDigest}' \
  --output table
```

3. Elegir el `sha256:...` estable anterior (`ROLLBACK_DIGEST`) y aplicarlo sobre `api` y `migrator` con Terraform:

```bash
ROLLBACK_DIGEST="sha256:<pegar-64-hex-de-ecr>"
terraform -chdir=infra/terraform plan \
  -var="api_image_digest=${ROLLBACK_DIGEST}" \
  -var="migrator_image_digest=${ROLLBACK_DIGEST}"

terraform -chdir=infra/terraform apply \
  -var="api_image_digest=${ROLLBACK_DIGEST}" \
  -var="migrator_image_digest=${ROLLBACK_DIGEST}"
```

4. Esperar a que la Lambda `monitorglucosa-api` quede activa:

```bash
aws lambda wait function-updated-v2 \
  --region us-east-1 \
  --function-name monitorglucosa-api
```

5. *(Solo si el cambio fallido incluyó una migración incompatible hacia atrás)*: seguir la política de migraciones de `tech.md` (todas las migraciones nuevas deben ser compatibles hacia atrás durante la transición; si un esquema quedó inconsistente y no basta `alembic downgrade -1`, restaurar desde PITR siguiendo `docs/runbooks/restauracion-aurora-y-supresiones.md`).

## Verificación

- Ejecutar la prueba de humo oficial (verifica `GET /health/ready` firmado con SigV4 → `200` y `GET /api/v1/me` sin token → `401`):

```bash
API_ENDPOINT="$(terraform -chdir=infra/terraform output -raw api_endpoint)"
uv --directory scripts run python smoke_test.py \
  --api-endpoint "${API_ENDPOINT}" \
  --region us-east-1
unset ACCOUNT_ID TF_STATE_BUCKET ROLLBACK_DIGEST API_ENDPOINT
```

- Confirmar salida `[smoke_test] ok ready_status=200 ... unauth_status=401`.
- Comprobar que las alarmas `monitorglucosa-api-errors` y `monitorglucosa-apigateway-5xx` permanecen en estado `OK`.

## Vuelta atrás

- Si el digest elegido para el rollback también falla `smoke_test.py`, repetir el bloque B seleccionando el digest previo en la tabla de ECR (hasta 10 versiones disponibles).
- Si la causa es de datos o esquema en Aurora y no del contenedor, congelar despliegues y pasar a `docs/runbooks/restauracion-aurora-y-supresiones.md`.
