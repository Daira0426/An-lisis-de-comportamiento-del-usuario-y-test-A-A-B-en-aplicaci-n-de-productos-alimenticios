# Anlisis-de-comportamiento-del-usuario-y-test-A-A-B-en-aplicacion-de-productos-alimenticios
## Descripción del Proyecto

Este proyecto corresponde al Sprint 11 y simula una práctica en el análisis de comportamiento de usuarios de una app de venta de productos alimenticios.
El objetivo fue estudiar el embudo de ventas, analizar dónde los usuarios abandonan el proceso de compra y evaluar un test A/A/B para tomar decisiones basadas en datos sobre cambios de diseño en la app.

## 💻 Funcionalidades

1. Preparación y limpieza de datos

* Lectura de registros de eventos de usuarios.

* Comprobación de tipos de datos y valores ausentes.

* Creación de columnas adicionales de fecha y hora.

2. Análisis del embudo de ventas

* Identificación de las etapas clave del proceso de compra.

* Cálculo de proporciones de usuarios que pasan de una etapa a la siguiente.

* Determinación de los puntos de mayor abandono.

3. Análisis de test A/A/B

* Verificación de la confiabilidad del experimento usando dos grupos de control (A/A).

* Comparación de un grupo de prueba (B) con los grupos de control.

* Evaluación de la significancia estadística para detectar diferencias en el comportamiento de los usuarios.
## 🔧 Herramientas

- Python
- Pandas
- NumPy
- Matplotlib
- seaborn
- scipy
- Estadística y análisis de datos para A/A/Btesting

## Resultados

* El mayor abandono se registra entre la aparición de la pantalla de ofertas (OffersScreenAppear) y la aparición del carrito (CartScreenAppear).

* Solo el 48% de los usuarios que llegan a la pantalla principal completan el pago exitosamente.

* Test A/A: Los grupos 246 y 247 no presentan diferencias significativas, confirmando la confiabilidad del experimento.

* Test A/B: Tras aplicar la corrección, ninguna acción muestra diferencias estadísticamente significativas.
## Conclusiones

* El embudo de ventas revela que la etapa entre la pantalla de ofertas y el carrito es crítica; se recomienda investigar estrategias para reducir la tasa de abandono en esta fase.

* El experimento A/A confirma que los grupos de control están correctamente balanceados y que los cálculos del test son confiables.

* El test A/B indica que el cambio de fuentes no impactó significativamente el comportamiento de los usuarios; por lo tanto, no hay evidencia para justificar un cambio en el diseño de la app en términos de rendimiento del usuario.

* Se destaca la importancia de basar decisiones de diseño en análisis estadísticos sólidos y de verificar la confiabilidad de los grupos de control antes de interpretar resultados de experimentos.
