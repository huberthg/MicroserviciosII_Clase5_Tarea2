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
| `.github/workflows/pagos.yml` | Pipeline de Pagos: prueba, publica la imagen en `ghcr.io/<usuario>/pagos-grpc`, hace el smoke test de la imagen y abre un issue de alerta si algo falla |
| `Despliegue/Desplegar-BlueGreen.ps1` | Despliega una imagen en la copia inactiva (azul o verde), la prueba, cambia el tráfico y hace rollback si los errores pasan del 5 % |
| `Despliegue/Probar-Trafico.ps1` | Tráfico continuo por el enrutador: cuenta cuántas solicitudes fallan durante el cambio |
| `Despliegue/Revertir.ps1` | Rollback manual a la otra copia, si está sana |
| `Despliegue/Apagar-BlueGreen.ps1` | Apaga el enrutador, azul y verde |

```powershell
docker build -t ecommerce-grpc/pagos:v1 PaymentService.gRPC
.\Despliegue\Desplegar-BlueGreen.ps1 -Imagen ecommerce-grpc/pagos:v1
```

Puertos: enrutador 5004 (HTTP) y 7004 (gRPC) · azul 5014 · verde 5024.

---

Elaborado por Jairo Alberto Zúñiga Gómez © 2026
