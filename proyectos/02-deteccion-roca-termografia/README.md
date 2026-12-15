# Modelo de detección de roca suelta con cámara térmica

*Proyecto profesional · Minería subterránea · 2026*

![Imagen visible, térmica y zona de roca suelta](media/termica-visible-zona.jpg)

*Ejemplo de captura: imagen visible, imagen térmica y la zona de roca suelta marcada como referencia.*

## Resumen
Modelo de visión que ayuda al operador a **identificar roca suelta en el techo y las paredes de una labor subterránea**, una de las principales causas de accidentes en minería. Una cámara térmica toma la imagen y el modelo indica si hay roca suelta y dónde está, todo en una tablet de campo y sin internet.

## Qué resuelve
Hoy la inspección depende del ojo y la experiencia del operador. La herramienta le da una segunda opinión objetiva en tiempo real.

## Resultados (conjunto de prueba independiente)
| Indicador | Antes | Después |
|-----------|-------|---------|
| Exactitud balanceada al detectar roca suelta | 82.3 % | **90.3 %** |
| Precisión al marcar "roca suelta" | 89.1 % | **96.4 %** |
| Recuadros que caen sobre roca suelta | 50.3 % | **82.6 %** |
| Recuadros vacíos por foto | 0.96 | **0.18** |

Tiempo de respuesta en la tablet: ~0.5 s por imagen. Dataset construido: 1 218 capturas térmicas.
