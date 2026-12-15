# Cortadora CNC de tubos por plasma: diseño y prototipo

*Metodología de Diseño Mecatrónico · PUCP · Equipo de 5 · 2025*

![Prototipo funcional a escala](media/prototipo.png)

## Resumen
Diseño mecatrónico de una **máquina automática de corte de tubos metálicos por plasma, accesible para talleres y pequeñas empresas** metalmecánicas, que hoy cortan a mano o importan equipos caros. El diseño se validó con un **prototipo funcional a escala controlado con Arduino CNC**.

## Qué resuelve
El corte manual de perfiles tubulares desperdicia material, es impreciso y expone al operario a riesgos. Las máquinas importadas cuestan varias veces más de lo que una PYME puede invertir.

## Mi aporte
Selección e integración de actuadores y desarrollo del software de control.

## Máquina completa (diseño)
![Modelo CAD de la máquina completa](media/cad-maquina.png)

| Indicador | Valor |
|-----------|-------|
| Error de posicionamiento teórico | ±0.23 mm (norma ISO 9013: ±0.25 mm) |
| Juego mecánico (backlash) | 0.12 mm |
| Factor de seguridad estructural promedio | 1.95 (mínimo requerido: 1.9) |
| Espesor de tubo | 10 – 15 mm |

## Prototipo a escala
![Modelo CAD del prototipo](media/cad-prototipo.png)

- **Control:** Arduino Uno con CNC Shield y firmware GRBL, que mueve 3 motores paso a paso NEMA.
- **Movimientos:** avance del carro que lleva el tubo (eje X), rotación del tubo en un chuck por faja y poleas, y subida y bajada del cabezal (eje Z).
- **Estructura:** perfiles V-slot y piezas impresas en PLA. Mide 560 × 180 × 340 mm.
- **Demostración del corte:** un plumón ocupa el lugar de la antorcha y traza la trayectoria de corte sobre el tubo, coordinando los 3 ejes.

![Interfaz de operación](media/interfaz.png)

## Lo destacable
- **Del diseño al prototipo:** la cinemática de corte (traslación, rotación y altura) se comprobó en hardware real antes de escalar.
- **Componentes accesibles:** precisión de nivel industrial con motores paso a paso, alimentación por gravedad y control CNC estándar.
- **Metodología completa:** estado del arte, matriz morfológica, evaluación técnica, diseño de detalle y planos.

**Tecnologías:** Autodesk Inventor · Arduino / CNC Shield / GRBL · Mach3 · motores NEMA 17/23 · tornillo de bolas · guías lineales · impresión 3D
