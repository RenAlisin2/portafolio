<img src="media/logo.png" width="48" align="left">

# KHYRO: asistente personal de voz con agentes

*Proyecto personal · 2026*

## Resumen
Asistente de voz para Windows que **escucha, entiende y actúa sobre la PC**: abre programas, maneja ventanas, redacta documentos y correos, busca en la web y recuerda el contexto del usuario entre sesiones. Funciona a diario como herramienta real de trabajo, no como demo.

## Arquitectura (resumen)
- **Oír:** palabra de activación + transcripción en cascada: servicio en la nube primero y modelo Whisper local en GPU si la nube falla.
- **Reconocer:** verificación por huella de voz; solo el dueño puede dar órdenes, y si no lo reconoce pide contraseña.
- **Pensar y actuar:** un LLM decide y ejecuta acciones de un registro cerrado. Cada acción tiene un nivel de riesgo (leer, reversible, sensible) que pasa por una "guardia" antes de ejecutarse.
- **Equipo de agentes:** especialistas (investigador, operador de PC) que ejecutan código en un entorno aislado, sin red ni acceso a archivos.
- **Memoria:** notas por tema en una bóveda local (Obsidian), con respaldo automático.
- **Siempre encendido:** un bot de Telegram en una Raspberry Pi da acceso al asistente aunque la laptop esté apagada.

## Resultados medidos
| Indicador | Valor |
|-----------|-------|
| Error de transcripción (WER) en audio limpio | 1.9 % – 3.8 % según el motor |
| Latencia de transcripción | ~0.4 – 0.6 s por frase |
| Memoria de GPU del asistente | de 4 051 MB a **385 MB** tras optimizar |
| Acciones disponibles | 40, cada una con nivel de riesgo |
| Pruebas automáticas | 122/122 en verde antes de cada cambio |

WER medido con voces sintéticas, en audio limpio y con ruido.

## Lo destacable
- **Seguridad desde el diseño:** registro cerrado de acciones, niveles de riesgo, ejecución aislada y verificación de voz. El agente no puede hacer lo que no está declarado.
- **Ingeniería de confiabilidad:** respaldo entre motores de voz, reinicio automático ante fallas y ninguna actualización sin pasar la batería de pruebas.
- **Optimización real:** se redujo el uso de GPU más de 10 veces sin perder calidad de reconocimiento.

**Tecnologías:** Python · Whisper · ECAPA (huella de voz, ONNX) · LLM con herramientas · edge-tts · UI Automation · Raspberry Pi · Telegram API · OpenGL
