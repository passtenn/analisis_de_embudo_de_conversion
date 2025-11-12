# Análisis del Embudo de Conversión y Test A/A/B — Aplicación de Empresa Alimenticia
### Descripción del proyecto

Este proyecto forma parte del programa de Data Analyst de TripleTen.
El objetivo es analizar el comportamiento de los usuarios en la aplicación de una empresa emergente que vende productos alimenticios, con el fin de optimizar la conversión dentro del embudo de ventas y evaluar los resultados de un test A/A/B sobre un cambio en el diseño de las fuentes tipográficas.

El análisis busca responder las siguientes preguntas clave:

¿Cómo avanzan los usuarios a través del embudo de compra?

¿En qué etapa se produce la mayor pérdida de usuarios?

¿El cambio de fuentes impacta en la conversión de los usuarios?

### Dataset

Los datos contienen 243,713 registros distribuidos en 5 tipos de eventos y 7,551 usuarios únicos (3.1% del total de registros).
En promedio, cada usuario genera 32 eventos, aunque la mediana es de 20, ya que existen valores atípicos que influyen en la media.

Los eventos cubren varios periodos, pero la mayor concentración se encuentra entre el 1 y el 7 de agosto, por lo que el análisis se centró en este rango temporal.
Se eliminaron 2,826 eventos (1.16%) previos para mejorar la consistencia del dataset.

Cada grupo experimental (dos grupos A y un grupo B) cuenta con suficientes registros para un análisis confiable.

### Análisis del embudo de conversión
Eventos y frecuencia

Los eventos principales registrados son:

Evento	Registros	% del total
MainScreenAppear	117,328	48.7%
OffersScreenAppear	46,333	19.0%
CartScreenAppear	42,303	17.4%
PaymentScreenSuccessful	33,918	14.0%
Tutorial	1,005	0.4%

El flujo de navegación sigue un orden lógico:
Main Screen → Offers → Cart → Payment

Conversión entre etapas
Transición	Tasa de conversión
Main → Offers	62%
Offers → Cart	81%
Cart → Payment	95%

#### Observaciones clave:

La mayor pérdida ocurre entre la pantalla principal y las ofertas (≈40% de abandono).

Una vez que el usuario llega al carrito, la tasa de conversión al pago es alta (95%), lo que refleja una fuerte intención de compra.

Solo el 12% de los usuarios completan el recorrido completo hasta el pago exitoso.

El evento Tutorial es independiente del flujo principal y tiene una baja participación.

### Conclusión:
El principal cuello de botella se encuentra en la transición Main → Offers. Optimizar esta etapa (por ejemplo, mediante ofertas destacadas o recomendaciones personalizadas) puede tener el mayor impacto en las ventas.

#### Análisis del experimento A/A/B
Contexto del experimento

El equipo de diseño propuso cambiar las fuentes tipográficas de la aplicación. La gerencia, preocupada por el impacto en la experiencia del usuario, decidió realizar un test A/A/B con tres grupos:

Grupo 246 (A) → fuentes originales

Grupo 247 (A) → fuentes originales

Grupo 248 (B) → nuevas fuentes

Este enfoque permite validar la consistencia del sistema experimental (A/A) y evaluar si el cambio de fuentes tiene efectos significativos en la conversión.

#### Resultados principales

La distribución de usuarios entre los grupos fue equilibrada, sin duplicados ni asignaciones múltiples.

No se encontraron diferencias significativas entre los grupos de control (246 y 247), lo que confirma que la asignación aleatoria funciona correctamente.

Las tasas de conversión en el embudo fueron similares entre todos los grupos.

Se observó una ligera diferencia entre los grupos 247 y 248 en la etapa Cart → Payment (p-value = 0.01), pero no es significativa tras aplicar la corrección de Bonferroni (α = 0.0042).

#### Conclusión del test:
No existen diferencias estadísticamente significativas en la conversión entre los grupos.
Por tanto, el cambio de fuentes no afecta negativamente el comportamiento de los usuarios, lo que valida la seguridad de implementar el nuevo diseño.

### Conclusión general

Embudo de conversión:

La conversión total del embudo es baja (12%).

El mayor abandono ocurre entre la pantalla principal y las ofertas (−40%).

Los usuarios que alcanzan el carrito muestran una alta intención de compra (95%).

Test A/A/B:

El experimento es válido y equilibrado.

No se detectaron diferencias significativas entre los grupos A/A ni entre los grupos A/B.

El cambio de fuentes puede aprobarse sin riesgo de afectar las métricas clave.

Recomendaciones:

Optimizar la etapa inicial del embudo (Main → Offers).

Implementar el nuevo diseño tipográfico.

Realizar futuros experimentos centrados en microconversiones (clics, navegación, ofertas vistas) para mejorar el flujo superior del embudo.

### Herramientas y librerías utilizadas

Python: pandas, numpy, scipy, matplotlib, seaborn, plotly

Jupyter Notebook

Análisis estadístico: test de hipótesis, corrección de Bonferroni

Visualización de datos: embudos, histogramas, heatmaps
