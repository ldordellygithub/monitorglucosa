# Runbook: Rotación de secretos, parámetros y credenciales

| Campo | Valor |
| --- | --- |
| Cuándo se usa | Rotación planificada, cambio del correo del propietario, expiración/renovación de sesión del colector o rotación urgente tras sospecha de exposición |
| Quién lo ejecuta | Titular / operador único (`ldordellygithub`) con perfil SSO `mg-admin` y sesión GitHub 2FA |
| Tiempo esperado | 5–15 minutos por secreto |
| Última prueba | Pendiente del primer despliegue real en AWS `us-east-1` |

## Antes de empezar

- Confirmar sesión temporal SSO activa (`mg-admin`, `us-east-1`) y que **no existen claves IAM estáticas** de usuario en la cuenta.
- Recordar el modelo de secretos de `monitorglucosa` (`tech.md`, `T-11`):
  - **BD (Lambda `api` y `migrator`):** no usan contraseña fija; autentican contra Aurora por **IAM (`rds-db:connect`)** con tokens firmados de 15 min.
  - **Contraseña maestra de Aurora (solo RDS Data API en `db_bootstrap.py`):** gestionada y rotada por AWS RDS en Secrets Manager (`manage_master_user_password = true`, prefijo `rds!cluster-...`).
  - **Correo propietario:** `SecureString` en SSM Parameter Store (`/monitorglucosa/prod/owner-email`).
  - **CI/CD (`deploy.yml`):** OIDC sin claves estáticas; los secretos del entorno `prod` en GitHub (`AWS_DEPLOY_ROLE_ARN`, `TF_STATE_BUCKET`) son solo identificadores sensibles (ADR 0008).
  - **Colector BLE y Web:** Cognito OAuth2 + PKCE; refresh tokens en `keyring` (colector, rotación automática en cada canje, validez máxima 30 d).

## Pasos

### 1. Forzar rotación de la contraseña maestra de Aurora (Secrets Manager gestionado por RDS)

1. Obtener el ARN del secreto gestionado por RDS sin mostrar su contenido:

```bash
MASTER_SECRET_ARN="$(terraform -chdir=infra/terraform output -raw master_secret_arn)"
aws secretsmanager describe-secret \
  --region us-east-1 \
  --secret-id "${MASTER_SECRET_ARN}" \
  --query '{RotationEnabled:RotationEnabled,LastRotatedDate:LastRotatedDate}' \
  --output table
```

2. Iniciar rotación inmediata (no interrumpe `mg_api` ni `mg_migrator`, que usan IAM Auth):

```bash
aws secretsmanager rotate-secret \
  --region us-east-1 \
  --secret-id "${MASTER_SECRET_ARN}"
unset MASTER_SECRET_ARN
```

### 2. Actualizar el correo del propietario (`/monitorglucosa/prod/owner-email`)

1. Escribir el nuevo valor en SSM sin dejarlo en el historial de shell:

```bash
read -r -p "Nuevo correo del propietario: " OWNER_EMAIL
aws ssm put-parameter \
  --region us-east-1 \
  --name /monitorglucosa/prod/owner-email \
  --type SecureString \
  --value "${OWNER_EMAIL}" \
  --overwrite
unset OWNER_EMAIL
```

2. Aplicar el cambio de infraestructura vía un despliegue normal en GitHub Actions (`workflow_dispatch` sobre `deploy.yml` en `main` con aprobación manual en `prod`) para actualizar la suscripción de SNS (`monitorglucosa-alarms`) y las notificaciones de AWS Budgets (`monitorglucosa-monthly-budget`).
3. Confirmar el correo de suscripción de SNS en la nueva bandeja de entrada.

### 3. Revocar y rotar sesiones/tokens de Cognito (web y colector)

1. Localizar el ID del User Pool `monitorglucosa-users`:

```bash
POOL_ID="$(aws cognito-idp list-user-pools --region us-east-1 --max-results 20 --query "UserPools[?Name=='monitorglucosa-users'].Id | [0]" --output text)"
```

2. Invalidar inmediatamente todos los refresh tokens emitidos del titular (los access tokens ya emitidos expiran como máximo en 60 min):

```bash
read -r -p "Correo de usuario Cognito a cerrar sesión global: " COGNITO_USER
aws cognito-idp admin-user-global-sign-out \
  --region us-east-1 \
  --user-pool-id "${POOL_ID}" \
  --username "${COGNITO_USER}"
unset POOL_ID COGNITO_USER
```

3. Borrar el refresh token antiguo del almacén seguro local (`keyring`) del colector y volver a autenticar con PKCE + MFA TOTP.

### 4. Actualizar identificadores del entorno `prod` en GitHub (solo si cambia cuenta o bucket)

```bash
read -r -s -p "AWS_DEPLOY_ROLE_ARN: " DEPLOY_ROLE_ARN && echo
read -r -s -p "TF_STATE_BUCKET: " TF_STATE_BUCKET && echo
gh secret set AWS_DEPLOY_ROLE_ARN --env prod --body "${DEPLOY_ROLE_ARN}"
gh secret set TF_STATE_BUCKET --env prod --body "${TF_STATE_BUCKET}"
unset DEPLOY_ROLE_ARN TF_STATE_BUCKET
```

## Verificación

- **Secrets Manager:** `aws secretsmanager describe-secret` muestra `LastRotatedDate` actualizado y `db_bootstrap.py` (en el siguiente despliegue) ejecuta sin error.
- **SSM / SNS:** `aws sns list-subscriptions-by-topic` muestra la nueva suscripción en estado confirmado (no `PendingConfirmation`).
- **Cognito:** intentar renovar con el refresh token anterior devuelve error de revocación y un nuevo inicio de sesión en Hosted UI exige contraseña + MFA TOTP.

## Vuelta atrás

- **Secrets Manager:** si una rotación gestionada falla, RDS mantiene automáticamente la versión `AWSCURRENT` válida sin pérdida de acceso.
- **SSM `/monitorglucosa/prod/owner-email`:** restaurar el correo previo con `aws ssm put-parameter --overwrite` y relanzar `deploy.yml` para recuperar la suscripción SNS anterior.
- **Cognito:** `admin-user-global-sign-out` no bloquea la cuenta; basta con volver a iniciar sesión con MFA TOTP para emitir tokens nuevos.
