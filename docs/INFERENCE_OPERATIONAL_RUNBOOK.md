# 📖 Runbook Operativo de Inferencia Cloud — EcoMix IA

**Servicio:** API REST de Inferencia de Resistencia de Concreto (`ca-ecomix-inference-api`)  
**Plataforma Cloud:** Azure Container Apps Express en modo `Single`<br>
**Región:** `chilecentral` (Chile Central)  
**Grupo de Recursos:** `EcomixIA`  
**Última Revisión:** 4 de diciembre de 2026 — H02-A4-C1-R1

---

## 🎯 1. Propósito y Alcance

Este manual operativo (Runbook) establece los procedimientos estándar de administración, monitoreo, mitigación de latencia, rotación de credenciales y resolución de incidencias para el microservicio de inferencia de **EcoMix IA** desplegado en Azure Container Apps.

Está dirigido al Arquitecto MLOps, Ingeniero de Soporte Cloud y a los desarrolladores de la plataforma cliente **ASP.NET MVC 5**.

---

## 🏗️ 2. Topología y Componentes de Producción

| Parámetro | Valor Certificado en Azure |
| :--- | :--- |
| **Nombre de la Container App** | `ca-ecomix-inference-api` |
| **Entorno Administrado** | `env-ecomix-prod` |
| **FQDN Externo HTTPS** | `https://ca-ecomix-inference-api.salmontree-d9db53a4.chilecentral.azurecontainerapps.io` |
| **Registro de contenedores** | GHCR privado, `ghcr.io` |
| **Imagen en ejecución** | `ghcr.io/jmedina255/ecomix-ml-inference@sha256:f50d37251430ad1e42d8df663554e0ea346a8dfffae8799393023d4afbb1d12a` |
| **Referencias de secretos** | `ghcr-pull-v1` para el PAT de GHCR y `api-key` para `ECOMIX_API_KEY` |
| **Ingreso y revisión** | HTTPS externo, transporte HTTP al puerto 8000. Express `Single` con una revisión al 100 % |
| **Dimensionamiento por réplica** | 1,0 vCPU, 2 GiB de RAM y 4 GiB efímeros |
| **Escalado** | 0–1 réplicas con umbral HTTP de 10 solicitudes concurrentes |
| **Hash SHA-256 del Modelo** | `7eaa501c5eeb60135effb6b5861e736518ce969c47afd53727c2451083ff6388` |

---

## ⚡ 3. Comportamiento de Escalado y Mitigación de Latencia

### 3.1 Escalado y costos

La aplicación queda a cero réplicas durante la inactividad. ACR Basic permanece como vía de reversión y conserva su cargo fijo estimado de USD 0,167/día. Consultar Cost Management y las reservas en la continuidad del MVC antes de una operación autorizada.

### 3.2 Arranque en frío

H02-A4-B-R certificó un único `GET /health/ready` desde cero réplicas con HTTP `200`, modelo listo y **12,83 s**, dentro del límite MVC de **45 s**. Los ~248 ms de inferencia en caliente corresponden al [informe histórico](PHASE_5_6_C_3_ACA_DEPLOYMENT_REPORT.md).

---

## 🔒 4. Seguridad, Autenticación y Rotación de Credenciales

### 4.1 Mecanismo de Autenticación
* Todas las peticiones al endpoint de predicción `/api/v1/predict/concrete-strength` requieren la cabecera `X-API-Key`.
* La validación de la clave se realiza en tiempo constante mediante `secrets.compare_digest` para evitar ataques de temporización (*timing attacks*).

### 4.2 Rotación de la clave de la API

La aplicación lee `ECOMIX_API_KEY` desde la referencia `api-key` y acepta varias claves separadas por comas. Con autorización, incorpora la nueva clave al secreto privado junto con la anterior, actualiza el cliente MVC a través de su configuración privada y verifica el acceso antes de retirar la clave anterior.

### 4.3 Renovación del PAT y actualización de la ACA existente

1. Siete días antes del vencimiento, preparar un PAT clásico con `read:packages` y permiso de lectura al paquete privado. Verificar cuenta, vencimiento y acceso al manifiesto por digest.
2. Con autorización, conservar el respaldo sanitizado y el secreto anterior. Crear el secreto nuevo con nombre versionado mediante el canal privado aprobado. Cambiar `passwordSecretRef` al secreto nuevo junto con el registro y la plantilla aprobada, mediante un único `PATCH` ARM a la ACA existente. Usar la [especificación de referencia](../docker/azure-container-app-spec.yaml) y cotejarla con el estado actual para preservar el FQDN, la identidad y la configuración ML. Mantener Express `Single` y omitir sufijo, pesos y etiquetas.
3. Comprobar por ARM `Succeeded`, `Provisioned`, registro efectivo GHCR y digest al 100 %. Con autorización para la sonda, confirmar cero réplicas y efectuar un único `GET /health/ready` con HTTP `200`, modelo listo y latencia inferior a 45 s. Revocar el PAT anterior tras aceptar el cambio. Si falla, restaurar la referencia anterior en tanto siga vigente o aplicar la reversión de la sección 8.

---

## 🩺 5. Sondaje de Salud (Health Checks)

### 5.1 Sonda de Vida (`GET /health/live`)
* **Propósito:** Informa al orquestador que el servidor web Uvicorn responde.
* **Respuesta esperada:** HTTP 200 `{"status": "alive"}`.

### 5.2 Sonda de Preparación (`GET /health/ready`)
* **Propósito:** Informa que el modelo de Machine Learning está cargado en memoria, no es un estimador sintético y su hash criptográfico coincide con el modelo auditado.
* **Comprobación manual autorizada desde cero réplicas:**
  ```bash
  curl --silent --show-error --retry 0 --max-time 45 \
    --write-out '\nHTTP %{http_code} en %{time_total}s\n' \
    https://ca-ecomix-inference-api.salmontree-d9db53a4.chilecentral.azurecontainerapps.io/health/ready
  ```
* **Respuesta esperada:**
  ```json
  {
    "status": "ready",
    "service": "ecomix-ia-ml-api",
    "model_ready": true,
    "environment": "production",
    "model_id": "azureml_wheat_cheese_4swj34tkjn_11_output_mlflow_log_model_873731674:1",
    "model_type": "VotingEnsemble",
    "model_sha256": "7eaa501c5eeb60135effb6b5861e736518ce969c47afd53727c2451083ff6388",
    "is_synthetic": false,
    "timestamp": "2026-11-08T15:30:00.000000+00:00"
  }
  ```

---

## 📊 6. Monitoreo y Diagnóstico de Telemetría

### 6.1 Consulta de Logs en Azure CLI
Para inspeccionar los logs en tiempo real sin ingresar al portal web:
```bash
az containerapp logs show \
  --name ca-ecomix-inference-api \
  --resource-group EcomixIA \
  --follow \
  --tail 50
```

### 6.2 Consulta en Azure Log Analytics (KQL)
En el Workspace de Log Analytics vinculado a `env-ecomix-prod`:
```kusto
ContainerAppConsoleLogs_CL
| where ContainerAppName_s == "ca-ecomix-inference-api"
| project TimeGenerated, Log_s
| order by TimeGenerated desc
| take 100
```

---

## 🚨 7. Matriz de Resolución de Incidencias (Troubleshooting)

| Código HTTP | Causa Raíz Probable | Diagnóstico Inmediato | Acción de Recuperación |
| :---: | :--- | :--- | :--- |
| **503 Service Unavailable** | El modelo aún no ha culminado la carga en memoria o falló la verificación de firma. | Consultar `GET /health/ready`. Revisar logs por `ModelNotReadyError`. | Revisar aprovisionamiento y logs tras el arranque. Verificar permisos de lectura sobre `/app/models/` si persiste. |
| **401 Unauthorized** | Falta la cabecera `X-API-Key` en la solicitud HTTP. | Verificar cabeceras de la petición en el cliente C#. | Añadir `X-API-Key: <token>` en el `HttpRequestMessage`. |
| **403 Forbidden** | La clave enviada en `X-API-Key` no coincide con ninguna clave configurada en el secreto. | Verificar que no existan espacios en blanco o caracteres espurios en la clave. | Revisar `Web.config` y sincronizar con el secreto de ACA. |
| **413 Payload Too Large** | El cuerpo JSON excede el límite máximo configurado (`max_request_body_bytes = 65,536`). | Verificar si se está enviando un payload sobredimensionado o con adjuntos no autorizados. | Normalizar el payload al formato DTO estándar ($< 1\text{ KB}$). |
| **415 Unsupported Media Type** | La cabecera `Content-Type` no es `application/json`. | Comprobar cabecera enviada por HttpClient en ASP.NET. | Configurar `request.Content.Headers.ContentType = new MediaTypeHeaderValue("application/json")`. |
| **422 Unprocessable Entity** | Violación de reglas de dominio técnico (cemento negativo, relación $w/c > 1.2$, masa total anómala). | Leer el cuerpo RFC 7807 (`type: https://ecomix.ia/errors/domain-validation`). | Corregir los valores de dosificación en el formulario cliente. |
| **504 Gateway Timeout** | La solicitud excedió el timeout del cliente durante el arranque o el procesamiento. | Correlacionar la latencia de la petición con ARM y logs. | Verificar el timeout efectivo MVC de 45 s y la disponibilidad del modelo. |

---

## 🔄 8. Reversión y contingencia offline

### 8.1 Reversión a ACR mientras esté disponible

Ante fallo del cambio, confirmar el estado de ARM y que `:1.0.0` en ACR conserva el digest certificado. Si corresponde revertir, restaurar mediante un solo `PATCH` la entrada ACR con su identidad administrada `id-ecomix-aca` (`AcrPull`) y la plantilla original. Mantener el FQDN y el modo `Single`, y dejar que Azure genere la revisión. Verificar por ARM `Succeeded`, `Provisioned` y ACR al 100 %. [Evidencia histórica de ACR](PHASE_5_6_C_3_ACA_DEPLOYMENT_REPORT.md)

### 8.2 Recuperación local mediante el OCI privado

Verificar el índice OCI por digest y el cierre de sus blobs antes de importarlo con una herramienta compatible. Con el ID de la variante `linux/amd64` ya importada y una configuración privada local, iniciar la imagen en loopback sin descargar capas:

```bash
docker run --pull=never --rm -p 127.0.0.1:8000:8000 \
  --env-file /ruta/privada/ecomix.env "$IMAGE_ID_LOCAL"
```

Comprobar `GET http://127.0.0.1:8000/health/ready`. El cliente MVC puede usar ese endpoint local mediante su configuración privada. La recuperación de la ACA desde un registro alternativo requiere un ensayo autorizado antes del retiro de ACR.
