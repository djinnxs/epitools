# Guía del menú — SEI / epitools

**Aplicación:** SEI — Sistema de Epidemiología Interactiva (`epitools`).
**Para quién es esta guía:** dirección, referentes y usuarios.
**Qué explica:** qué hace cada hoja visible del menú, para qué sirve, cómo se usa y qué precauciones tener al leer sus resultados.

> Esta guía documenta **solo las hojas visibles del menú**. No describe archivos internos, ETL, pruebas ni código de soporte.

---

## 1. Cómo se navega el menú

La hoja principal muestra un menú dividido en seis bloques. Cada hoja responde a una pregunta distinta:

| Bloque | Hoja del menú | Pregunta que responde |
|---|---|---|
| 📊 Resumen | **Dashboard Principal** | ¿Cuál es el panorama general con los filtros que elijo? |
| | **Casos por Semana** | ¿Cómo se compara una semana entre años? |
| | **Monitoreo** | ¿Qué efectores informan y con qué regularidad? |
| | **Calendario Epidemio.** | ¿Qué semana tuvo más casos y cómo se ve el calendario? |
| | **Tendencias** | ¿Qué se espera que pase en las próximas semanas? |
| 🗺️ Geografía | **Perfil Provincial** | ¿Qué pasa en una provincia, en una pantalla? |
| | **Mapas Estáticos** | ¿Dónde está el problema, en provincias y departamentos? |
| | **Mapa Animado** | ¿Cómo se movió el problema semana a semana? |
| | **Semáforo de Riesgo** | ¿Qué departamentos están en verde, amarillo o rojo? |
| 🔬 Análisis | **Corredores Endémicos** | ¿Este año está dentro de lo esperado o por encima? |
| | **Tasas de Incidencia** | ¿Cuál es la tasa por provincia, departamento o región? |
| | **Análisis de Medianas** | ¿Estamos por encima de la mediana histórica? |
| | **Datos Poblacionales** | ¿Qué población se usa como denominador? |
| | **Explorador de Tablas** | ¿Cuáles son los datos agrupados que hay detrás? |
| | **Análisis Avanzado** | ¿Cómo se ven cuatro análisis comunes en un solo lugar? |
| | **Ranking por Semana** | ¿Qué provincias lideran y cuáles subieron? |
| 🌦️ Entorno y Clima | **Clima Actual/Histórico** | ¿Qué temperatura y lluvia hubo? |
| | **Correlación Climática** | ¿El clima se adelanta a los casos? |
| | **Sindemias** | ¿Varios eventos están cargando juntos al sistema? |
| 🤖 Inteligencia | **Nowcasting** | ¿Cuántos casos faltan todavía en las últimas semanas? |
| | **Sistema de Alertas** | ¿Hay brotes automáticos que nadie buscó? |
| | **Gestión de Rumores** | ¿Qué se está publicando en los medios? |
| | **Monitor de Brotes** | ¿Hay brotes internacionales que convenga vigilar? |
| | **Asistente IA** | ¿Puedo preguntar en lenguaje normal? |
| | **Retraso de Reporte** | ¿Quién dejó de informar o va con atraso? |
| ℹ️ Otros | **Reporte Semanal (PDF)** | ¿Tengo un boletín listo para compartir? |
| | **Acerca de SEI** | ¿Quién hizo la herramienta y cómo contactar? |

**Regla de oro:** el tablero muestra **notificaciones**, no necesariamente todos los casos que ocurrieron. Antes de concluir que una enfermedad bajó, mirá **Retraso de Reporte**, **Monitoreo** o **Nowcasting**.

---

## 2. Home — Menú principal

**Para qué sirve:** es la puerta de entrada. Muestra el logo, el nombre del sistema y los enlaces a las 27 hojas, agrupados por tema.

**Cómo se usa:** abrir la app y hacer clic en la hoja que corresponda a la pregunta que se quiere responder. No tiene filtros.

**Qué muestra:** seis bloques —Resumen, Geografía, Análisis, Entorno y Clima, Inteligencia y Otros— con enlaces directos.

**Qué hacer con el resultado:** usar la tabla del punto 1 para elegir la hoja correcta.Para una reunión, conviene abrir primero **Perfil Provincial** o **Dashboard Principal**.

**Cautelas:** es solo un índice; no muestra datos epidemiológicos por sí mismo.

---

## 3. Dashboard Principal

**Para qué sirve:** dar una primera mirada general con fecha, año, evento, provincia y grupo etario elegidos.

**Cómo se usa:**
1. Elegir **Fecha inicial** y **Fecha final** (o dejar las que vienen).
2. En la barra lateral elegir **Año**, **Evento**, **Provincia** y **Grupo Etario**. “Todos” incluye todo.
3. Leer los indicadores y los gráficos.
4. Descargar los CSV de provincias, eventos, serie temporal y tabla mensual.

**Qué muestra:** casos en el rango, última semana con datos, provincia líder, evento líder, variación contra la semana anterior, gráficos por provincia, por evento, serie temporal mensual, vista jerárquica provincia → departamento y tabla resumen.

**Qué hacer con el resultado:** identificar qué evento y qué provincia concentran la notificación en el período elegido; usar los CSV para armar un informe propio.

**Cautelas:**
- El casillero **“Usar datos de muestra”** es solo para desarrollo: si está tildado, los números no son los reales. Desactivarlo para decisiones.
- La variación semanal puede estar afectada por el retraso de carga.
- No hay tasas en esta hoja: muestra casos; para tasas usar **Tasas de Incidencia** o **Perfil Provincial**.

---

## 4. Casos por Semana

**Para qué sirve:** comparar una misma semana epidemiológica entre distintos años, para un evento y grupo etario.

**Cómo se usa:**
1. Elegir **Evento**, **Grupo etario**, **Años** y **Semana**.
2. Revisar la pestaña **Comparación por año** o la de **Small multiples** (una grilla por año).
3. Ver la tabla de detalle.

**Qué muestra:** la evolución de los casos hasta la semana elegida, con un año por línea o por panel. Excluye la semana 53.

**Qué hacer con el resultado:** responder “¿la semana 20 de este año está por encima de la de los años anteriores?”. Es la comparación correcta entre años en curso.

**Cautelas:**
- La semana 53 se excluye a propósito por su irregularidad.
- Si se eligen muchos grupos etarios, las líneas pueden superponerse y dificultar la lectura.
- No corrige por población: para eso usar **Tasas de Incidencia**.

---

## 5. Monitoreo

**Para qué sirve:** revisar qué efectores o fuentes están informando y con qué regularidad y oportunidad.

**Cómo se usa:**
1. Elegir **Año**.
2. Elegir el nivel **Nacional** o **Provincial**; si elegí Provincial, elegir la **Provincia**.
3. Revisar la tabla de notificación por fuente y semana, y la tabla de **Regularidad y Oportunidad**.
4. Descargar los dos Excel: **Monitoreo** y **Regularidad/Oportunidad**.

**Qué muestra:** una matriz de efectores/orígenes por semana, con colores para los vacíos, y un resumen de regularidad y oportunidad de cada fuente.

**Qué hacer con el resultado:** detectar efectores que dejaron de cargar y pedir la regularización antes de publicar una caída de casos.

**Cautelas:**
- Un cero en la celda significa “sin notificación registrada”, no necesariamente “sin casos”.
- La tabla habla de **fuentes/efectores**, no de pacientes.
- Si no hay datos del año, la hoja pide ejecutar el ETL.

---

## 6. Calendario Epidemiológico

**Para qué sirve:** ver en formato calendario cuántos casos se notificaron en cada semana de cada año y tener una versión para imprimir.

**Cómo se usa:**
1. Elegir el **evento** (o “Todos”).
2. Leer el mapa de calor semana × año y los indicadores: total en el rango, semana más crítica y último corte.
3. En la pestaña del calendario tradicional, presionar **Generar PDF** y descargarlo.

**Qué muestra:** celdas con casos por semana y año, una semana destacada como la más crítica y un PDF A4 con el calendario del año.

**Qué hacer con el resultado:** ubicar rápidamente las semanas pico para considerarlas en el análisis o en la comunicación.

**Cautelas:**
- Si la generación del PDF falla, la hoja ofrece imprimir la vista desde el navegador.
- Los valores son notificaciones; la semana más crítica puede ser la que más se cargó, no la que más casos hubo.

---

## 7. Tendencias

**Para qué sirve:** analizar la serie histórica, separar estacionalidad y ruido, y probar modelos de predicción.

**Cómo se usa:**
1. Elegir **Patología**, **Año a Predecir** y **Modelo** (Prophet, SARIMA, SARIMA + Clima, ETS o Deseasonalizada).
2. Recorrer las pestañas: **Serie & Descomposición**, **Diagnóstico**, **Predicción** y **Comparación (Backtest)**.
3. Descargar los resultados si se necesitan.

**Qué muestra:** serie temporal histórica, descomposición STL, tests de estacionaridad, patrón estacional promedio, predicción del modelo elegido y comparación de modelos con backtest (se retiran las últimas semanas y se predice hacia adelante).

**Qué hacer con el resultado:** anticipar la magnitud y el momento probable del pico, y comparar qué modelo se comportó mejor en el pasado reciente.

**Cautelas:**
- Una predicción es una **estimación con incertidumbre**, no un dato.
- “SARIMA + Clima” usa temperatura como variable externa; eso no prueba que el clima cause el cambio.
- El backtest evalúa el pasado, no garantiza el futuro.

---

## 8. Perfil Provincial

**Para qué sirve:** tener en una sola pantalla casos, tasa, corredor endémico, alertas, retraso y calidad del dato de una provincia.

**Cómo se usa:**
1. Elegir **Año**, **Evento** y **Semana epidemiológica**.
2. En **Provincia** elegir “Todas” para la vista nacional o una provincia puntual. También se puede hacer clic en el mapa nacional.
3. Si hace falta, elegir **Departamento** y el **color del mapa** (Casos o Tasa x100k).
4. Usar **“Volver a vista nacional”** para regresar.
5. Recorrer las cinco pestañas: **Mapa y resumen**, **Curva y corredor**, **Perfil interno**, **Calidad y alertas**, **Sin dato / alcance**.
6. Descargar el resumen, la Región Sanitaria (Buenos Aires) o las alertas.

**Qué muestra:** mapa nacional con clic, mapas de departamentos y —para Buenos Aires— Regiones Sanitarias en paralelo, resumen por provincia, curva semanal con corredor de los 5 años previos, heatmap provincia × semana, principales departamentos, distribución por grupo etario, eventos de la semana, alertas automáticas, atraso de reporte y monitoreo de notificación.

**Qué hacer con el resultado:** es la hoja para la reunión provincial: decide dónde intervenir y verifica si el dato es confiable antes de interpretar la bajada.

**Cautelas:**
- La última semana puede estar incompleta.
- Las celdas vacías del heatmap pueden ser semanas sin casos **o** sin reporte: cruzar con **Calidad y alertas**.
- Las alertas comparan cada departamento con el Q75 de la misma semana de los 5 años previos y muestran solo situaciones con 5 casos o más.
- Los campos que no existen en la base (muertes, internación, sexo de casos, fecha del evento, vacunación, serotipos, genómica) se muestran explícitamente como **Sin dato**. Eso no significa cero.

---

## 9. Mapas Estáticos

**Para qué sirve:** ver la distribución geográfica de casos o tasas en provincias y departamentos.

**Cómo se usa:**
1. Elegir **Año**, **Evento** y **Métrica** (Casos o Tasa x100k).
2. Presionar **Generar Mapas**.
3. Descargar los Excel de provincia y de departamento.

**Qué muestra:** dos mapas coropléticos, uno por provincia y otro por departamento, con la intensidad según la métrica elegida.

**Qué hacer con el resultado:** detectar focos geográficos y priorizar provincias o departamentos para profundizar con **Perfil Provincial**.

**Cautelas:**
- La tasa puede verse alta en departamentos con poca población y pocos casos.
- Los mapas son una foto del año elegido, no una animación.

---

## 10. Mapa Animado

**Para qué sirve:** ver la propagación geográfica semana a semana, como una secuencia animada.

**Cómo se usa:**
1. Elegir **Año**, **Evento** y **Métrica**.
2. Ajustar la **velocidad** y el **rango de semanas** a animar.
3. Presionar **Generar Mapa Animado**.

**Qué muestra:** un mapa que va cambiando de color semana a semana según casos o tasa.

**Qué hacer con el resultado:** explicar visualmente cuándo empezó un brote y cómo se fue extendiendo; útil para presentaciones.

**Cautelas:**
- Es una herramienta visual: no reemplaza la tabla ni el análisis estadístico.
- Las últimas semanas pueden estar incompletas por retraso de notificación.

---

## 11. Semáforo de Riesgo

**Para qué sirve:** resumir el riesgo por departamento en verde, amarillo o rojo, sin que el usuario tenga que interpretar tasas.

**Cómo se usa:**
1. Elegir **Año**, **Evento** y **Semana epidemiológica**.
2. Ajustar los **pesos** del componente tasa y del componente corredor si se quiere cambiar la sensibilidad.
3. Presionar **Calcular Semáforo**.
4. Ver el mapa, el ranking y descargar la tabla.

**Qué muestra:** un índice formado por tres partes —tasa respecto del histórico, variación porcentual y posición en el corredor— con escala verde (bajo), amarillo (medio), rojo (alto) y gris (sin datos).

**Qué hacer con el resultado:** priorizar departamentos en rojo para verificarlos; usar el ranking para la lista de trabajo semanal.

**Cautelas:**
- Es un **índice sintético**: cambiar los pesos cambia el resultado. Documentar qué pesos se usaron.
- No mide capacidad del sistema de salud ni causalidad.
- Gris significa “sin datos”, no “sin riesgo”.

---

## 12. Corredores Endémicos

**Para qué sirve:** comparar la semana actual del año con el comportamiento histórico de los 5 años previos.

**Cómo se usa:**
1. Elegir uno o varios **Eventos**, **Año**, **Provincia**, **Departamento** y **Semana**.
2. Presionar **Generar Gráfico**.
3. Arrastrar la barra inferior del gráfico para hacer zoom.

**Qué muestra:** un corredor con cuartiles de los 5 años previos. Zonas: **Éxito** por debajo del Q25, **Seguridad** entre Q25 y Q50, **Alerta** entre Q50 y Q75 y **Brote** por encima del Q75. La línea negra es el año elegido.

**Qué hacer con el resultado:** pasar de “hay casos” a “hay más casos de lo habitual para esta semana”. Es la lectura correcta del riesgo.

**Cautelas:**
- El corredor depende de que existan 5 años de historia comparable.
- Con pocos casos, pasar de una zona a otra puede deberse al azar.
- Cambios de notificación pueden mover la línea sin cambio real en la enfermedad.

---

## 13. Tasas de Incidencia

**Para qué sirve:** comparar provincias, departamentos o Regiones Sanitarias con un denominador de población.

**Cómo se usa:**
1. Elegir **Año**, **Evento**, **Provincia** y **Departamento**.
2. Tildar **Ver por Región Sanitaria** si se quiere ese corte (cuando exista).
3. Presionar **Generar Tabla de Tasas**.
4. Descargar los Excel que correspondan.

**Qué muestra:** tablas con casos, población y tasa cada 100.000 habitantes para región sanitaria, departamento y provincia.

**Qué hacer con el resultado:** comparar jurisdicciones de distinto tamaño sin que el más poblado parezca siempre el más afectado.

**Cautelas:**
- La población es proyectada y puede cambiar entre versiones del dato.
- En jurisdicciones chicas, un caso mueve mucho la tasa.
- Si no hay datos de Región Sanitaria para la selección, la hoja lo avisa.

---

## 14. Análisis de Medianas

**Para qué sirve:** comparar la notificación actual contra la mediana histórica mediante un índice epidémico.

**Cómo se usa:**
1. Elegir **Evento**, **Año**, **Semana** y **Provincia**.
2. Presionar **Calcular Tabla**.
3. Descargar la tabla resultante.

**Qué muestra:** mediana semanal, mediana acumulada, índice epidémico semanal y acumulado, con la comparación por provincia/departamento.

**Qué hacer con el resultado:** detectar jurisdicciones que están por encima de su propio histórico, no solo por encima del promedio nacional.

**Cautelas:**
- Un índice mayor a 1 indica “por encima de la mediana”, no prueba un brote.
- La mediana puede ser cero en eventos de baja notificación; en ese caso el índice es inestable.

---

## 15. Datos Poblacionales

**Para qué sirve:** consultar la población que se usa como denominador en las tasas.

**Cómo se usa:**
1. Elegir el nivel **Provincia** o **Departamento**.
2. Elegir **Provincia** (“TOTAL DEL PAÍS” equivale a Nacional), **Año** y, si corresponde, **Departamento**.
3. Descargar el archivo.

**Qué muestra:** series de población por provincia o departamento y año.

**Qué hacer con el resultado:** auditar una tasa que parece rara o justificar el denominador usado en un informe.

**Cautelas:** son proyecciones/estimaciones, no un censo en tiempo real.

---

## 16. Explorador de Tablas

**Para qué sirve:** ver y descargar los datos agrupados, con filtros, sin gráficos.

**Cómo se usa:**
1. Elegir **Año(s)**, **Evento(s)** y por qué columnas **Agrupar** (Provincia, Departamento, Año, Semana, Evento o Grupo etario).
2. Leer la tabla ordenada por cantidad.
3. Descargar en Excel.

**Qué muestra:** conteos agregados de notificaciones según los campos elegidos.

**Qué hacer con el resultado:** responder preguntas puntuales (“¿cuántos casos de diarrea hubo en Córdoba en 2023?”) y preparar datos para otro análisis.

**Cautelas:** son números crudos de notificación; no calcula tasas ni corrige retrasos.

---

## 17. Análisis Avanzado

**Para qué sirve:** reunir cuatro análisis frecuentes en una sola hoja, con filtros propios para cada uno.

**Cómo se usa:**
1. Elegir el **tipo de análisis**: Tendencia Temporal, Correlación por Evento, Distribución por Grupo Etario o Comparativa por Departamento.
2. Completar los filtros que aparecen (evento, año, provincia).
3. Leer el gráfico correspondiente.

**Qué muestra:** serie de un evento, comparación de eventos por año, distribución etaria y comparación entre departamentos.

**Qué hacer con el resultado:** hacer una revisión rápida sin salir de una hoja.

**Cautelas:** cada análisis usa sus propios filtros; al cambiar de tipo, verificar los filtros nuevos antes de leer el resultado.

---

## 18. Ranking por Semana

**Para qué sirve:** ordenar provincias por cantidad de casos y ver cuáles subieron o bajaron de puesto en las últimas semanas.

**Cómo se usa:**
1. Elegir **Evento**, **Año**, **Últimas semanas** (entre 4 y 30) y **Métrica** (Casos o Tasa x100k).
2. Leer la tabla de posiciones y el cambio de puesto.
3. Descargar el CSV.

**Qué muestra:** ranking de provincias en la semana final y variación de posiciones en la ventana analizada.

**Qué hacer con el resultado:** detectar provincias que escalaron posiciones para investigarlas primero.

**Cautelas:**
- Subir de puesto es relativo: puede subir porque otras bajaron, no porque aumentaron los casos.
- Usar la métrica **Tasa x100k** para comparar jurisdicciones de distinto tamaño.

---

## 19. Clima Actual/Histórico

**Para qué sirve:** consultar el clima en tiempo real para una ciudad y el clima histórico de una estación meteorológica.

**Cómo se usa:**
1. Escribir una **ciudad/provincia** y presionar **Consultar Tiempo Real**.
2. Para el histórico: elegir **Provincia**, **Estación**, **Fecha de inicio** y **Fecha de fin**, y presionar **Consultar**.
3. Descargar los datos.

**Qué muestra:** temperatura y condiciones actuales si el servicio externo responde; series históricas de la estación elegida.

**Qué hacer con el resultado:** tener el contexto climático de una semana o compararlo con los casos en **Correlación Climática**.

**Cautelas:**
- El clima en tiempo real depende de un servicio externo y de una clave configurada en los secretos de la app. Si falta, la hoja lo avisa; nunca compartir esa clave.
- El histórico usa el archivo local de la app.

---

## 20. Correlación Climática

**Para qué sirve:** explorar si una variable climática se asocia con los casos con un desfase de semanas.

**Cómo se usa:**
1. Elegir **Evento epidemiológico**, **Año**, **Variable climática** (temperatura máxima, mínima o precipitación), **Provincia** y **Estación**.
2. Ajustar el **lag máximo** y el **lag a visualizar**; opcionalmente incluir años históricos.
3. Presionar **Calcular Correlación**.

**Qué muestra:** correlación r, valor p, lag óptimo, interpretación automática, gráfico de doble eje, barras de correlación por lag y dispersión.

**Qué hacer con el resultado:** generar la hipótesis de que, por ejemplo, la lluvia de hace 3 semanas se asocia con más casos; verificarla con vigilancia entomológica o ambiental.

**Cautelas:**
- **Correlación no es causalidad.** El clima puede ser un factor, pero también coincidir con estacionalidad o cambios de notificación.
- Probar muchos lags aumenta la chance de encontrar asociaciones por azar.
-una correlación “significativa” no prueba mecanismo biológico.

---

## 21. Sindemias

**Para qué sirve:** medir la presión simultánea de varios eventos sobre el sistema de salud.

**Cómo se usa:**
1. Elegir **Año** y un **Preset de sindemia** o armar una combinación personalizada (al menos 2 eventos).
2. Elegir el **nivel geográfico**, el **umbral** de carga y si se compara con el año anterior.
3. Presionar **Analizar Sindemia**.

**Qué muestra:** casos combinados por semana, pico, semanas por encima del umbral, alerta de colapso potencial, gráfico apilado, comparación con el año anterior, composición por evento y semanas de mayor carga.

**Qué hacer con el resultado:** anticipar semanas de alta presión conjunta y preparar recursos.

**Cautelas:**
- “Colapso potencial” es una **regla basada en un umbral**, no una medición real de camas o personal.
- Si el umbral está muy bajo, salta casi todas las semanas; la hoja sugiere subirlo al percentil 90 de la serie.
- No implica que los eventos se causen entre sí.

---

## 22. Nowcasting

**Para qué sirve:** estimar cuántos casos de las últimas semanas todavía no se registraron por retraso de notificación.

**Cómo se usa:**
1. Elegir **Evento**, **Año de análisis** y cuántas **Semanas recientes a corregir** (entre 2 y 6).
2. Elegir el **nivel geográfico** y, si corresponde, el **Departamento**.
3. Presionar **Calcular Nowcasting**.

**Qué muestra:** casos reportados, estimación actualizada, casos aún no reportados y una banda de incertidumbre, calculados con factores de completitud de años históricos.

**Qué hacer con el resultado:** no descartar una subida “porque las últimas semanas están bajas”; usar la estimación para dimensión del problema.

**Cautelas:**
- Es una **estimación**, no un dato oficial; nunca reemplaza la notificación.
- El resultado depende de los años históricos elegidos y de cuántas semanas se corrijan.
- Si se corrigen pocas semanas (2) se subestima el faltante; si se corrigen muchas (6) se puede sobreajustar.

---

## 23. Sistema de Alertas

**Para qué sirve:** escanear automáticamente todos los eventos y departamentos para encontrar brotes sin búsqueda manual.

**Cómo se usa:**
1. Elegir **Año de análisis** y **Semana epidemiológica**.
2. Ajustar los parámetros de sensibilidad y el **mínimo de casos** para mostrar.
3. Presionar **Escanear Brotes Automáticamente**.
4. Revisar las tarjetas rojas, amarillas y verdes; usar el buscador y la tabla descargable.

**Qué muestra:** resumen de alertas (brotes), precauciones, situaciones normales y pares analizados, con detalle por evento y departamento frente a cuartiles históricos y variación porcentual.

**Qué hacer con el resultado:** trabajar la lista de alertas rojas como prioridad semanal y verificar cada una con la jurisdicción.

**Cautelas:**
- Una alerta automática es una **señal**, no un brote confirmado.
- El mínimo de casos evita ruido, pero puede ocultar brotes pequeños.
- Los colores dependen del histórico disponible; sin historial aparece “sin historial”.

---

## 24. Gestión de Rumores

**Para qué sirve:** reunir noticias de salud de diarios argentinos para vigilancia basada en eventos.

**Cómo se usa:**
1. Presionar **Actualizar Noticias**.
2. Leer la lista de noticias encontradas y el resumen por medio.
3. Si hay problemas, abrir el desplegable **Estado de la conexión por sitio**.
4. Descargar las noticias si se necesitan.

**Qué muestra:** titulares, medio, fecha y enlace de las noticias relevantes, más un diagnóstico de sitios procesados y errores.

**Qué hacer con el resultado:** tomar cada nota como una pista y pedir confirmación oficial antes de difundirla.

**Cautelas:**
- Son noticias periodísticas: pueden ser incorrectas, estar duplicadas o referirse a un caso aislado.
- No mide incidencia ni gravedad.
- Si un sitio falla, se informa en el diagnóstico; eso no significa que no haya noticias.

---

## 25. Asistente IA

**Para qué sirve:** hacer preguntas en lenguaje natural (“casos de diarrea en Buenos Aires entre 2020 y 2022”) y obtener tablas y gráficos.

**Cómo se usa:**
1. Escribir la pregunta en el cuadro de texto; hay ejemplos en el panel de ayuda.
2. Presionar **Consultar**.
3. Revisar los **Parámetros Detectados** (provincias, departamentos, eventos y años).
4. Ver resultados, primeras 10 filas, gráfico y descargar el CSV completo.

**Qué muestra:** los filtros que entendió el sistema, métricas rápidas, tabla de resultados, visualización según el tipo elegido (barras por provincia, por evento, línea de tiempo o sin gráfico) y el CSV completo.

**Qué hacer con el resultado:** responder preguntas rápidas sin saber SQL; verificar siempre que los parámetros detectados sean los que se querían.

**Cautelas:**
- Es un sistema **basado en reglas**, no un modelo generativo: reconoce provincias, departamentos, eventos y años por texto.
- Tolera errores ortográficos, pero puede interpretar mal una pregunta ambigua.
- En pantalla se muestran solo 10 filas; descargar el CSV para ver todo.

---

## 26. Retraso de Reporte

**Para qué sirve:** detectar qué provincias y eventos dejaron de reportar o lo hacen con atraso respecto del corte nacional.

**Cómo se usa:**
1. Elegir **Año** y **Evento** (o “Todos los eventos”).
2. Recorrer las pestañas **Por provincia**, **Por evento** y **Mapa de calor de reporte**.
3. Ajustar **Semanas a mostrar** en el mapa de calor.
4. Descargar el CSV.

**Qué muestra:** semanas de atraso respecto del corte con colores —verde al día (0–1 semana), naranja 2 semanas, rojo 3 o más— y un mapa de calor provincia × semana con huecos de reporte.

**Qué hacer con el resultado:** pedir la carga pendiente a la provincia antes de comparar su número con el del resto del país.

**Cautelas:**
- La base registra **fecha de registro**, no fecha de inicio del cuadro.
- Una celda blanca puede ser “sin casos” o “sin reporte”: la hoja no puede distinguirlos.
- Un evento con muchas semanas de atraso puede haber dejado de circular o haber dejado de notificarse; requiere verificación.

---

## 27. Reporte Semanal (PDF)

**Para qué sirve:** generar un boletín semanal listo para imprimir o compartir.

**Cómo se usa:**
1. Elegir **Año**, **Evento** y cuántas **Semanas en la serie** (entre 4 y 52).
2. Presionar **Generar reporte**.
3. Descargar el **PDF** o el **HTML**; si el PDF no se genera, usar el HTML e imprimirlo desde el navegador.

**Qué muestra:** resumen de la semana, eventos y provincias con más casos, serie de las últimas semanas y comparación por semana epidemiológica entre años.

**Qué hacer con el resultado:** circular el boletín en la reunión semanal o enviarlo a los referentes.

**Cautelas:**
- La generación de PDF puede fallar en algunos entornos; por eso existe la alternativa HTML.
- El boletín replica notificaciones: incluir la fecha de corte y aclarar que las últimas semanas pueden estar incompletas.

---

## 28. Acerca de SEI

**Para qué sirve:** presentar la herramienta y los datos de contacto.

**Cómo se usa:** abrir la hoja desde el bloque **Otros**. No tiene filtros.

**Qué muestra:** una breve descripción del sistema, el autor y el correo de contacto.

**Qué hacer con el resultado:** consultar quién mantiene la aplicación ante consultas o pedidos.

**Cautelas:** no contiene datos epidemiológicos.

---

## 29. Monitor de Brotes

**Para qué sirve:** vigilar brotes y emergencias sanitarias internacionales a partir de fuentes externas, para tener contexto antes de que un evento llegue al país o a la región.

**Cómo se usa:**
1. Abrir la hoja desde el bloque **Inteligencia**. La carga es automática.
2. Leer los cuatro indicadores: **Alerta**, **Advertencia**, **Vigilancia** y **Total Brotes**.
3. Filtrar por **Nivel de alerta** y por **Fuente**.
4. Buscar por **enfermedad o ubicación**.
5. Revisar el mapa mundial, la cinta de titulares y la tabla de detalle.
6. Descargar **Excel** o **CSV**.

**Qué muestra:** un mapa mundial con puntos coloreados según el nivel, una cinta con los titulares más recientes y una tabla con enfermedad, ubicación, nivel, casos, fuente, enlace, tiempo transcurrido y fecha. Las fuentes son WHO Disease Outbreak News, CDC Health Alert Network, Outbreak News Today y CIDRAP.

**Qué hacer con el resultado:** usar una alerta roja como **señal para verificar** y para anticipar el riesgo de ingreso al país; ampliar la información en el enlace de la fuente original.

**Cautelas:**
- Depende de internet y de APIs/RSS externos: si una fuente falla o cambia, la hoja puede mostrar menos brotes o directamente un aviso de error.
- La clasificación en alerta, advertencia o vigilancia es **automática por palabras clave**, no una evaluación epidemiológica.
- Puede haber noticias duplicadas, antiguas o sobre eventos ya cerrados; verificar siempre en la fuente original (columna **URL**).
- La columna **Casos** puede estar vacía: no todas las noticias informan cantidad.
- La leyenda **Última actualización** es la hora de carga de la página, no la fecha de la noticia.
- **No es vigilancia oficial de Argentina** ni reemplaza al SNVS: es una señal para consultar con epidemiología.

---

## 30. Límites generales de los datos

Vale para casi todas las hojas y conviene decirlo al presentar resultados:

1. **Es notificación, no incidencia real.** Un caso aparece cuando se registra, no cuando ocurrió.
2. **ANIO y SEMANA vienen de la fecha de registro clínico**, no de la fecha del evento.
3. **Las últimas semanas están incompletas.** Por eso existen **Nowcasting**, **Retraso de Reporte** y **Monitoreo**.
4. **Faltan variables clave.** No hay muertes, internación, sexo de los casos, fecha del evento, localidad, vacunación ni serotipos en la base semanal. Cuando corresponde, se muestra **Sin dato**; eso **no significa cero**.
5. **No hay genómica en `epitools`.** Esa vigilancia vive en TableroNacional (**Geno** y **GenoProv**). No mezclarla acá.
6. **Las tasas usan población proyectada** y en jurisdicciones chicas pocos casos mueven mucho la tasa.
7. **Los modelos y umbrales dan señales, no certezas.** Corredores, semáforo, alertas, nowcasting y predicciones requieren verificación epidemiológica.
8. **No se afirma causalidad.** Las asociaciones (por ejemplo con el clima) son observacionales.
9. **El impacto, si se informa, se expresa como PIF con escenarios**, nunca como una cifra única supuestamente exacta.
10. **Monitor de Brotes es vigilancia internacional basada en fuentes externas** (OMS, CDC y medios especializados). No es un dato del SNVS ni confirma casos en Argentina; sirve como señal para verificar.

---

## 31. Glosario mínimo

- **SE (semana epidemiológica):** semana de referencia de vigilancia; inicia en domingo y la SE 1 contiene el 4 de enero.
- **Evento:** enfermedad o condición vigilada; en el corte actual aparecen bronquiolitis, diarreas, ETI/influenza, IRAG y neumonía.
- **Notificación:** registro de un caso en el sistema.
- **Tasa x100k:** casos divididos por población y multiplicados por 100.000.
- **Corredor endémico:** rango esperado según los 5 años previos (Q25, Q50, Q75).
- **Q25 / Q50 / Q75:** cuartiles; por debajo del Q25 se considera éxito, por encima del Q75 brote.
- **Índice epidémico:** casos actuales divididos por la mediana histórica.
- **STL:** separación de una serie en tendencia, estacionalidad y ruido.
- **Backtest:** probar un modelo contra semanas que se sacaron del histórico.
- **Lag:** desfase en semanas entre dos series (por ejemplo clima y casos).
- **Nowcasting:** estimación de casos aún no notificados en las semanas recientes.
- **Regularidad / Oportunidad:** proporción de semanas informadas y atraso del último dato, respectivamente.
- **PIF:** potencial impacto evitable, expresado con escenarios.
- **Alerta / Advertencia / Vigilancia:** niveles que asigna **Monitor de Brotes** según palabras clave de la noticia; son una señal, no una clasificación epidemiológica oficial.

---

## Anexo. Correspondencia archivo ↔ hoja del menú

Esta tabla permite auditar que no falta ninguna página. Son **27 archivos** en `pages`, **27 enlaces** en `Home.py` y **27 secciones** en esta guía.

| # | Archivo | Hoja visible del menú | Sección |
|---|---|---|---|
| 1 | `1_Dashboard.py` | Dashboard Principal | 3 |
| 2 | `3_CasosSemana.py` | Casos por Semana | 4 |
| 3 | `10_Monitoreo.py` | Monitoreo | 5 |
| 4 | `8_Calendario.py` | Calendario Epidemio. | 6 |
| 5 | `14_Tendencia.py` | Tendencias | 7 |
| 6 | `26_PerfilProvincia.py` | Perfil Provincial | 8 |
| 7 | `4_Mapas.py` | Mapas Estáticos | 9 |
| 8 | `19_MapaAnimado.py` | Mapa Animado | 10 |
| 9 | `22_Semaforo.py` | Semáforo de Riesgo | 11 |
| 10 | `2_Corredores.py` | Corredores Endémicos | 12 |
| 11 | `5_Tasas.py` | Tasas de Incidencia | 13 |
| 12 | `9_Mediana.py` | Análisis de Medianas | 14 |
| 13 | `7_Poblacion.py` | Datos Poblacionales | 15 |
| 14 | `6_Tablas.py` | Explorador de Tablas | 16 |
| 15 | `15_Avanzado.py` | Análisis Avanzado | 17 |
| 16 | `23_Ranking.py` | Ranking por Semana | 18 |
| 17 | `12_Clima.py` | Clima Actual/Histórico | 19 |
| 18 | `20_CorrelacionClima.py` | Correlación Climática | 20 |
| 19 | `21_Sindemias.py` | Sindemias | 21 |
| 20 | `17_Nowcasting.py` | Nowcasting | 22 |
| 21 | `18_Alertas.py` | Sistema de Alertas | 23 |
| 22 | `11_Rumores.py` | Gestión de Rumores | 24 |
| 23 | `13_IA.py` | Asistente IA | 25 |
| 24 | `24_RetrasoReporte.py` | Retraso de Reporte | 26 |
| 25 | `25_ReporteSemanal.py` | Reporte Semanal (PDF) | 27 |
| 26 | `30_About.py` | Acerca de SEI | 28 |
| 27 | `24_DiseaseOutbreaks.py` | Monitor de Brotes | 29 |

**Sobre la numeración de archivos:** después de `15` sigue `17`, y después de `26` sigue `30`. **No existen** los archivos `16`, `27`, `28` ni `29`: son huecos heredados de versiones anteriores, no páginas perdidas. El número de archivo no coincide con el número de sección de la guía.

**Sobre `24_DiseaseOutbreaks.py` (Monitor de Brotes):** está en `master`, enlazada en el bloque **Inteligencia**. Se alimenta de fuentes externas y no usa la base semanal.

---

*Documento de apoyo para el uso de SEI / epitools. No reemplaza los protocolos epidemiológicos ni la verificación con las jurisdicciones.*
