# Mapa de tramos de caminos vecinales

Abrir `mapa_tramos.html` con doble clic. Necesita internet para el mapa base y las capas del INE.

## Qué datos ofrece cada geoportal

**INE, portal geoestadístico (GeoNode + GeoServer).** Es el que sirve.

| Capa | Nombre en GeoServer | Contenido |
|---|---|---|
| Red vial 2022 | `geonode:V_as_Paraguay_INE_20221` | 391.538 segmentos. Atributos: departamento, distrito, área urbana/rural, nombre, tipo de vía (Camino Rural, Ruta Nacional…) y calzada (Tierra, Asfalto, Ripio, Empedrado…). |
| Vías principales | `geonode:Vias_Principales_2022` | Rutas nacionales y departamentales. |
| Localidades (centroides) | `geonode:barloc_centroide_id2` | 8.002 barrios y localidades. |
| Departamentos | `geonode:Departamentos_Paraguay_INE_2022` | Límites. |
| Puestos de peaje | `geonode:Puestos_de_Peajes` | 19 puntos. El ícono es `way.svg` del GeoServer y se guarda en `data/iconos/`. |
| Iluminación nocturna | `geonode:iluminacion2` | Ráster con 8 clases de luminosidad. Solo se puede ver por WMS. |

La iluminación nocturna, las vías principales y las zonas inundables arrancan apagados. Cada capa se prende y se apaga con la casilla de su título en la barra lateral, o con el botón de capas del mapa; las dos formas quedan sincronizadas. La descripción de cada capa opcional se colapsa cuando está apagada. Arriba de la barra lateral hay un buscador: filtra los tramos por texto (nombre, localidad, departamento o programa, sin importar tildes) por departamento y por programa o financiamiento, en la tabla y en el mapa, y acerca el mapa a los que coinciden. El filtro de programas tiene dos grupos: por organismo o fuente (BID, CAF, FONPLATA, FOCEM, UEP del MOPC, fondos locales o Tesoro) y por programa o préstamo (PR-L1084, PR-L1092, PR-L1196, Caminos Vecinales y Puentes fase 3 de la CAF, Ruta de la Producción, Plan Central 2, Ley 7527/2025, Cartera MOPC y mantenimiento MOPC). Se arma leyendo el texto del campo programa de cada tramo, así que un tramo puede aparecer en más de un grupo (por ejemplo, PR-L1084 y UEP); el número entre paréntesis es la cantidad de tramos de cada opción. El enlace «limpiar», al lado de «ver lista», borra el filtro y vuelve a mostrar todos los tramos. El botón «, debajo del zoom, oculta la barra lateral; ☰ la vuelve a mostrar. Al hacer clic en un departamento, el mapa se acerca a él y su borde late con el mismo halo que los tramos. Los tramos y las rutas tienen prioridad: un clic sobre ellos abre su ficha. La versión liviana lleva los límites departamentales simplificados a ~1 km para que también se puedan cliquear. Para abrir el mapa con alguna activa, agregar `#capas=ilum`, `#capas=vias`, `#capas=inund` o una combinación (`#capas=vias,inund`) al final de la dirección.

**Zonas inundables.** Ni el INE ni el MOPC publican una capa nacional de zonas inundables, así que se usa el mapa global de amenaza de inundación fluvial de Copernicus (Global River Flood Hazard Maps v2.1.2, CEMS-GloFAS, JRC; licencia CC BY 4.0; [descarga](https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/CEMS-GLOFAS/flood_hazard/)). Es el área que cubriría una crecida de ríos con período de retorno de 100 años (1 % de probabilidad por año), modelada con LISFLOOD sobre un relieve de ~90 m, en cuatro clases de profundidad: menos de 1 m, 1–3 m, 3–10 m y más de 10 m. No incluye el cauce permanente de los ríos ni los anegamientos por lluvia local, y en el Chaco plano puede marcar como inundables zonas que solo se anegan. Las cuatro baldosas de 10° que cubren Paraguay están en `fuentes/glofas/`. `scripts/inundables.py` las une, junta los píxeles en celdas de ~300 m (se pinta la celda si al menos un tercio está inundado, con la clase promedio), recorta al contorno de Paraguay y guarda un PNG ya proyectado en Web Mercator (`data/inundables.png`; `data/inundables_liviano.png`, de ~600 m, para la versión liviana). Con esa regla queda inundable el 29 % del país, sobre todo el Chaco, Ñeembucú y las riberas de los ríos Paraguay, Pilcomayo y Tebicuary. El mapa completo lleva la imagen adentro; la versión liviana la pide a GitHub Pages.

La capa «Vías principales» pinta cada ruta nacional con el color de la infografía de ABC Color sobre la nueva nominación del MOPC (Resolución 1090/2019, 10-sep-2019). Al hacer clic se ve el número, el inicio, el fin y la longitud oficial; la barra lateral tiene la misma tabla. Las rutas departamentales (en gris) también se pueden cliquear. Al hacer clic en una ruta o un tramo, en el mapa o en la tabla, la línea se resalta con un halo que late unos 3 segundos y se apaga.

Inicio, fin y longitud oficial se verificaron con el Mapa Vial del MOPC, corte de inventario dic-2025, versión 2 (publicado en mar-2026, [PDF](https://mopc.gov.py/uplmoo9eib8eefou3ooze4y/2026/03/mapa-inventario_2025-v2.pdf)): su cuadro de rutas nacionales tiene los mismos km que la Resolución 1090/2019 (total 8.767 km). El trazado de las 22 rutas nacionales sigue ese mapa. En la capa de vías principales del INE cada ruta venía cortada (la PY17 tenía un hueco de 68 km; la PY16, de 69 km) y con pedazos sueltos con el número de otra ruta. `scripts/rutas_mopc.py` rasteriza el PDF del MOPC, separa la red de rutas nacionales (línea rosada, o negra con borde rosado), la georreferencia (UTM 21S, 1:1.250.000) y busca para cada ruta el camino más corto sobre la red vial del INE que siga esa traza. Donde la red del INE no tiene camino y el MOPC sí dibuja la ruta, ese pedazo se lee del mapa del MOPC (precisión de unos 150 m): la PY17 entre Ypejhú y Salto del Guairá por la frontera (147 km), la PY22 al norte de Nueva Germania (21 km) y algunos tramos del Chaco en la PY08, PY15 y PY16. Tres extremos se fijaron a mano, con su motivo, en `scripts/rutas_mopc_extremos.json`: la PY13 empieza en Paso Yobái, la PY20 en San Patricio y la PY17 se guía por Ypejhú. El popup muestra la longitud oficial y la del trazado; todas quedan dentro de ±10 % de la oficial (la PY08 da 630 km contra 588; la PY21, 338 contra 309; la PY17, 354 contra 380). Las rutas departamentales siguen tal como vienen en la capa del INE. `scripts/simplificar_rutas.py` agrupa la capa por ruta, reemplaza las nacionales por las de `data/rutas_mopc.geojson` y simplifica todo en `data/rutas.geojson`.

- Descarga en GeoJSON (WFS):
  `https://geonode.ine.gov.py/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=CAPA&outputFormat=application/json&srsName=EPSG:4326`
- Filtrar con `&CQL_FILTER=DesRodaVia='Tierra' AND AREA<>'1'`.
- Recortar con `&bbox=minLon,minLat,maxLon,maxLat,EPSG:4326` (versión 1.1.0).

Según esta capa, Paraguay tiene unos 141.000 km de caminos rurales de tierra.

**MOPC, sgeMap (MapServer).** Permite descargar en GeoJSON, pero solo la geometría, sin atributos: no hay nombre, tipo de calzada ni estado.

- Endpoint: `https://www.mopc.gov.py/cgi-bin/mapserv?map=/var/www/html/sgeMap/mopc00.map&service=WFS&version=1.0.0&request=GetFeature&typeName=tramos_lineas&outputFormat=geojson`
- Capas: `tramos_lineas` (106 tramos, sin nombre) y `Vias` (416.622 segmentos).
- `Vias` va en `mopcVIAS.map`. En GeoJSON el servidor corta la descarga con un error, así que conviene pedirla en GML.

## Cómo se dibujaron los tramos

`scripts/rutear.py` traza cada tramo como la ruta más corta sobre la red vial del INE entre sus localidades extremas. Los extremos se definen en `scripts/tramos_def.py` y los km obtenidos se comparan con los oficiales:

- **coincide:** diferencia de hasta 15 %.
- **aproximado:** diferencia de hasta 40 %.
- **dudoso:** diferencia mayor. Se dibuja con línea punteada.

En los tramos que empiezan en una ruta («Ruta 10 – …»), el punto de inicio se ajustó para igualar los km oficiales.

Cuando un extremo no figura en el INE (Cruce 65, el río Curuguaty'i), se ubicó sobre la red con los km oficiales. En esos tramos la calidad dice «extremo ubicado con los km oficiales», porque el largo ya no sirve para validar el trazado.

## Verificación de tramos (octubre 2026)

Se revisaron los tramos dudosos, los aproximados, los que no tenían km oficial y los que no estaban ubicados. Fuentes:

- MOPC: Balance Anual de Gestión Pública 2021 y notas de prensa en mopc.gov.py.
- Cartera de Proyectos del MOPC, publicada en informacionpublica.paraguay.gov.py.
- Patrulla Caminera, Agencia IP, ABC Color, Última Hora y La Nación.
- Llamado BID LPI 29/2018 (PR-L1092).
- Leyes de préstamo: Ley 7586/2025 (CAF fase 3) y Ley 7704/2026 (BID PR-L1196, expediente SILpy 155164), con sus anexos de tramos.
- Mapas MOPC de San Pedro, Canindeyú, Caazapá, Caaguazú, Itapúa, Concepción, Misiones y Alto Paraná: Inventario Vial (corte dic-2025), Obras en Ejecución 2026 y, para Canindeyú, Misiones y Alto Paraná, Mapa Vial 2026. Se georreferenciaron con las localidades y se superpusieron los tramos.

Resultados:

- **Nueva Germania – Cruce 65 y Cruce 65 – Tacuatí:** Cruce 65 queda sobre el camino Nueva Germania – Tacuatí (PY11), a unos 14,6 km de Tacuatí. El primer tramo pasa de dudoso a aproximado (48,7 km frente a 40 km).
- **La Paloma – Santa Clara:** los 8,92 km arrancan en el camino a Puerto Adela (D086), no en el casco urbano.
- **San Vicente – Itanará:** los 20,46 km del lote BID (Ecomipa, inaugurado en febrero de 2023) van por la D005 desde San Vicente Pancholo hacia Villa Ygatimí, no hasta Itanará. Lo indican la red del INE, que tiene asfaltada la D005 en ese tramo, la imagen satelital y la nota de inauguración, que ubica un puente del lote en el tramo San Vicente – Villa Ygatimí. Se dibuja hasta donde termina el asfalto. El punto final oficial no se publicó. El «Itanará» del nombre sería la localidad Arroyo Itamará, sobre la D005 (Inventario MOPC 2025); desde Villa Ygatimí hay otro lote en ejecución en 2026 hacia Arroyo Itanará (20,84 km).
- **Con km oficiales nuevos:** Yuty – 3 de Mayo (26 km), Gral. Morínigo – Caazapá (37,93 km) y Cruce Kimex – Carlos Antonio López (57,22 km, en ejecución con BID).
- **Ubicados por primera vez:** Guajayví – Río Curuguaty'i (32 km), Nueva Esperanza – Laurel – Acceso a Santa Lucía (39,51 km) y Cruce Alpa – Lima (15,93 km, en ejecución, en Caazapá y no en Caaguazú).
- **Lima – Quiindy:** Quiindy se ubicó con el Inventario MOPC 2025, unos 4 km antes de Naranjito. Lima – Quiindy da 25,0 km (oficial 24,10) y coincide.
- **Nueva Esperanza – Laurel – Acceso a Santa Lucía:** va por Laurel y la D087 hasta la PY03 (39,2 km frente a 39,51 km). Antes se dibujaba hasta la colonia Santa Lucía (Itakyry, 34,4 km), pero ese camino sigue sin asfaltar: en abr-2026 aún buscaba financiamiento (La Nación).
- **PR-L1196 (BID 6020/OC-PR, USD 75 millones):** Ley 7704/2026, sancionada el 12-ago-2026 y promulgada el 02-sep-2026. El Anexo Único, Cuadro 1, lista 7 caminos que suman 123,79 km; en el mapa suman 123,0 km.
  - Coinciden: Carayaó – Cerro Corá – Nicolás Bo (12,9 km frente a 12,06), Maracaná – Arroyo Kanguery (20,9 frente a 18,38) y Abaí – Tarumá – Tuna (27,8 frente a 29,22).
  - Cristo Rey – Asent. 24.000 – A° Norte – Carpa Cue es aproximado (27,7 frente a 35,19).
  - Laurel – Santa Lucía queda como dudoso (15,9 frente a 11,32): se dibuja el camino de tierra de Laurel hasta la D087 asfaltada, y no se publicó qué parte de ese camino es la obra.
  - Ruta 13 – Bella Vista se corta en los 13,00 km oficiales: se dibujan los últimos 13 km por la D019 hasta Bella Vista (Yhú), que incluyen la mayor parte del tramo de tierra.
  - Ruta PY07 – San Alberto Sur (4,62 km) es nuevo y de baja confianza: San Alberto Sur no figura en ninguna fuente, tampoco en los mapas MOPC 2026 de Alto Paraná. Antes se dibujaba desde Cruce San Alberto, casi todo por la D026 ya asfaltada. Ahora se dibuja el camino de tierra que sale de la PY07 unos 5 km más al sur y va al noreste hasta el sur del casco (barrios Santa María y Che La Reina): 4,5 km, 89 % de tierra según el INE. Es una hipótesis; el acceso por la D026 mide casi lo mismo (4,8 km), pero ya está pavimentado.
  - Laurel – Santa Lucía va junto al límite con Alto Paraná (río Itambey) y queda en el borde de los mapas MOPC de Canindeyú y de Alto Paraná: ninguno permite verificarlo.
  - El Cuadro 2 suma 315 m de puentes, que no se dibujan: Caaguazú (Ruta PY02 – Guavirá – Calle 16 – R13 Corrales, 20 m; Empalme R13 Corrales – Calle 16-A Tobatiry, 2 × 30 m; Ruta PY13 – Vaquería – Bella Vista – Virgen del Rosario – Ruta PY03, 25 m), San Pedro (Cururu'o – Ara Pyahu, 15 m), Concepción (Horqueta – Egua – Belén Cue – Cuartelero – Ruta PY05 y ramales, 15 + 15 + 10 m), Canindeyú (Colonia Bella Vista – Empalme Araujo Cue, 25 m), Itapúa (Calle B Sur – Capitán Miranda – Arroyo Porá, 30 m) y Alto Paraná (Ruta PY02 Minga Guazú – Colonia Pengo San Miguel, 100 m).
- **Gral. Morínigo – Caazapá:** se redibujó como en el mapa MOPC de obras 2026: desde la PY18, unos 7 km al sureste del casco de Morínigo, hasta Caazapá (38,9 km frente a 37,93 km).
- **Cruce Alpa – Lima:** según el mismo mapa, la obra sigue la D046 por Col. Lima hasta el límite con Itapúa; se dibuja hasta completar los 15,93 km oficiales. (Corregido en dic-2026: Cruce Alpa es Cruce Tatú Kua, cerca de 3 de Mayo, y ese tramo es solo la mitad este del corredor; ver Caazapá más abajo.)
- **Abaí – Gral. Morínigo:** obra en ejecución que figura en el mapa MOPC (14,9 km, Edivi). Se agregó al mapa con la ruta más corta del INE (16,5 km).
- **Caaguazú:** PY13 – Tarumai – San Joaquín y Santa Rosa del Mbutuy – San Joaquín siguen caminos pavimentados del Inventario MOPC 2025; el primero se extendió hasta el empalme con la ruta nacional (17,0 km frente a 19,04 km). Se agregaron dos obras en ejecución del mapa MOPC 2026: Santo Domingo – Escuela Agrícola – Sidepar – PY13 (26,2 km frente a 27,13 km) y la Ruta de la Banana por la D043 hasta Tembiaporã (30,3 km, sin km oficial).
- **Itapúa:** según el mapa MOPC de obras 2026, Cruce Kimex – Carlos Antonio López es la pavimentación de la PY18 desde el empalme con la PY06, en el Cruce Kimex de San Rafael del Paraná; antes se dibujaba desde otra localidad del INE con el mismo nombre, 6 km al noreste (56,2 km frente a 57,22 km). Se agregó la obra en ejecución Naranjito – Nueva Aurora – Col. Santa Inés (27,5 km); Col. Santa Inés no figura en el INE y se dibuja hasta Nueva Aurora (19,9 km).
- **Cruce PY13 – 3 de Febrero – Colonias Unidas:** Colonias Unidas es la localidad Colonia Unida del INE, en Raúl A. Oviedo (Caaguazú). Sigue el ripio del Inventario MOPC 2025 desde la PY13 y luego la ruta más corta del INE (41,9 km frente a 42,9 km).
- **San Carlos del Apa – Retiro Alegre:** Retiro Alegre se ubicó con Google Maps, en el cruce con la PY22. Va por la D001 del Mapa Vial MOPC 2026 (47,1 km frente a 46 km). Es un proyecto aprobado, sin obra.
- **CAF fase 3 (Ley 7586/2025, USD 74,2 millones, promulgada en nov-2025):** el Anexo Técnico de la ley lista 8 caminos que suman 157,47 km; en el mapa suman 163,9 km. Todos van como aprobados.
  - Coinciden: Fondo San Blas – Potrero Naranjo – San Pedro Poty (41,7 km frente a 39,06), Naranjaty – Colonia Barbero – Colonia Moreira (15,0 frente a 16,79; Moreira no figura en el INE), General Artigas – Fram (30,7 frente a 28,33) y Santa María de Fe – Cruce 4 Bocas – PY01 (19,6 frente a 18,28).
  - Santa María de Fe va por la D059 hasta la PY01 en San Juan Bautista. En los mapas MOPC de Misiones es la única salida de Santa María sin pavimentar: los caminos a San Ignacio y a Santa Rosa ya están asfaltados. Cruce 4 Bocas se ubicó con Google Maps junto a la Granja (Quinta) 4 Bocas, 0,8 km antes de la PY01: el trazado pasa por ahí en el km 18,8, casi los 18,28 km oficiales.
  - San Dionisio – San Estanislao (14,3 frente a 16,51) arranca en General Delgado, sobre la PY01, porque entre las dos localidades hay solo 9,3 km.
  - Natalicio Talavera – Botrell – M. J. Troche sigue la ruta de Google Maps (17,7 km): cruza el Tebicuary hasta Dr. Bottrell y va por el norte, por Ñumi y Costa Caballero, hasta la D015. Da 18,1 km frente a 14,54 y queda como aproximado. En la red del INE falta un tramo de 640 m de ese camino, que se empalmó.
  - Se dibujaron hasta completar los km oficiales: Koe Porã – Itanará (20,46) y 6 de Enero – Manduará (3,5).
  - Koe Porã – Itanará puede superponerse con el lote BID Villa Ygatimí – Koe Porã – Arroyo Itanará (20,84 km, Wheelco), en ejecución según el mapa MOPC de obras 2026.
- **Plan Central 2 (llamado MOPC N° 51/2024, DNCP 449370):** 122 tramos y 134,1 km en Areguá, Capiatá, Guarambaré, Itá, Ñemby y San Lorenzo, en cinco lotes adjudicados en dic-2024 por unos G. 297.000 millones: lote 1 Itá (Consorcio Central de Pavimentación, Covipa y Chaves), lote 2 Areguá (Construpar), lote 3 Capiatá (MM S.A.), lote 4 Ñemby y Guarambaré (Ing. Carlos V. Gueyraud) y lote 5 San Lorenzo (Consorcio Yberá, Sotec y Feldmann). En nov-2026 superaba el 55 % de avance (Hoy, 08-nov-2026). El pliego incluye un archivo de georreferenciamiento con el trazado y el largo oficial de cada tramo (`fuentes/plan_central2.kml`). La mayoría son calles urbanas ya pavimentadas o de barrio; `scripts/central2.py` mide cada tramo sobre la red vial del INE 2022 y deja en el mapa solo los mayormente rurales o mayormente de tierra: 21 tramos, 35,9 km, como «en ejecución». El INE cuenta como área urbana casi todo Areguá, Capiatá, Ñemby, San Lorenzo y Guarambaré, por eso el criterio incluye los caminos de tierra aunque estén en área urbana (Yukyty – Caacupemí, Cocue Guazú, Guarambaré – Tape Tuya, entre otros). En el archivo, Guarambaré figura como «Lote 3»; según la adjudicación va con Ñemby en el lote 4.
- Ya no quedan tramos sin ubicar.
- **Choré – Kokuere – San Pablo:** 37,7 km según el MOPC; el trazado da 37,2 km y coincide.
- **Caazapá – Tajy – Colonia Cosme – Vizcaíno Kue:** se trazó con los puntos de Google Maps (25,1 km; el trazado da 26,5 km). En el Mapa Vial MOPC 2026 de Caazapá figura como camino vecinal. La ley 7527/2025 lo extiende hasta Fulgencio Yegros, pero ese tramo no se dibuja porque la red del INE no tiene un camino directo.
- **Paraguarí y Ñeembucú (nov-2026):** hasta entonces el mapa no tenía tramos en estos dos departamentos. Las fuentes son la Ley 7527/2025 de expropiaciones del MOPC, la Cartera de Proyectos del MOPC y notas del MOPC, ABC Color y Agencia IP. Ni la Ley 7704/2026 (BID) ni la 7586/2025 (CAF) tienen caminos en Paraguarí o Ñeembucú. En los mapas MOPC de obras en ejecución (mar-2026), el único camino vecinal en obra de Paraguarí es Quyquyhó – María Antonia; el de Ñeembucú solo muestra la PY19, la franja costera y el alcantarillado de Pilar y el dragado de los ríos. Esos mapas por departamento (corte de inventario, obras en ejecución y mapa vial) están en carpetas públicas de Google Drive enlazadas desde [mopc.gov.py/red-vial](https://mopc.gov.py/red-vial/). Se agregaron 15 tramos:
  - **En ejecución:** Quyquyhó – María Antonia (LPN 123/2024 lote 3, Consorcio Santa Lucía, G. 88.160 millones, 31,5 km; 29,0 km en el mapa).
  - **Aprobados por la Ley 7527/2025:** María Antonia – Ñandu Rugua – Mbuyapey; Acahay – Isla Báez – Ybyraity – Islería (11,52 km; 12,0 km en el mapa, pasa por Yvyraity); Ybytymí – La Colmena; Isla Umbú – Desmochados.
  - **Mantenimiento del MOPC:** Cerro Guy – Cerro Frente, Chircal – Guasu Kua y Potrero Jara – Paso Pe (Distrito N° 9, nov-2025); Mayor Martínez – Isla Umbú e Isla Sola – Cruce Cerrito – Laureles (Distrito N° 12, sep-2026). Son perfilado, limpieza de cunetas y ripio en puntos críticos, no pavimentación. Van como «intervenidos» con esa aclaración en la nota.
  - **Agregados con la nota de ABC Color del 22-oct-2026:**
    - Quiindy – Ybycuí: Ley 7527/2025 y Cartera MOPC, 20,93 km. Tiene estudio de factibilidad pero espera recursos. Trazado dudoso: la red del INE no tiene un camino directo y el más corto mide 30,4 km.
    - Mbuyapey – Borja: tramo sin pavimentar de la D017, 29,10 km según el MOPC. Tiene código de obra pero no presupuesto, y la intervención está prevista para 2027. Va como «aprobado» aunque no figura en ninguna ley ni en la Cartera: es el estado más cercano del mapa. Se dibuja con los puntos de la D017 de OpenStreetMap y da 29,1 km. El tramo asfaltado que sigue hacia Iturbe ya cruza el Tebicuary por un puente.
  - **Caapucú – Quyquyhó** (intervenido): asfaltado por el MOPC y habilitado hacia 2019, según La Nación (nov-2020). Es el acceso pavimentado a Quyquyhó desde la PY01. La red del INE 2022 todavía lo marca de tierra (81 %), un dato desactualizado. Mide 27,2 km.
  - **Quyquyhó – Empalme Ramal Col. Goiburú** (aprobado, Cartera MOPC y Ley 7527/2025, 14,79 km): se dibuja desde Quyquyhó hasta el empalme con el camino ya asfaltado Ybycuí – Mbuyapey, en la compañía Agustín Goiburú. Da 16,1 km y sigue el mismo recorrido que Google Maps.
  - **Mbuyapey – Río Tebicuary – Maciel** (Ley 7527/2025, aprobado, 36 km): hoy no hay puente en ese eje. No lo muestran ni la red del INE, ni OpenStreetMap, ni la imagen satelital; los cruces más cercanos están en la D017, cerca de Iturbe, y en la PY08. Se dibuja con un cruce proyectado de 0,9 km donde las dos orillas de la red del INE quedan más cerca. Da 35,3 km.
  - Isla Umbú – Desmochados, Isla Sola – Laureles y Cerro Guy – Cerro Frente quedan como trazado dudoso: los km de las notas del MOPC (18, 21 y 12 km) no coinciden con lo que mide el camino entre las localidades en la red del INE (28,7, 34,9 y 4,7 km).
  - Los caminos que ABC reportó intransitables en Ybycuí y Mbuyapey (oct-2026) no tienen proyecto publicado.

- **Cordillera (nov-2026):** fuentes: el mapa MOPC de obras en ejecución de Cordillera (mar-2026), la Ley 7527/2025, la Cartera de Proyectos del MOPC, Agencia IP, ABC Color, Última Hora y La Nación. Se agregaron 6 tramos:
  - **En ejecución:**
    - Caacupé – Piribebuy: 16 km, Iniciativas Constructivas, G. 19.692 millones; adjudicado en nov-2025, con trabajos preliminares desde jul-2026.
    - Ruta D009 Arroyos y Esteros – Tobatí: 29 km, Proel Ingeniería, G. 63.937 millones, Llamado 45/2025. Es una rehabilitación de un camino que ya es casi todo asfalto.
    - Ruta D018 Mbocayaty del Yhaguy – San José de los Arroyos: 20,30 km, Ecomipa, LPN 93/2022 lote 4, G. 40.757 millones. Figura en el mapa MOPC de obras.
  - **Intervenido:** Arroyos y Esteros – 1° de Marzo (23,6 km, contrato de 2020 con Tecnología del Sur). No se encontró la nota de habilitación y el INE 2022 lo marca asfaltado solo a medias.
  - **Aprobados:** Atyrá – Tobatí (Ley 7527/2025, sobre empedrado) y Arroyos y Esteros – Pirapomí (Cartera MOPC, 15,79 km).
  - **Sin ubicar:** Ruta PY02 (km 96) – Colonia Yhaca (Ley 7527/2025), porque no se encontró la colonia.
  - Los trabajos de mantenimiento del MOPC en Cordillera de 2026 (24,6 km en seis distritos, entre otros) no se dibujan: las notas no dicen dónde empieza ni termina cada camino.

- **Amambay (nov-2026):** fuentes: el mapa MOPC de obras en ejecución de Amambay (mar-2026), la Ley 7527/2025 y la Cartera de Proyectos del MOPC. Las grandes obras del departamento son de rutas nacionales y no se dibujan como tramos: la PY17 Ruta de la Soberanía en tres lotes y la PY05, con BID. Se agregaron 3 tramos:
  - **En ejecución:** Karapa'i – Cruce Panaderos, construcción de puentes de hormigón armado (PR-L1092, BID, Sotec). En la red del INE el camino está cortado unos 4,8 km donde van los puentes; ese pedazo se dibuja recto.
  - **Aprobados (Ley 7527/2025 y Cartera MOPC):** Ruta PY05 – 1° de Mayo – Vista Alegre (12,34 km; da 11,6 km) y Ruta PY05 – Fortuna Guazú (17,13 km; da 21,3 km).
  - **Sin ubicar:**
    - Pedro Juan Caballero – Bella Vista Norte (100 km): en la red del INE los caminos D082 y D084 están cortados.
    - Bella Vista Norte – Puentesiño (58 km): se resolvió después, al investigar Concepción (Puentesiño es Sargento José Félix López); ver abajo.
  - Las notas de mantenimiento del MOPC en Amambay (2025-2026, 40 km y otras) no dicen dónde empieza ni termina cada camino.

- **Alto Paraná (nov-2026):** fuentes: el mapa MOPC de obras en ejecución de Alto Paraná (abr-2026), la Ley 7527/2025, la Cartera de Proyectos del MOPC y notas de prensa sobre la D065. Antes solo había un tramo (Ruta PY07 – San Alberto Sur, por confirmar). Las grandes obras del departamento son de rutas nacionales o urbanas y no se dibujan como tramos: la PY21 Puerto Indio – Supercarretera (CAF), la PY21 Cruce Margarita – Itakyry, el Corredor Metropolitano del Este y el puente sobre el río Monday, las travesías y circunvalaciones (Santa Rita, Hernandarias) y el asfaltado de calles urbanas del Plan 1000 de Itaipú, que no tiene tramos con inicio y fin. Se agregaron 7 tramos:
  - **En ejecución:** Juan E. O'Leary – San Cristóbal (ruta D065), 62,29 km en tres lotes de la LPN MOPC 87/2024 con fondos locales; cerca de 30 % de avance en julio de 2026. En el mapa da 68,3 km porque arranca en el centro de O'Leary.
  - **Aprobados (Ley 7527/2025 y Cartera MOPC):**
    - San Alfredo – Colonia Mbareté (D064): 27,65 km; da 30,0 km.
    - Colonia Mbareté – Río Ñacunday – Línea Progreso: 30,35 km en dos tramos de la Cartera; da 34,7 km. Línea Progreso se toma como la compañía Curupayty Línea El Progreso (Santa Rosa del Monday).
    - Santa Rosa del Monday – Tavapy II: 28,45 km; da 23,5 km.
    - Juan León Mallorquín – Ka'arendy Guasu – Puente Río Monday: sin longitud oficial. El puente de 120 m (CAF – FONPLATA) está en ejecución; el asfaltado del camino, solo en la ley.
    - Ruta PY07 – Paranambu – Itaipyte – Parque Ñacunday: sin longitud oficial. La ley dice «Itaí», que no figura en el INE; se toma como Itaipyte.
    - Tembiaporá – Nueva Toledo (Casilla 2): ramal de la PY21 en la Cartera, sin longitud propia. La ley lo pone en Alto Paraná, pero queda en Caaguazú, junto al lago Yguazú.
  - **Sin ubicar:** Mariscal López – Santa Ana – Cruce Margarita (D007, Ley 7527/2025): hay varias localidades con esos nombres en Alto Paraná y Caaguazú y no se pudo saber cuáles une.

- **Concepción (nov-2026):** fuentes: el mapa MOPC de obras en ejecución de Concepción (mar-2026), la Ley 7527/2025, la Cartera de Proyectos del MOPC y notas de prensa. Antes había un solo tramo (San Carlos del Apa – Retiro Alegre). Todas las obras en ejecución del mapa MOPC son de rutas nacionales (PY05, PY03, PY22 con FOCEM y CAF, y el dragado del río Paraguay), y no se dibujan. Se agregaron 4 tramos:
  - **Intervenidos:**
    - Horqueta – Belén – Concepción: lote 3 del proyecto de conectividad física financiado por el FOCEM, inaugurado el 28 de noviembre de 2025 con ese nombre, el mismo que le da la Ley 7527/2025 (n.° 1). Se dibuja de Horqueta a Belén y de Belén a Concepción: da 45,6 km, frente a 43,92 km oficiales. Antes se dibujaba solo Horqueta – Belén, que da 25,9 km.
    - Bella Vista Norte – Pastoril – Curusu Eva – Sgto. José Félix López (ex Puentesiño): 67,8 km en dos lotes, con CAF y FONPLATA. Estaba en obra en 2021 y el mapa MOPC de 2026 ya lo muestra pavimentado; da 72,8 km. Antes figuraba como sin ubicar porque «Puentesiño» no está en el INE: es el antiguo nombre del distrito Sargento José Félix López.
  - **Aprobados:**
    - Concepción – Col. Cnel. Mongelós – Cruce Primavera: licitación MOPC 07/2026 (CAF, contrato CREMA), con ofertas hasta el 6 de agosto de 2026. Se dibujan los dos troncales, de 27,66 km (Concepción – San Ramón y San Ramón – Cruce Primavera); da 37,5 km porque arranca en el centro de Concepción. El acceso a la planta de Paracel (3,99 km) y la variante de Concepción no se dibujan.
    - Loreto – Paso Barreto – Sgto. José Félix López (D028): está en la Ley 7527/2025, sin licitación. En julio de 2026 Paso Barreto declaró emergencia vial por este camino. Da 144 km.
  - **Sin ubicar:** Ruta PY05 (Calle 15) – J. S. Miranda – J. F. López – San Carlos del Apa (113 km, Cartera MOPC): «Calle 15» y «J. S. Miranda» no figuran en el INE.
- **Misiones (nov-2026):** fuentes: el mapa MOPC de obras en ejecución de Misiones (mar-2026), el listado MOPC de obras adjudicadas entre agosto de 2018 y junio de 2020 (informacionpublica.paraguay.gov.py), la Cartera de Proyectos del MOPC, la Ley 7527/2025, Agencia IP, La Nación y ABC Color. Antes había un solo tramo (Santa María de Fe – Cruce 4 Bocas). Las obras de rutas nacionales (rehabilitación de la Malla Sur con el Banco Mundial, travesías y variantes urbanas de San Ignacio y San Juan Bautista) no se dibujan. Se agregaron 10 tramos:
  - **En ejecución:**
    - Ruta del Progreso, Ybyraty – San Juan Bautista (D056): pavimentación con fondos locales, lote 1 Construpar (0 a 18,62 km) y lote 2 Tecnología del Sur (18,62 a 38,69 km), 75 % en oct-2025. Da 45,4 km porque llega al centro de San Juan Bautista, lo mismo que los 45,59 km de la Cartera. Ybyraty, en el empalme con la PY04, no figura en el INE; en la red del INE la D056 está cortada a 190 m de la PY04 y se empalmó a mano.
    - Lote 6 de caminos vecinales CAF / FONPLATA (licitación ID 364.659, la misma de Bella Vista Norte – Pastoril): 26,0 km en cuatro tramos, Consorcio CAS, orden de inicio dic-2019 y todavía en el mapa MOPC de 2026. Ruta PY01 – Potrero San Antonio, San Patricio – Santiago, Paso Naranja – Estancia Pombero Cuá y Empalme V080331 – San Ignacio. No hay km por tramo: se dibujaron los trechos que el mapa MOPC marca en obra (26,6 km en total), con trazado aproximado. San Patricio – Santiago no llega a Santiago.
  - **Intervenidos (asfaltados entre 2019 y 2021):** San Ignacio – Santa Rita y Yabebyry – Santa Rita (los dos de la D057; da 29,5 y 38,4 km frente a 24,60 y 36,49 km), San Miguel – Arazapé – Puerto Garata (17,68 km; da 18,9 km; Puerto Garata se ubicó con el mapa MOPC) y Santa María – Santa Rosa (19,09 km; da 19,5 km).
  - **Aprobado:** Santa Rosa – San Solano – San Pedro del Paraná (Ley 7527/2025 y Cartera MOPC, 59,47 km). Da 104,3 km: la red del INE no tiene un camino directo entre San Solano y San Pedro del Paraná y rodea los esteros por el norte y por General Artigas.

- **Itapúa (nov-2026):** fuentes: el mapa MOPC de obras en ejecución de Itapúa (abr-2026), el listado MOPC de obras adjudicadas entre agosto de 2018 y junio de 2020, la Cartera de Proyectos del MOPC, la Ley 7527/2025, Agencia IP, La Nación y Última Hora. Antes había cuatro tramos propios (Naranjito – Santa Inés, Cruce Kimex – Carlos Antonio López, General Artigas – Fram y San Dionisio – San Estanislao). No se dibujan la rehabilitación de rutas ya asfaltadas (Graneros del Sur, D047 Carmen del Paraná – La Paz y D054 Cruce UPISA – Capitán Miranda, Banco Mundial; Malla Sur), las obras de franja de dominio, las circunvalaciones ni la PY07. Se agregaron 12 tramos:
  - **En ejecución:** Ruta PY06 – Puerto Paredón (Hohenau), acceso al puerto por la Ruta de los Inmigrantes: 11,7 km, Benito Roggio, 68 % en sep-2026. Da 10,0 km por el camino empedrado hacia el río; el puerto no figura en el INE.
  - **Intervenidos (asfaltados sobre empedrado, licitaciones de 2018 y 2019, fondos locales):**
    - San Pedro del Paraná – San Solano – Fleitas Cué (33,50 km; da 37,8 km) y San Solano – Pindoyú (32,32 km; da 32,8 km), finalizados según el listado MOPC.
    - María Auxiliadora – Natalio (26,78 km; da 33,5 km entre los centros de los dos distritos), en su recta final en mar-2021.
    - Tavaí – María Auxiliadora (57,12 km; da 59,1 km), Cruce Barana – Itapúa Poty – Edelira km 24 (28,20 km; da 33,0 km), Edelira km 28 – Edelira km 65 (37,20 km; da 28,8 km) y Natalio – Puerto La Paloma (12,21 km; da 13,1 km). En jun-2020 iban entre 27 % y 51 %; no se encontró nota de habilitación, pero el mapa MOPC 2026 los muestra asfaltados.
  - **Aprobados (Ley 7527/2025 o Cartera MOPC, sin licitación encontrada):** Fleitas Cué – Río Tebicuary (31,90 km; da 37,5 km hasta cerca del puente en obra sobre el Tebicuary), Alto Verá (Caronay) – Potrero Benítez (23,00 km; da 25,1 km) y Cruce Ynambú – Cruce Barana, de la D050 (sin longitud oficial; da 25,6 km) y Ruta PY07 – Puerto Ka'arendy (13,00 km, Cartera MOPC). El puerto no figura en el INE y se ubicó con Google Maps (Puerto viejo Ka'arendy, sobre el Paraná al sur de Ka'arendy, Pirapó); el arranque en la PY07, cerca del puente sobre el Manduvijú, es una suposición. Da 18,4 km porque el INE no tiene un camino directo a Ka'arendy.

- **Presidente Hayes (nov-2026):** hasta entonces el mapa no tenía tramos en este departamento. Fuentes: el mapa MOPC de obras en ejecución de Presidente Hayes (abr-2026), la Cartera de Proyectos del MOPC y La Nación. Casi todas las obras del departamento son de rutas nacionales y no se dibujan: PY09 (habilitación y mantenimiento, Remanso – Falcón), PY12 (Chaco'i – Gral. Bruguez, drenajes), PY05 (Pozo Colorado – Concepción), además de dragados del río Paraguay y del Pilcomayo, puentes y circunvalaciones. Se agregó la **Ruta de la Leche** (Corredores Agroindustriales de la Región Occidental, BID), en cuatro tramos sin longitud oficial por tramo:
  - **Intervenidos:** Cruce Pioneros – Paratodo y los accesos a Santa Cecilia y Lolita (lote 1: 64,76 km en total, Consorcio Vías de Occidente). El Gobierno la inauguró oficialmente en oct-2024 (188 km de caminos mejorados), aunque el mapa MOPC de 2026 todavía la lista en ejecución. El troncal da 73,5 km y los accesos 13,8 km: el mapa MOPC lo muestra por Reinhof y Campo Aceval, pero la red del INE 2022 no tiene ese camino continuo y se dibuja por los caminos que pasan por Lolita, unos 10 km al este.
  - **En ejecución (lote 3, Consorcio Rutas del Paraguay y Tecsul):** Paratodo – Cruce Douglas, desde la progresiva 5+100 (da 32,5 km; el último trecho hasta la PY05 falta en el INE y se empalmó a mano), y Campo Aceval – Cruce Infante Ávalos Sánchez, desde la progresiva 29+500 (da 61,4 km hasta la localidad Zona Ávalos Sánchez).
  - Para los empalmes a mano, `rutear.py` ahora acepta puntas aproximadas: las pega al vértice más cercano de la red.

- **Guairá (dic-2026):** antes había dos tramos aprobados (Natalicio Talavera – Botrell – M. J. Troche y Mbuyapey – Borja). Fuentes: el mapa MOPC de obras en ejecución de Guairá (mar-2026), el listado MOPC de obras adjudicadas ago-2018 a jun-2020, la Cartera MOPC, La Nación, Agencia IP y ABC Color. Se agregaron ocho tramos intervenidos:
  - **Ruta D013 (CAF / FONPLATA, LPI 44/2021):** Colonia Independencia – Santa Cecilia – Yroysa – Pireka – Desvío Kaguare'í (lotes 1 y 2, 30,68 km; da 36,4 km) y Desvío Kaguare'í – José A. Fassardi (lote 6, 10,97 km; da 14,0 km). El mapa MOPC de mar-2026 los muestra en ejecución, pero La Nación informó su inauguración en oct-2026 (42,6 km). Almacén 50 y el desvío Kaguare'í no figuran en el INE: los extremos se ubicaron con el mapa MOPC.
  - **Ruta de la Caña: Itacurubí – Cerro Punta** (19,42 km, terminada en 2021; da 15,9 km desde el centro de Troche) y **Walter Insfrán – Cora Guazú – Caaguazú** (31,30 km con la calle Paraguarí, inaugurado en ago-2022; da 30,6 km).
  - **Villarrica – Itapé:** la Ruta de la Fe (17,53 km; da 19,6 km) y la Ruta del Progreso (20,04 km; da 22,6 km). Los contratos de 2019 iban en 19 % y 7 % en jun-2020 y no se encontró nota de su habilitación; se marcan intervenidos porque el mapa MOPC de 2026 muestra asfaltados los dos caminos.
  - **Iturbe – Maciel** (18,51 km, finalizado en 2020) e **Iturbe – Valle Pe – Tebicuarymi** (19,97 km, contrato de ene-2020; asfaltado en el mapa MOPC 2026).
  - No se dibujan: las obras del mapa MOPC sobre rutas nacionales (PY08, PY10 Naville – Paso Yobái, PY18 Ñumí – San Juan Nepomuceno, franja de dominio de la D016), el empedrado Cerro Punta – Primavera, el lote 5 CAF / FONPLATA (Colonia Independencia – Río Tebicuarymi, Félix Pérez Cardozo – Potrero Benítez, Tebicuary Costa – Arroyo Mitay), sin noticias de su estado (el mapa MOPC muestra ripio o empedrado en Félix Pérez Cardozo), y Boquerón – Itapé – Coronel Martínez, que en el mapa MOPC solo aparece con trabajos de franja de dominio.

- **Caazapá (dic-2026):** las obras en ejecución del mapa MOPC de Caazapá (mar-2026) ya estaban en el mapa (Gral. Morínigo – Caazapá, Abaí – Gral. Morínigo, Cruce Alpa – Lima); las demás son la PY18 (circunvalación de San Juan Nepomuceno) y puentes, que no se dibujan. Fuentes nuevas: listado MOPC de obras adjudicadas ago-2018 a jun-2020, Cartera MOPC, Ley 7527/2025, ABC Color y La Nación.
  - **Cruce Alpa – Lima, corregido:** el corredor mide unos 33 km y tiene dos partes (ABC Color, jun-2022 y jun-2023). Cruce Alpa es Cruce Tatú Kua, junto a 3 de Mayo, no el límite con Itapúa. El tramo que ya estaba es la mitad este, **Dolores – Lima – río Tebicuary** (15,93 km; empezó con Caldetec en 2022, se readjudicó a SACEEM en ago-2025 e iba en 80 % en oct-2026). Se agregó la mitad oeste, **Cruce Alpa (Tatú Kua) – Dolores** (17 km, Tecnología del Sur, desde feb-2022; da 17,1 km), en ejecución según el mapa MOPC de 2026.
  - **Aprobado:** Boquerón – Colonia Ñanducuá (Cartera MOPC, 6,17 km; da 5,2 km hasta la compañía Mandukua del INE).
  - **Sin ubicar:** Arazapé – Yegros (Cartera MOPC, 67,40 km, y Ley 7527/2025): la red del INE no tiene un camino que cruce el río Tebicuary entre Arazapé y Yegros, y el más corto da 136 km.
  - **No se agregaron, por falta de datos sobre su estado:** 3 de Mayo – San Francisco (lote 4 de la Ruta de la Producción, CAF / FONPLATA, 24,97 km, Consorcio San Jorge, adjudicado en 2019) y Caazapá – Boquerón (LPN 188/2019 lote 4, 14,30 km, Consorcio 14 de Julio – TECO, contrato de abr-2020). No se encontraron notas de su avance ni de su habilitación, y el mapa MOPC 2026 los muestra solo como rutas departamentales (D044 y D045), sin la capa de superficie. Tampoco Tuna – Abaí – San Juan Nepomuceno (Cartera MOPC, 37,50 km), que se superpone casi entero con Abaí – Tarumá – Tuna (BID, ya en el mapa).

## Regenerar

```
py -I scripts/rutear.py
py -I scripts/central2.py
py -I scripts/simplificar_dptos.py
py -P -E scripts/rutas_mopc.py      # necesita numpy, scipy, pyproj y pypdfium2 (pip install --user)
py -I scripts/simplificar_rutas.py
py -P -E scripts/inundables.py      # necesita numpy, pillow y tifffile
py -I scripts/generar_mapa.py
```

Los archivos de `data/` son GeoJSON estándar (EPSG:4326). Sirven igual en Leaflet, MapLibre GL JS, QGIS o kepler.gl.
