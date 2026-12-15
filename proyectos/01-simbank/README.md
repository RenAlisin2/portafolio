# SIMBANK: banco de módulos celulares con API REST

*Proyecto profesional · 2026*

![Interior del SIMBANK V1.0](media/simbank-interior.jpg)

## Resumen
Equipo que concentra **10 líneas celulares en una sola caja** y las pone a disposición de cualquier sistema por la red. Desde una API o desde un panel web se envían y leen SMS, se hacen llamadas, se consulta saldo y se vigila el estado de cada línea, sin tocar un teléfono.

## Qué resuelve
Operar muchas líneas a mano (enviar mensajes masivos, revisar saldos, reiniciar módulos que se cuelgan) es lento y propenso a errores. El SIMBANK lo automatiza y lo integra con otros sistemas.

## Mi aporte
Electrónica y software: diseño de la placa e integración del hardware, y desarrollo del servicio, la API y el panel.

## Cómo está hecho
- **Hardware propio:** placa de circuito diseñada para el equipo (SIMBANK V1.0) con 10 módulos GSM, una Raspberry Pi como controlador, su fuente de alimentación y caja cerrada con ventilación.
- **Software embebido:** un servicio que administra los 10 módulos en paralelo y expone una API REST con panel web.
- **Operación desatendida:** reconexión automática de módulos, bitácora de eventos y actualización del sistema desde el panel.

## Resultados
| Indicador | Valor |
|-----------|-------|
| Líneas por equipo | 10 |
| Rutas de la API (v2.8.1) | 65 (consulta, órdenes, configuración y borrado) |
| Funciones | SMS individual y masivo, llamadas con colgado automático, consultas USSD, consola AT |
| Eventos en vivo | Canal WebSocket para enterarse al instante de SMS, llamadas y caídas |
| Seguridad | HTTPS, clave de API, sesiones con vencimiento y límite de intentos |

## Lo destacable
- Abarca todo el camino: **PCB → integración en caja → servicio → API → documentación**.
- Se integra desde cualquier lenguaje o herramienta (cURL, Postman, Python), con todas las respuestas en JSON.
- Pensado para funcionar solo: si un módulo se cae, el sistema lo detecta y lo reconecta.

**Tecnologías:** Raspberry Pi · módulos GSM · diseño de PCB · Python · API REST · WebSocket · HTTPS

Video de demostración: [media/simbank-demo.mp4](media/simbank-demo.mp4)
