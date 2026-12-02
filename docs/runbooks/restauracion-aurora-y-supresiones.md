# Runbook: Restauración de Aurora PostgreSQL y reaplicación de supresiones

| Campo | Valor |
| --- | --- |
| Cuándo se usa | (1) Simulacro trimestral obligatorio (`REL09-BP04`, `REL13-BP03`), o (2) recuperación real ante corrupción, borrado accidental o pérdida del clúster `monitorglucosa-aurora` |
| Quién lo ejecuta | Titular / operador único (`ldordellygithub`) con perfil SSO `mg-admin` en `us-east-1` |
| Tiempo esperado | 25–45 minutos para simulacro en clúster temporal; 1–3 horas en recuperación completa (dentro de `RTO ≤ 24 h`, `RPO ≤ 24 h`) |
| Última prueba | Pendiente del primer despliegue real en AWS `us-east-1` (registrar fecha, duración cronometrada y resultado tras el primer simulacro) |

## Antes de empezar

- Verificar sesión temporal SSO activa en la cuenta dedicada de `monitorglucosa` (`us-east-1`):

```bash
aws sso login --profile mg-admin
export AWS_PROFILE=mg-admin
export AWS_REGION=us-east-1
aws sts get-caller-identity --query Account --output text >/dev/null
```

- Anotar hora de inicio (`START_EPOCH="$(date +%s)"`) para cronometrar el RTO real.
- Nunca restaurar ni abrir el servicio al tráfico real sin comprobar primero si existen registros pendientes en el **registro de supresiones en S3** (`tech.md#ciclo-de-vida-de-los-datos`, activo cuando existan datos clínicos y el bucket de informes/supresiones de fase 2–3).
- Nunca guardar resultados con datos clínicos reales en este repositorio.

## Pasos

### A. Simulacro trimestral no destructivo (clúster temporal)

1. Comprobar la ventana más reciente recuperable de `monitorglucosa-aurora` (`backup_retention_period = 7` días, cifrado con `aws/rds`):

```bash
aws rds describe-db-clusters \
  --region us-east-1 \
  --db-cluster-identifier monitorglucosa-aurora \
  --query 'DBClusters[0].{Status:Status,EarliestRestorableTime:EarliestRestorableTime,LatestRestorableTime:LatestRestorableTime,Encrypted:StorageEncrypted}' \
  --output table
```

2. Restaurar un **clúster temporal** por PITR (sin tocar producción) dentro de las mismas subredes privadas y grupo de seguridad:

```bash
RESTORE_CLUSTER="monitorglucosa-aurora-restore-test"
RESTORE_INSTANCE="monitorglucosa-aurora-restore-test-writer"
AURORA_SG_ID="$(aws rds describe-db-clusters --region us-east-1 --db-cluster-identifier monitorglucosa-aurora --query 'DBClusters[0].VpcSecurityGroups[0].VpcSecurityGroupId' --output text)"

aws rds restore-db-cluster-to-point-in-time \
  --region us-east-1 \
  --db-cluster-identifier "${RESTORE_CLUSTER}" \
  --source-db-cluster-identifier monitorglucosa-aurora \
  --use-latest-restorable-time \
  --db-subnet-group-name monitorglucosa-aurora-subnets \
  --vpc-security-group-ids "${AURORA_SG_ID}" \
  --enable-http-endpoint \
  --enable-iam-database-authentication \
  --serverless-v2-scaling-configuration MinCapacity=0,MaxCapacity=2,SecondsUntilAutoPause=300 \
  --tags Key=Environment,Value=prod Key=Project,Value=monitorglucosa Key=Owner,Value=ldordellygithub

aws rds wait db-cluster-available \
  --region us-east-1 \
  --db-cluster-identifier "${RESTORE_CLUSTER}"
```

3. Crear la instancia writer `db.serverless` en el clúster temporal y esperar disponibilidad:

```bash
aws rds create-db-instance \
  --region us-east-1 \
  --db-instance-identifier "${RESTORE_INSTANCE}" \
  --db-cluster-identifier "${RESTORE_CLUSTER}" \
  --db-instance-class db.serverless \
  --engine aurora-postgresql \
  --no-publicly-accessible \
  --tags Key=Environment,Value=prod Key=Project,Value=monitorglucosa Key=Owner,Value=ldordellygithub

aws rds wait db-instance-available \
  --region us-east-1 \
  --db-instance-identifier "${RESTORE_INSTANCE}"
```

4. Verificar integridad del esquema (versión de Alembic y roles `mg_api` / `mg_migrator`) usando **RDS Data API** (sin abrir puertos públicos ni bastiones):

```bash
RESTORE_CLUSTER_ARN="$(aws rds describe-db-clusters --region us-east-1 --db-cluster-identifier "${RESTORE_CLUSTER}" --query 'DBClusters[0].DBClusterArn' --output text)"
MASTER_SECRET_ARN="$(terraform -chdir=infra/terraform output -raw master_secret_arn)"

aws rds-data execute-statement \
  --region us-east-1 \
  --resource-arn "${RESTORE_CLUSTER_ARN}" \
  --secret-arn "${MASTER_SECRET_ARN}" \
  --database monitorglucosa \
  --sql "SELECT version_num FROM alembic_version;"

aws rds-data execute-statement \
  --region us-east-1 \
  --resource-arn "${RESTORE_CLUSTER_ARN}" \
  --secret-arn "${MASTER_SECRET_ARN}" \
  --database monitorglucosa \
  --sql "SELECT rolname FROM pg_roles WHERE rolname IN ('mg_api', 'mg_migrator') ORDER BY rolname;"
```

5. *(Cuando exista el registro de supresiones en S3, fases 2–3)*: comprobar las entradas de los últimos 8 días y reaplicar cualquier supresión posterior al instante restaurado antes de validar los conteos.
6. Calcular la duración total y registrarla en `docs/operations/readiness.md` (`ORR-6`) y en la tabla superior de este runbook (sin incluir ARNs ni IDs de cuenta).
7. **Destruir inmediatamente el clúster temporal** para evitar costes extra:

```bash
aws rds delete-db-instance \
  --region us-east-1 \
  --db-instance-identifier "${RESTORE_INSTANCE}" \
  --skip-final-snapshot

aws rds wait db-instance-deleted \
  --region us-east-1 \
  --db-instance-identifier "${RESTORE_INSTANCE}"

aws rds delete-db-cluster \
  --region us-east-1 \
  --db-cluster-identifier "${RESTORE_CLUSTER}" \
  --skip-final-snapshot

unset RESTORE_CLUSTER RESTORE_INSTANCE AURORA_SG_ID RESTORE_CLUSTER_ARN MASTER_SECRET_ARN
```

### B. Recuperación real ante desastre o corrupción de `monitorglucosa-aurora`

1. Detener el tráfico temporalmente si existe riesgo de escrituras sobre estado corrupto (p. ej. bajando temporalmente el throttling de HTTP API o revocando sesiones activas).
2. Ejecutar los pasos A.1–A.5 eligiendo el instante exacto `--restore-to-time` anterior al incidente (o `--snapshot-identifier` si el clúster fue eliminado y existe snapshot final `monitorglucosa-aurora-final`).
3. Reaplicar obligatoriamente el registro de supresiones de S3 (fases 2–3) y ejecutar el bootstrap SQL idempotente contra el clúster recuperado:

```bash
uv --directory scripts run python db_bootstrap.py \
  --cluster-arn "${RESTORE_CLUSTER_ARN}" \
  --secret-arn "${MASTER_SECRET_ARN}" \
  --database monitorglucosa \
  --region us-east-1
```

4. Reemplazar el identificador del clúster en AWS (renombrar el clúster dañado, renombrar el restaurado a `monitorglucosa-aurora`, importar/reconciliar el estado en Terraform si cambió `cluster_resource_id`) y ejecutar un despliegue controlado vía `deploy.yml` para refrescar `DATABASE_HOST` y permisos `rds-db:connect`.

## Verificación

- En simulacro: el comando `SELECT version_num FROM alembic_version;` devuelve la revisión esperada, `mg_api` y `mg_migrator` existen, el tiempo medido es `<< 24 h` y `aws rds describe-db-clusters --query 'DBClusters[].DBClusterIdentifier'` muestra únicamente `monitorglucosa-aurora`.
- En recuperación real: `uv --directory scripts run python smoke_test.py --api-endpoint "$(terraform -chdir=infra/terraform output -raw api_endpoint)" --region us-east-1` devuelve `ready_status=200` y `unauth_status=401`.

## Vuelta atrás

- En simulacro: borrar la instancia y el clúster temporal (`A.7`); producción no se vio afectada en ningún momento.
- En recuperación real: conservar el clúster anterior renombrado (sin borrarlo) hasta confirmar 24 h de operación estable y solo entonces eliminarlo con snapshot final.
