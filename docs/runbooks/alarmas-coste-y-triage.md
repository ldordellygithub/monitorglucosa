# Runbook: Alarmas, control de coste y playbook de investigación de fallos

| Campo | Valor |
| --- | --- |
| Cuándo se usa | Al recibir una alarma por correo (`monitorglucosa-alarms` o `monitorglucosa-monthly-budget`), al notar fallos en la API/colector o en la revisión mensual de coste y logs |
| Quién lo ejecuta | Titular / operador único (`ldordellygithub`, sin soporte 24/7 según `R-2`; escalado a sí mismo con prioridad `Integridad > Pérdida > Filtración > Indisponibilidad`) |
| Tiempo esperado | 10–30 minutos para triage inicial y contención |
| Última prueba | Pendiente de prueba de canal SNS en AWS real (`manual-checks.md#8.3` y `#8.4`) |

## Antes de empezar

- Iniciar sesión SSO temporal (`mg-admin`, `us-east-1`):

```bash
aws sso login --profile mg-admin
export AWS_PROFILE=mg-admin
export AWS_REGION=us-east-1
```

- Recordar que los logs JSON de CloudWatch tienen retención fija de **30 días** y **no contienen PII ni datos clínicos** (`NFR-5`).
- Recordar el contrato de reanudación de Aurora ([ADR 0009](../adr/0009-aurora-resume-as-a-retryable-503-within-30-seconds.md)): un `503 DATABASE_UNAVAILABLE` aislado con `Retry-After: 5` mientras Aurora despierta desde `0 ACU` (~15–35 s) es comportamiento esperado (`R-6`), no una caída crítica.

## Pasos

### A. Playbook de triage inicial (qué mirar primero ante cualquier fallo)

1. **Comprobar estado de las 4 alarmas de CloudWatch:**

```bash
aws cloudwatch describe-alarms \
  --region us-east-1 \
  --alarm-name-prefix monitorglucosa- \
  --query 'MetricAlarms[].{Alarm:AlarmName,State:StateValue,Updated:StateUpdatedTimestamp}' \
  --output table
```

2. **Probar salud básica (`/health`, no toca Aurora) y disponibilidad completa (`/health/ready` SigV4):**

```bash
API_ENDPOINT="$(terraform -chdir=infra/terraform output -raw api_endpoint)"
curl -fsS -i "${API_ENDPOINT}/health"
uv --directory scripts run python smoke_test.py \
  --api-endpoint "${API_ENDPOINT}" \
  --region us-east-1
```

3. **Correlacionar por `request_id` en API Gateway y Lambda** (últimos 30 minutos):

```bash
aws logs tail /aws/apigateway/monitorglucosa --region us-east-1 --since 30m --format short
aws logs tail /aws/lambda/monitorglucosa-api --region us-east-1 --since 30m --format short
```

4. **Comprobar el estado de Aurora (`monitorglucosa-aurora` y `monitorglucosa-aurora-writer`):**

```bash
aws rds describe-db-clusters \
  --region us-east-1 \
  --db-cluster-identifier monitorglucosa-aurora \
  --query 'DBClusters[0].{Status:Status,Capacity:Capacity}' \
  --output table
```

### B. Procedimiento por alarma de CloudWatch

1. **`monitorglucosa-api-errors` (Lambda `Errors >= 1` en 5 min):**
   - Inspeccionar `/aws/lambda/monitorglucosa-api` buscando el `request_id` y la excepción.
   - Si ocurrió justo tras un despliegue, ejecutar `docs/runbooks/despliegue-y-rollback.md`.
   - Si fue un error de conexión a Aurora > 20 s, comprobar estado de `monitorglucosa-aurora` y Security Groups (`infra/terraform/modules/network/main.tf`).

2. **`monitorglucosa-migrator-errors` (Lambda `migrator` `Errors >= 1` en 5 min):**
   - Inspeccionar `/aws/lambda/monitorglucosa-migrator`.
   - Confirmar que `deploy.py` detuvo la promoción antes de Fase 2 (la API sigue intacta en `D_prev`).
   - Revisar la revisión actual en `alembic_version` antes de reintentar una migración.

3. **`monitorglucosa-apigateway-5xx` (HTTP API `5xx >= 1` en 5 min):**
   - Revisar `/aws/apigateway/monitorglucosa` (`status`, `responseLatency`, `routeKey`).
   - Distinguir `503` esperable por reanudación desde `0 ACU` (`R-6`, ADR 0009) frente a `500`/`502`/`504` repetidos. Si hay `500`/`502`/`504` sostenidos, pasar al punto B.1 y evaluar rollback.

4. **`monitorglucosa-aurora-not-paused` (`ServerlessDatabaseCapacity > 0` durante 6 h seguidas — riesgo de coste D14):**
   - Consultar los últimos puntos de capacidad de Aurora:

```bash
aws cloudwatch get-metric-statistics \
  --region us-east-1 \
  --namespace AWS/RDS \
  --metric-name ServerlessDatabaseCapacity \
  --dimensions Name=DBInstanceIdentifier,Value=monitorglucosa-aurora-writer \
  --start-time "$(date -u -d '8 hours ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 1800 \
  --statistics Minimum Maximum \
  --output table
```

   - Revisar `/aws/apigateway/monitorglucosa` buscando tráfico inesperado, bots o llamadas periódicas a `/health/ready` o `/api/v1/*` (ningún monitor externo debe llamar a la API).
   - Comprobar conexiones abiertas en Aurora vía RDS Data API (`SELECT count(*), usename, state FROM pg_stat_activity WHERE datname = 'monitorglucosa' GROUP BY usename, state;`). Si hay un proceso colgado o abuso, aplicar contención (ver `docs/runbooks/incidentes-seguridad.md`).

### C. Procedimiento por alarma de presupuesto (`monitorglucosa-monthly-budget`)

- **Aviso 80 % (US$16/mes, real o previsto):** abrir AWS Cost Explorer filtrado por servicio y etiquetas (`Project=monitorglucosa`), revisar `ServerlessDatabaseCapacity` y horas de ACU consumidas (`techo ~150 ACU-h/mes` en `us-east-1`).
- **Aviso 100 % (US$20/mes, real o previsto):** investigar inmediatamente qué servicio se desvió del estimado base (`~US$2,75/mes`), detener pruebas/cargas no esenciales y corregir la fuga antes de cerrar el mes.
- **Tope puntual de emergencia (US$30/mes):** aplicar contención inmediata — reducir throttling de HTTP API o detener el clúster Aurora temporalmente (`aws rds stop-db-cluster --region us-east-1 --db-cluster-identifier monitorglucosa-aurora`, recordando que AWS lo reinicia automáticamente a los 7 días) hasta corregir la causa raíz.

### D. Prueba del canal de alertas (verificación `manual-checks.md#8.4`)

```bash
for ALARM in \
  monitorglucosa-api-errors \
  monitorglucosa-migrator-errors \
  monitorglucosa-apigateway-5xx \
  monitorglucosa-aurora-not-paused; do
  aws cloudwatch set-alarm-state \
    --region us-east-1 \
    --alarm-name "${ALARM}" \
    --state-value ALARM \
    --state-reason "Prueba manual de canal SNS"
done
```

Tras confirmar la recepción de los 4 correos, devolver las alarmas a `OK`:

```bash
for ALARM in \
  monitorglucosa-api-errors \
  monitorglucosa-migrator-errors \
  monitorglucosa-apigateway-5xx \
  monitorglucosa-aurora-not-paused; do
  aws cloudwatch set-alarm-state \
    --region us-east-1 \
    --alarm-name "${ALARM}" \
    --state-value OK \
    --state-reason "Fin de prueba manual"
done
```

### E. Escalado y post-mortem ligero (`OPS10-BP04`, `REL12-BP02`)

- Al ser un sistema monousuario (`R-1`, `R-2`), el titular es el único punto de escalado.
- Tras cualquier incidente real (caída > 30 min, rollback en producción o desvío de presupuesto > US$16), registrar en un PR de documentación/pruebas: (1) síntoma y causa raíz, (2) qué alarma lo detectó o falló en detectarlo, y (3) prueba automatizada o ajuste en este runbook para evitar repetición.

## Verificación

- Todas las alarmas `monitorglucosa-*` vuelven a `OK`, `smoke_test.py` responde `200`/`401` y, tras 5–10 min sin peticiones, `ServerlessDatabaseCapacity` vuelve a `0 ACU`.

## Vuelta atrás

- Si durante la contención de coste se detuvo Aurora o se redujo el throttling, iniciar de nuevo el clúster (`aws rds start-db-cluster --region us-east-1 --db-cluster-identifier monitorglucosa-aurora`) o reaplicar el estado deseado con Terraform vía `deploy.yml`.
