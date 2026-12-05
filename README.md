#Tarea 2
# ECommerceGRPC · repositorio base del curso (Asincrónico 3 y Clase 5) 

Microservicios Resilientes con .NET Core y AWS, Nivel 2 (CPIC, 2026). Es el sistema de la Clase 4 ya resuelto: gateway REST con JWT, servicios gRPC, mensajería con SNS y SQS (LocalStack), Polly y la saga del pedido.

## Qué hace el workflow

`.github/workflows/build.yml` corre en cada `push`: restaura, compila la solución y ejecuta `dotnet test` sobre `Pruebas/`.

| Prueba | Qué comprueba | Necesita el secreto |
|---|---|---|
| `Un_servicio_caido_recibe_un_intento_y_tres_reintentos` | El reintento de Polly del gateway | No |
| `Despues_de_varios_fallos_el_circuito_se_abre_y_falla_sin_llamar` | El circuit breaker del gateway | No |
| `El_gateway_firma_y_valida_un_token_con_el_secreto_JWT_CLAVE` | Que el token se firma con la clave del secreto | **Sí: `JWT_CLAVE`, 32 caracteres o más** |

Sin el secreto, el workflow queda en rojo con el mensaje `Falta el secreto JWT_CLAVE`. Los pasos para su fork están en la guía del Asincrónico 3, en Classroom.

## Probar en su máquina

```powershell
$env:JWT_CLAVE = "una-clave-local-de-32-caracteres-o-mas"
dotnet test Pruebas/ECommerceGRPC.Pruebas.csproj
```

Para levantar todo el sistema: en `Infrastructure`, `docker compose up -d --build`. Las claves de `appsettings.json` y de `docker-compose.yml` son de desarrollo local: nunca las use fuera de su máquina.

## Clase 5 · Pipeline de Pagos y despliegue Blue-Green

| Archivo | Qué hace |
|---|---|
| `.github/workflows/pagos.yml` | Pipeline de Pagos: prueba, publica la imagen en `ghcr.io/<usuario>/pagos-grpc`, hace el smoke test de la imagen, la despliega con Blue-Green y abre un issue de alerta si algo falla |
| `Despliegue/Desplegar-BlueGreen.ps1` | Despliega una imagen en la copia inactiva (azul o verde), la prueba, cambia el tráfico y hace rollback si los errores pasan del 5 % |
| `Despliegue/Probar-Trafico.ps1` | Tráfico continuo por el enrutador: cuenta cuántas solicitudes fallan durante el cambio |
| `Despliegue/Revertir.ps1` | Rollback manual a la otra copia, si está sana |
| `Despliegue/Apagar-BlueGreen.ps1` | Apaga el enrutador, azul y verde |

```powershell
docker build -t ecommerce-grpc/pagos:v1 PaymentService.gRPC
.\Despliegue\Desplegar-BlueGreen.ps1 -Imagen ecommerce-grpc/pagos:v1
```

Puertos: enrutador 5004 (HTTP) y 7004 (gRPC) · azul 5014 · verde 5024.

## Despliegue de Pagos

### Integrantes

- Hubert Hernández ([@huberthg](https://github.com/huberthg))
- Minor Eduardo Quesada Grosso ([@minorUCR](https://github.com/minorUCR))
- William _(pendiente: apellidos y usuario de GitHub)_

### Jobs del pipeline

```mermaid
flowchart LR
    A[compilar-y-probar] --> B[imagen] --> C[smoke-test] --> D[desplegar]
    A & B & C & D -. si alguno falla .-> E[alerta: abre un issue]
```

El job `desplegar` levanta en el runner la versión `estable`, despliega la del commit a su lado y, solo si sale bien, la promueve a `estable`.

### Blue-Green

```mermaid
flowchart LR
    Cliente --> R["enrutador nginx<br/>5004 HTTP · 7004 gRPC"]
    R -- tráfico activo --> Azul["azul (puerto 5014)<br/>versión estable"]
    R -. cambio tras salud y smoke test .-> Verde["verde (puerto 5024)<br/>versión nueva"]
```

La versión nueva arranca en la copia inactiva y se prueba ahí. Después el enrutador cambia el tráfico y se miden 40 solicitudes: con más de 5 % de errores, el tráfico vuelve solo a la copia anterior.

### Etiquetas de la imagen `ghcr.io/huberthg/pagos-grpc`

| Etiqueta | Qué significa |
|---|---|
| Commit (7 caracteres, p. ej. `4175bc7`) | La imagen construida a partir de ese commit. Es la que se despliega |
| `latest` | La última imagen publicada, aunque después haya fallado. No se despliega |
| `estable` | La última versión que pasó el despliegue Blue-Green. Es la referencia para el siguiente |

### Revertir a mano

En una máquina con el Blue-Green levantado, desde la raíz del repositorio (PowerShell 7):

```powershell
.\Despliegue\Revertir.ps1
```

El script comprueba que `/health` de la otra copia responda 200 y le devuelve el tráfico. Es inmediato porque la versión anterior sigue encendida.

### Ejecuciones de evidencia

| # | Escenario | Resultado | Ejecución |
|---|---|---|---|
| E1 | `push` | Primer despliegue OK, estable `4175bc7` | [Ver](https://github.com/huberthg/MicroserviciosII_Clase5_Tarea2/actions/runs/47486180954) |
| E2 | Run workflow sin opciones | Estable en azul y despliegue OK en verde | [Ver](https://github.com/huberthg/MicroserviciosII_Clase5_Tarea2/actions/runs/47486425818) |
| E3 | `tasa_fallas = 0.4` | Rollback automático, sin promover, con issue | [Ver](https://github.com/huberthg/MicroserviciosII_Clase5_Tarea2/actions/runs/47486590489) |
| E4 | `salud_rota` marcado | Falla `smoke-test`, no se despliega, con issue | [Ver](https://github.com/huberthg/MicroserviciosII_Clase5_Tarea2/actions/runs/47486796814) |

### Tráfico durante el cambio

Prueba local: `Probar-Trafico.ps1` envía solicitudes mientras se despliega la `v2`. El tráfico pasa de azul a verde sin perder ninguna.

![Probar-Trafico.ps1: cambio de azul v1 a verde v2 con fallidas: 0](Despliegue/evidencia-trafico.png)

### Equivalencias en AWS ECS

En ECS con despliegue Blue-Green, el **enrutador** nginx se reemplaza por un Application Load Balancer con dos *target groups* (azul y verde), cuyas reglas deciden cuál recibe el tráfico. El **smoke test directo** corresponde a un *test listener* que expone solo la versión nueva, validada por un *lifecycle hook* (una función Lambda) antes de pasar el tráfico real. La **ventana de métricas** equivale al *bake time* vigilado por alarmas de CloudWatch (por ejemplo, la tasa de respuestas 5xx). El **rollback** lo hace el propio despliegue (ECS o AWS CodeDeploy): si falla un hook o se dispara una alarma, devuelve el tráfico al *target group* anterior, que sigue encendido.

---

Elaborado por Jairo Alberto Zúñiga Gómez © 2026
