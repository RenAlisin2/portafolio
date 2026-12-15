# Data League 2026: ¿quién tomará un crédito de consumo?

*Competencia de ciencia de datos · Equipo DataTech · **3.er puesto final** · 2026*

## Resumen
Reto de machine learning con datos reales de banca: predecir qué clientes tomarán un crédito de consumo el mes siguiente para enfocar las campañas comerciales. Clasificamos al top 10 de la fase en línea y obtuvimos el **3.er lugar** en la final presencial, donde además presentamos una aplicación funcional para el área comercial.

## El reto
- ~272 000 registros de entrenamiento en 4 cortes mensuales y ~68 000 clientes a predecir.
- Métrica: AUC ROC, con un ranking privado oculto hasta el cierre.

## Enfoque
1. **Validación temporal:** entrenar con meses pasados y validar con el siguiente, igual que se usaría en producción (nada de particiones al azar).
2. **Limpieza de la etiqueta:** se detectó un mes con tasa anómala (28 % frente al 19 % habitual) por una fuga de información y se corrigió.
3. **Variables de negocio:** crecimiento de deuda, uso de tarjeta frente al ingreso, deuda en otras entidades e historia del cliente.
4. **Modelo final:** mezcla de LightGBM, CatBoost y XGBoost afinados, promediada con 10 semillas para estabilidad.

## Resultados
| Indicador | Valor |
|-----------|-------|
| AUC en el ranking privado de Kaggle | **0.7326** (top 10, pasa a la final) |
| AUC en validación frente a AUC público | 0.726 frente a 0.728: validación confiable |
| Clientes que toman crédito y caen en el 20 % con mayor puntaje | 41 % |
| Resultado final | **3.er puesto** |

## Lo destacable: del modelo al producto
Además del modelo construimos un **MVP para el área comercial**: un servicio de predicción con API y una aplicación web con:
- **Campaña:** clientes ordenados por probabilidad, con las razones en lenguaje simple.
- **Resumen gerencial:** costo, margen y ganancia esperada de la campaña, con simulador.
- **Seguimiento de contactos:** por WhatsApp y correo; la respuesta del cliente ajusta su probabilidad.
- Puntúa la cartera completa (68 mil clientes) en unos 5 segundos.

**Tecnologías:** Python · LightGBM · CatBoost · XGBoost · Optuna · pandas · React / Vite · API REST
