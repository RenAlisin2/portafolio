# Detección de enfermedades en hojas de tomate con deep learning

*Proyecto de investigación · PUCP · Equipo de 4 · 2025*

## Resumen
Modelo de visión por computadora que **identifica 10 enfermedades del tomate (y la hoja sana) a partir de una foto de la hoja**, para un diagnóstico temprano en campo. Las enfermedades foliares pueden reducir la cosecha hasta en un 80 %.

## Enfoque
- Dataset público de ~35 000 imágenes: 11 clases con ~3 200 imágenes cada una.
- **Transfer learning** desde modelos preentrenados en ImageNet, en dos etapas: primero se entrena solo el clasificador y luego se ajustan finamente las últimas capas.
- Comparación de arquitecturas para elegir el mejor balance entre precisión y costo de cómputo.

![Preprocesamiento de las hojas](media/preprocesamiento.png)

## Resultados
| Modelo | Exactitud en validación |
|--------|-------------------------|
| **EfficientNetB0** | **96.5 %** |
| ResNet18 | 93.7 % |

![Curvas de entrenamiento](media/curvas-entrenamiento.png)

![Matriz de confusión por clase](media/matriz-confusion.jpg)

## Lo destacable
- Exactitud alta con una arquitectura **liviana**, viable para un celular o un dispositivo de campo.
- Análisis crítico de las limitaciones: las imágenes son de laboratorio, así que se propone validar en campo con iluminación y fondos reales.
- Reflexión ética sobre los sesgos del dataset y quién responde por un diagnóstico erróneo.

**Tecnologías:** Python · TensorFlow / Keras · EfficientNet · ResNet · OpenCV
