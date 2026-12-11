# Laboratorio 7 · Respuestas · E007

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
Con 1 2 y 8 sesiones he tenido 2.4 4.8 y 5.3 llamadas/s y 469 480 y 2332 ms p95 respectivamente Pondría 2 porque no compensa el beneficio con la ralentización que sufre el sistema docs/bitacora/lab7/evidencia/casos/20261206T165917Z_C01_entender.txt docs/bitacora/lab7/evidencia/casos/20261206T171001Z_C01_validar.txt

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
resmgr cpu quantum 60 % significa que están esperando a la cpu debido a que la version Free solamente deja usar 2 docs/bitacora/lab7/evidencia/casos/20261206T170223Z_C01_diagnosticar.txt

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
2.4 x 0.397 = 0.95 / 4.8 x 0.409 = 1.96 / 5.3 x 1.43 = 7.6 Sale más o menos el número de sesiones por lo que parece ser válido docs/bitacora/lab7/evidencia/casos/20261206T171019Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Con Literales variables de enlace y CURSOR_SHARING tenemos 5047 y 11160 28 y 820 y 28 y 1420 ms respectivamente docs/bitacora/lab7/evidencia/casos/20261206T171358Z_C03_validar.txt docs/bitacora/lab7/evidencia/casos/20261206T171533Z_C03_observar.txt

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
Porque el codigo sigue siendo erróneo de esta manera solamente lo tapamos En V$SQL salen un montón de SQL_ID distintos con la misma FORCE_MATCHING_SIGNATURE 1200 en mi caso docs/bitacora/lab7/evidencia/casos/20261206T171301Z_C03_diagnosticar.txt

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
Antes eran 5456 bloques 1 pasada y 9660 ms Después 0 bloques en memoria y 2720 ms El disparador ponía la memoria en manual con 1 MB para ordenar docs/bitacora/lab7/evidencia/casos/20261206T171705Z_C04_diagnosticar.txt docs/bitacora/lab7/evidencia/casos/20261206T171848Z_C04_observar.txt

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
Debido a que mientras que el informe completo debe ordenar el millón entero de filas lo cual no cabe dentro de un MB el TOP 100 solo debe guardar las 100 primeras lo que requiere muchísimo menos almacenamiento docs/bitacora/lab7/evidencia/casos/20261206T171848Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1)
El codigo postal es un texto y le llega un número asi que se convierte la columna y por lo tanto ya no se usa el índice docs/bitacora/lab7/evidencia/casos/20261206T172941Z_C07_diagnosticar.txt

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
Para V1 y V2 tenemos 5227 y 95 lecturas y 210 y 2.8 ms respectivamente EXPLAIN PLAN no lo vio porque no se ejecuta nada y toma la variable como texto puro docs/bitacora/lab7/evidencia/casos/20261206T172937Z_C07_entender.txt docs/bitacora/lab7/evidencia/casos/20261206T172947Z_C07_validar.txt

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
Antes teniamos 3 estimadas y 56 reales después 50 Se separan en el Id 3 docs/bitacora/lab7/evidencia/casos/20261206T173112Z_C08_diagnosticar.txt docs/bitacora/lab7/evidencia/casos/20261206T173118Z_C08_validar.txt

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Debido a que este pensaba que ciudad y comunidad no tienen correlación alguna siendo que en realidad cada ciudad puede estar unicamente en una comunidad al mismo tiempo docs/bitacora/lab7/evidencia/casos/20261206T173109Z_C08_entender.txt

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Según estadísticas 100 filas reales 200100 Pasa de NESTED LOOPS con 212222 lecturas a HASH JOIN con 5923 docs/bitacora/lab7/evidencia/casos/20261206T173312Z_C12_entender.txt docs/bitacora/lab7/evidencia/casos/20261206T173324Z_C12_validar.txt

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
La tarea automática tiene su propia ventana de tiempo y llegará tarde hay que recogerlas al final del mismo proceso de carga cuando este acabe docs/bitacora/lab7/evidencia/casos/20261206T173327Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
Pendientes con PUBLISH = FALSE DBA_TAB_PENDING_STATS las probé en mi sesión PLAN_TABLE 185277 publiqué DBA_TAB_STATISTICS restauré DBA_TAB_STATS_HISTORY y bloqueé STATTYPE_LOCKED docs/bitacora/lab7/evidencia/casos/20261206T173431Z_C13_solucionar.txt docs/bitacora/lab7/evidencia/casos/20261206T173452Z_C13_observar.txt

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
El error ORA-20005 que corresponde a estadísticas bloqueadas Se desbloquean o se las fuerza force => TRUE para obtenerlas docs/bitacora/lab7/evidencia/casos/20261206T173452Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Pasamos de 5265 a 118 lecturas Lo creé en invisible y activé el optimizer_use_invisible_indexes únicamente para mi sesión docs/bitacora/lab7/evidencia/casos/20261206T173552Z_C14_solucionar.txt docs/bitacora/lab7/evidencia/casos/20261206T173555Z_C14_validar.txt

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
10402 KB en los dos sin el índice 9007 Es decir que aunque no se vea se actualiza igual docs/bitacora/lab7/evidencia/casos/20261206T173603Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
SLI p95 de la búsqueda por CP SLO menos de 20 ms De 510 ms a 1.18 ms He usado las instantáneas AWR 15 y 16 docs/bitacora/lab7/evidencia/casos/20261206T173845Z_C17_entender.txt docs/bitacora/lab7/evidencia/casos/20261206T174101Z_C17_validar.txt

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
Los tres apuntaban al mismo SQL 0dbx7196jdajy ASH lo veía en CPU AWR con 5228 lecturas por ejecución y ADDM pedía pasarle el Tuning Advisor Lo que no decían es que fallaba el tipo de dato Solamente cambié la llamada a buscar_cp_v2(TO_CHAR(:cp)) docs/bitacora/lab7/evidencia/casos/20261206T173853Z_C17_diagnosticar.txt docs/bitacora/lab7/evidencia/casos/20261206T173856Z_C17_solucionar.txt

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
El lunes tenemos 1767728868 con 194 el martes 2571571058 con 5227 y con línea base 1767728868 con 193 PLAN_HASH_VALUE y lecturas docs/bitacora/lab7/evidencia/casos/20261206T174211Z_C18_entender.txt docs/bitacora/lab7/evidencia/casos/20261206T174222Z_C18_solucionar.txt

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
No fue aceptado porque era peor Necesitaria quitar el SIZE 1 de PEDIDO que es lo que borra el histograma docs/bitacora/lab7/evidencia/casos/20261206T174229Z_C18_observar.txt

## Parte G · Incidente 1 · INC-608
- **Síntoma (con números):** En el informe por estado para 'D' estimaba 250000 filas y eran 28007
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 y RB-2 Con t6 estad PEDIDO vi que ESTADO no tenía histograma docs/bitacora/lab7/evidencia/herramientas/20261206T174525Z_t6-estad.txt
- **Causa raíz:** METHOD_OPT estaba en SIZE 1
- **Arreglo aplicado (órdenes exactas) y por qué ese:** SET_TABLE_PREFS('T6','PEDIDO','METHOD_OPT','FOR ALL COLUMNS SIZE AUTO') y GATHER_TABLE_STATS('T6','PEDIDO', method_opt => 'FOR ALL COLUMNS SIZE AUTO FOR COLUMNS ESTADO SIZE 254', no_invalidate => FALSE) para recuperar el histograma y que no se vuelva a perder
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261206T174730Z_INC-608_verificar.txt
- **Prevención (qué evitaría que se repita):** No dejar la tabla con SIZE 1

## Parte G · Incidente 2 · INC-609
- **Síntoma (con números):** Los informes de T6_APP iban mal con sort_area_size en 64 KB
- **Playbook y pasos seguidos (herramientas y vistas):** PB-4 Miré DBA_TRIGGERS y V$SQL_WORKAREA
- **Causa raíz:** Un disparador de logon que bajaba la memoria
- **Arreglo aplicado (órdenes exactas) y por qué ese:** DROP TRIGGER [nombre_del_disparador]; así las sesiones vuelven a AUTO
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261206T175140Z_INC-609_verificar.txt
- **Prevención (qué evitaría que se repita):** No tocar la memoria con disparadores de logon

## Parte G · Incidente 3 · INC-611
- **Síntoma (con números):** En Ciudad0471 / COM13 estimaba 3 clientes y había 45
- **Playbook y pasos seguidos (herramientas y vistas):** PB-2 y RB-2 Miré DBA_STAT_EXTENSIONS y las estadísticas de las columnas
- **Causa raíz:** Las dos columnas van relacionadas y el optimizador no lo estaba teniendo en cuenta
- **Arreglo aplicado (órdenes exactas) y por qué ese:** GATHER_TABLE_STATS('T6','CLIENTE', method_opt => 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 254 (CIUDAD, COMUNIDAD)', no_invalidate => FALSE) para que cuente la combinación Quedó en 50
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261211T092640Z_INC-611_verificar.txt
- **Prevención (qué evitaría que se repita):** Dejar el grupo de columnas puesto en las recogidas

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
El del código postal cambiando una llamada el p95 bajó de 510 a 1.18 ms y las lecturas de 5228 a 93 Y si falla se vuelve a la V1 docs/bitacora/lab7/evidencia/casos/20261206T174101Z_C17_validar.txt

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
C05 Con el hint de NESTED LOOPS hacía 646283 lecturas y sin él 6661 Mejor no forzar planes a lo loco docs/bitacora/lab7/evidencia/casos/20261206T172330Z_C05_validar.txt