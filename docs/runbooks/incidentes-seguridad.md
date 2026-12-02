# Runbook: Playbook de respuesta a incidentes de seguridad

| Campo | Valor |
| --- | --- |
| Cuándo se usa | Sospecha o confirmación de secreto/dato clínico filtrado en Git o logs, robo/pérdida del portátil del colector o del teléfono MFA, o actividad anómala en CloudTrail / Cognito / API Gateway |
| Quién lo ejecuta | Titular / operador único (`ldordellygithub`) con cuenta administrativa SSO (`mg-admin`) o usuario raíz solo en emergencias de cuenta |
| Tiempo esperado | Contención inicial < 15 minutos; erradicación y rotación < 1 hora |
| Última prueba | Pendiente de revisión de mesa tras el primer despliegue real en AWS `us-east-1` |

## Antes de empezar

- Prioridad innegociable del producto (`product.md`): **`Integridad > Pérdida > Filtración > Indisponibilidad`**. Ante duda de acceso indebido, **contener primero** (cortar sesiones/tráfico) antes de investigar.
- Preparar sesión administrativa temporal (`mg-admin`, `us-east-1`) desde un equipo de confianza:

```bash
aws sso login --profile mg-admin
export AWS_PROFILE=mg-admin
export AWS_REGION=us-east-1
```

## Pasos

### Escenario A: Secreto, credencial o dato clínico real filtrado en Git o logs públicos

1. **Contener y rotar primero (asumir compromiso inmediato si llegó a GitHub público):**
   - Si fue un token de Cognito: ejecutar `admin-user-global-sign-out` (ver `docs/runbooks/rotacion-secretos-y-credenciales.md#3`).
   - Si fue una credencial AWS o contraseña: revocar la sesión/rol inmediatamente en IAM o forzar `aws secretsmanager rotate-secret` (ver `docs/runbooks/rotacion-secretos-y-credenciales.md#1`).
   - Si fue un dato de salud o identificador sensible en un log de GitHub Actions: eliminar el log/artefacto del run en GitHub (`gh api -X DELETE repos/ldordellygithub/monitorglucosa/actions/runs/<RUN_ID>/logs`).
2. **Auditar el repositorio local para confirmar alcance:**

```bash
gitleaks detect --source . --no-banner --redact
```

3. **Erradicar del historial de Git** si el secreto o dato clínico quedó en un commit: crear una rama limpia o reescribir con `git filter-repo` (coordinado con el ruleset de `main`), verificar de nuevo con `gitleaks` y contactar a GitHub Support para purgar vistas cacheadas si afectó a un repositorio público.
4. **Añadir una prueba o regla** (`.gitleaks.toml`, `pre-commit` o test en `backend/tests/`) que impida la recurrencia.

### Escenario B: Robo o pérdida del portátil del colector BLE o del teléfono con MFA

1. **Cortar inmediatamente el acceso del colector y de la web en Cognito:**

```bash
POOL_ID="$(aws cognito-idp list-user-pools --region us-east-1 --max-results 20 --query "UserPools[?Name=='monitorglucosa-users'].Id | [0]" --output text)"
read -r -p "Correo de usuario Cognito: " COGNITO_USER
aws cognito-idp admin-user-global-sign-out \
  --region us-east-1 \
  --user-pool-id "${POOL_ID}" \
  --username "${COGNITO_USER}"
```

2. Si el portátil perdido además tenía sesión GitHub o SSO activa:
   - Revocar la sesión/dispositivo en **GitHub → Settings → Sessions / SSH & GPG keys / Tokens**.
   - Revocar sesiones activas en **AWS IAM Identity Center** para el usuario administrador.
3. Si se perdió el teléfono con la app TOTP:
   - Recuperar el acceso a AWS/GitHub usando los códigos de recuperación almacenados de forma segura fuera del teléfono, registrar un nuevo autenticador TOTP y revocar el dispositivo anterior.
   - En Cognito, si fuera necesario reiniciar MFA del titular, usar el perfil administrativo SSO y volver a enrolar TOTP en Hosted UI (`mfa_configuration = "ON"`).
4. Recordar que los respaldos locales de las 451 lecturas del GD50 deben residir siempre en volumen cifrado del sistema operativo (`product.md`), mitigando lectura sin clave.

### Escenario C: Actividad sospechosa o acceso indebido en AWS / API Gateway

1. **Inspeccionar eventos recientes en CloudTrail (últimos 90 días gratuitos, sin coste adicional):**

```bash
aws cloudtrail lookup-events \
  --region us-east-1 \
  --start-time "$(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --max-results 50 \
  --query 'Events[].{Time:EventTime,Name:EventName,User:Username,Source:EventSource}' \
  --output table
```

2. **Inspeccionar logs de acceso de API Gateway y errores de autorizador JWT:**

```bash
aws logs tail /aws/apigateway/monitorglucosa --region us-east-1 --since 24h --format short
```

3. **Contención inmediata según el origen:**
   - **Abuso sobre la API:** ejecutar `admin-user-global-sign-out` en Cognito; si es necesario bloquear temporalmente el acceso del cliente, deshabilitar el usuario en Cognito (`aws cognito-idp admin-disable-user --region us-east-1 --user-pool-id "${POOL_ID}" --username "${COGNITO_USER}"`).
   - **Sospecha sobre el pipeline OIDC (`monitorglucosa-deploy`):** revisar la política de confianza en `infra/terraform/modules/bootstrap/iam.tf` (debe exigir exactamente `repo:ldordellygithub/monitorglucosa:environment:prod`), comprobar los runs recientes de `deploy.yml` (`gh run list --workflow deploy.yml --limit 10`) y, si hay compromiso, desactivar temporalmente el entorno `prod` o la relación de confianza OIDC hasta auditar.
4. **Conservar evidencias (sin PII en Git)** y ejecutar el post-mortem ligero documentando causa raíz y controles nuevos.

## Verificación

- `gitleaks detect --source . --no-banner --redact` termina con 0 hallazgos.
- CloudTrail no muestra nuevas llamadas no autorizadas tras la contención.
- Las credenciales o tokens comprometidos ya devuelven `401` / `AccessDenied`.
- El servicio vuelve a pasar `smoke_test.py` (`200` / `401`) solo después de completar la rotación.

## Vuelta atrás

- Si se deshabilitó temporalmente al usuario en Cognito durante una contención (`admin-disable-user`), reactivarlo únicamente tras confirmar que el equipo/dispositivo está seguro y se rotaron contraseña y TOTP:

```bash
aws cognito-idp admin-enable-user \
  --region us-east-1 \
  --user-pool-id "${POOL_ID}" \
  --username "${COGNITO_USER}"
unset POOL_ID COGNITO_USER
```
