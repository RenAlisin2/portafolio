# Robot híbrido aéreo-terrestre para reconocimiento post-desastre

*Proyecto de Diseño Mecatrónico · PUCP · Equipo de 7 · 2026*

![Prototipo en prueba de vuelo](media/prueba-vuelo.png)

## Resumen
Prototipo de robot que **vuela y también rueda**, pensado para entrar en zonas afectadas por un sismo y detectar personas. Vuela para sortear escombros, se transforma y avanza por tierra para ahorrar batería, y transmite video en vivo con detección automática de personas.

## Qué resuelve
Los drones tienen poca autonomía y los robots terrestres se atascan entre escombros. Un robot híbrido combina el alcance del primero con la eficiencia del segundo.

## Mi aporte
Interfaz de teleoperación, planificación de rutas en modo terrestre y sistema de detección de personas.

## Diseño
![Modelo CAD con sus partes principales](media/cad-robot.png)

## Resultados (pruebas de laboratorio)
| Indicador | Valor |
|-----------|-------|
| Velocidad, modo terrestre y aéreo | ~0.3 m/s en ambos (cumple la especificación) |
| Peso total | < 5 kg |
| Autonomía | ~10 min |
| Cambio de modo aire ↔ tierra | 2.2 – 3.4 s |
| Detección de personas | 9.5 – 30.8 FPS, 33 – 102 ms de latencia, hasta 9 personas a la vez |
| Latencia de video | dentro del requisito de 250 ms |

![Pruebas de transformación en distintos suelos](media/pruebas-transformacion.png)

## Detección de personas e interfaz
![Detección de personas en tiempo real](media/deteccion-personas.png)

![Interfaz de teleoperación](media/interfaz.png)

## Lo destacable
- **Mecanismo de hibridación propio:** un solo actuador transforma el robot entre modo aéreo y terrestre. Se caracterizó en distintos suelos para hallar sus condiciones óptimas de operación.
- **Detección respetuosa de la privacidad:** cuenta personas únicas sin reconocimiento facial ni biométrico.
- **Diseño completo:** CAD, cálculo energético, PCB, control, software, planos y pruebas de concepto y de funcionalidad.

**Tecnologías:** Fusion 360 · Pixhawk / MAVLink · C++ · Python · ESP32-CAM · visión por computadora · GPS / IMU
