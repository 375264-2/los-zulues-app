# LOS ZULUES TRIBU FITNESS — Notas del proyecto

Última actualización: 4/12/2026 (noche)
Dueño: Mario (entrenador personal, San Juan, Argentina). Responder siempre en español, simple y sin jerga.

## Qué es
App de gestión fitness: el coach arma rutinas y los alumnos las ven en el celular por un link personal (sin login).

## Dónde vive cada cosa
- **Código**: repositorio GitHub `375264-2/los-zulues-app`, 3 archivos en la raíz.
- **Publicación**: GitHub Pages → https://375264-2.github.io/los-zulues-app/
- **Base de datos**: Supabase, proyecto `yrwbhzfbcomwojplrfrb`.
- **IA de comidas**: Edge Function `analizar-comida` en Supabase, que usa Google Gemini (gratis).

## Páginas
| Archivo | Quién la usa | Qué hace |
|---|---|---|
| `alumno.html` | Alumno | Ve su rutina por día, cronómetro con voz, botón "Terminé mi entrenamiento", evolución (desplegable) |
| `coach.html` | Coach (con contraseña) | Alta/edición/borrado de alumnos, editor de ejercicios, mediciones, datos nutricionales, catálogo |
| `comidas.html` | Alumno | Dicta por voz lo que comió; la IA calcula calorías y macros; resumen semanal de proteína |

## Base de datos (Supabase)
Tablas: `alumnos`, `rutinas`, `rutina_ejercicios`, `catalogo_ejercicios`, `cargas_base`, `mediciones`, `comidas`, `sesiones_completadas`.
Funciones SQL (rpc): `coach_crear_alumno_y_rutina`, `generar_rutina_semanal`, `calcular_metas_nutricionales`, `coach_actualizar_datos_nutricionales`.

## Decisiones ya tomadas (no volver a discutir)
- Alumnos entran por link personal; el coach, con contraseña.
- Rutinas de 3 días (Lun/Mié/Vie) o 5 días (Lun a Vie). No hay opción de 4.
- Perfiles: A (ciclo activo), B (perimenopausia/menopausia), Lineal (varón).
- RIR por semana del mesociclo; la semana 4 es descarga (RIR 4 y menos series).
- Mediciones sin peso corporal, a propósito. Solo las carga el coach.
- Alimentación: Gemini (capa gratuita), modelo `gemini-3.5-flash-lite`.
- Hosting en GitHub Pages porque Netlify se quedó sin créditos.
- Alumnos que entrenan en casa tienen su propio set de ejercicios.
- Estilo visual: tema claro tipo "piso de gimnasio", verde lima y naranja quemado. El panel del cronómetro queda oscuro a propósito.
- Fechas en formato argentino (DD/MM/AAAA) y horario de Argentina.

## Alumnos reales cargados
14: Camilo, Ana Clara, Pauli, Carina, Carina Reta, Gastón, Graciela, Joaquín, Lorena Gilabert, Lucrecia, María del Carmen, Mario, Micaela, Tatiana.

## Último cambio hecho (3/12/2026)
Rediseño del editor de ejercicios del panel del coach (`coach.html`). Antes eran 3 desplegables (día → bloque → ejercicio). Ahora:
- Pestañas por día (Lunes, Martes...).
- Lista plana del día, con títulos de bloque fijos.
- Cada ejercicio es una tarjeta con series, reps mín, reps máx y RIR siempre visibles, y un botón Guardar.
- Botones ▲ ▼ 🗑 (subir, bajar, quitar) visibles en cada tarjeta.
- "Peso, descanso, notas, cambiar ejercicio" queda en un desplegable dentro de la tarjeta.
- Un solo botón grande "＋ Agregar ejercicio" al final del día: elegir bloque → grupo muscular → tocar ejercicios → "Guardar en la rutina".
- Al quitar o mover un ejercicio, la vista se queda en el mismo día.
Estado: probado en pantalla de celular con datos de prueba. Falta que Mario lo pruebe con alumnos reales.

## Cambio del 3/12/2026 (noche): foco muscular por día
Debajo del nombre de cada día se muestra el foco (en `coach.html` y `alumno.html`). Es solo visual: no cambia la base de datos ni los ejercicios. Criterio de Mario: espalda con tríceps y pecho con bíceps (para no cansar el músculo que ayuda en el ejercicio principal). No hay estudios que comparen directamente estos emparejamientos.

| Plan | Lunes | Martes | Miércoles | Jueves | Viernes |
|---|---|---|---|---|---|
| 3 días | Glúteos, hombros, pecho y bíceps | — | Cuádriceps, core y espalda | — | Isquiotibiales, hombros y tríceps |
| 4 días | Cuádriceps y core | — | Pecho, bíceps y hombros | Isquiotibiales y glúteos | Espalda y tríceps |
| 5 días | Glúteos y hombros | Espalda y tríceps | Cuádriceps y core | Pecho y bíceps | Isquiotibiales y hombros |

- Los días de la semana dependen de cuántos días tiene la rutina: 3 = Lun/Mié/Vie; 4 = Lun/Mié/Jue/Vie; 5 = Lun a Vie.
- El único alumno de 4 días hoy es Ana Clara.
- El foco está en la constante `FOCO_POR_PLAN` al comienzo del código de cada archivo (se cambia en los dos).
- Las pestañas del alumno ya no muestran el nombre viejo de la base ("Lunes - Tren Superior A").

## Base de datos: cambios del 3/12/2026 (no están en el código, viven en Supabase)
**Generador de rutinas** (`generar_rutina_semanal`, el mismo que usa "Generar esta rutina" y el alta de alumnos):
- Para planes de 3, 4 y 5 días arma cada día según su foco muscular (tabla de arriba), con funciones auxiliares `foco_grupos_dia`, `foco_etiqueta_dia` y `ejercicio_coincide_grupo`.
- Fuerza: reparte 5 ejercicios entre los grupos del día (1 grupo = 4; 2 grupos = 3+2; 3 = 2+2+1; 4 = 2+2+1+1 con 6).
- Activación neuromuscular: prioriza ejercicios del foco del día. Core: 2 ejercicios todos los días, solo del bloque Core.
- Respeta el lugar de entrenamiento del alumno (Gimnasio o Casa; los marcados "Ambos" sirven para los dos).
- Nombre del día guardado: "Lunes - Glúteos y hombros", etc. El plan de 4 días usa Lun/Mié/Jue/Vie.
- Planes que no son de 3/4/5 días usan el generador anterior (`generar_rutina_semanal_anterior`, también sirve para volver atrás).
- Probado solo con el plan de 5 días en Camilo. Los planes de 3 y 4 días están programados pero sin probar.

**Catálogo de ejercicios**: depurado de 213 a 191 ejercicios (unificados repetidos, nombres corregidos, "(en casa)" unificados con los de gimnasio y marcados "Ambos"). Cambios clave: "Sentadilla Hack invertida (buenos días y gemelos de pie)" va con isquiotibiales/glúteos/gemelos; "Prensa Hack" sigue siendo de cuádriceps; "Aperturas en polea alta hacia abajo" es pectoral inferior.
**Respaldos** (tablas en Supabase, sin acceso desde la app): `respaldo_20261203_*` (antes de la ronda 1) y `respaldo_20261203b_*` (antes de la ronda 2), de catálogo, pesos base y rutina_ejercicios.
**Camilo**: tiene una rutina nueva por foco (activa). Su rutina anterior (id `fbeb7954-d583-4be7-b593-4c20c8ad62eb`) sigue guardada y se puede reactivar. Los demás alumnos no se tocaron.
**Dato a tener en cuenta**: en las rutinas activas de los alumnos hay unos 76 ejercicios con nombres de un catálogo viejo (sin tildes, ej. "Russian twist"). Funcionan, pero no existen en el catálogo actual; regenerar la rutina los reemplaza.

## Cambio del 4/12/2026: nombres en español y ejercicios ocultos
- Se renombran los ejercicios para que los alumnos los entiendan (inglés guardado en `nombre_ingles`). Hecho: Activación Neuromuscular, Bloque HIT, Core (ahora 36 ejercicios, con cronómetro en los isométricos) y Entrada en Calor. Fuerza-Hipertrofia: Piernas hecho (29 ejercicios; los dos hip thrust se unieron en "Puente de glúteos con barra (hip thrust)"). Pecho hecho (16, con básicos agregados), Espalda hecha (27; dominadas unidas; agregados jalones supinos, remos en máquina/polea y peso muerto con barra, este último en Piernas). Hombros hecho (17; unidas las dos máquinas de hombro posterior en "Aperturas invertidas en máquina (Pec Deck o contractor)"; agregados press de hombro de pie con mancuernas, press de hombros en máquina y elevación lateral apoyado de costado). Brazos hecho (31, con las tres barras en press francés, curl 21 y curl en polea baja; tríceps con las 3 cabezas cubiertas). Cuerpo completo hecho (4 nuevos; "Plancha isométrica" oculta). **Revisión de nombres terminada en todos los bloques.** Fuerza-Hipertrofia activos: Piernas 30, Espalda 27, Brazos 31, Hombros 17, Pecho 16, Cuerpo completo 4 (de a un bloque, Mario confirma cada lista).
- Nueva columna `activo` en `catalogo_ejercicios`: un ejercicio oculto queda guardado pero no aparece en el editor ni lo elige el generador. En Catálogo del coach hay botón Ocultar/Mostrar. Ocultos en HIT: cuerdas de batalla, arrastre de trineo, empuje de trineo.
- Orden nuevo de bloques: Entrada en Calor → Activación Neuromuscular → **Core** → Fuerza-Hipertrofia → Bloque HIT (en generador, alumno.html y coach.html). Las rutinas ya armadas se muestran en el orden nuevo; no hace falta regenerarlas.
- Generador: máximo 1 encogimiento de trapecio por día. Core se inserta antes de Fuerza con el orden correcto (probado: sin órdenes repetidos).
- Core: se dejan en el pool los isométricos de piernas/espalda baja (Mario lo decidió). Superman pasó a llamarse "Superman isométrico".
- Respaldos: `respaldo_20261204b_*` y `respaldo_20261204c_*` y `respaldo_20261204d_*` y `respaldo_20261204e_*`, `f` a `k`.

## Cambios del 4/12/2026 (noche, final)
- **Catálogo ordenado por músculo**: nueva columna `orden_musculo` en `catalogo_ejercicios` (solo Fuerza-Hipertrofia). Piernas: cuádriceps, isquiotibiales, glúteos, gemelos, aductores. Espalda: jalones/dominadas, remos, espalda baja, trapecio. Pecho: medio, superior, inferior (press, aperturas, flexiones). Hombros: anterior, lateral, posterior. Brazos: bíceps, tríceps. El panel (`coach.html`) ordena con esa columna. Un ejercicio nuevo queda con 0 (al principio) hasta que se le asigne número.
- **Rutinas de todos los alumnos regeneradas** por foco muscular (20 alumnos; Camilo ya la tenía). Mantienen su semana de mesociclo, perfil y cantidad de días. Las rutinas anteriores quedan guardadas (desactivadas) y se pueden reactivar. Respaldo: `respaldo_20261204k_rutinas` y `respaldo_20261204k_rutina_ejercicios`.
- Ningún ejercicio de las rutinas activas queda fuera del catálogo actual.
- **Bloque HIT**: el generador NO arma HIT (nunca lo hizo; Mario lo agrega a mano al final del día). Al regenerar se perdieron los HIT de 7 alumnos (Gastón, Carina, Lorena, Majo, Marianela, Micaela, Naty); se restauraron (8 ejercicios) en el mismo día de la semana. Pendiente: decidir si el generador debe agregar HIT por defecto.

## Cambio del 5/12/2026: Bloque HIT
- Nueva columna `intensidad` (Suave / Intenso) en `catalogo_ejercicios`, usada solo en Bloque HIT. En el editor del coach, al agregar o cambiar un ejercicio HIT los grupos son "Suave" e "Intenso" (en vez de grupo muscular), y cada ejercicio muestra su etiqueta.
- Se agregaron 14 ejercicios HIT: 9 sin equipo (casa y gimnasio) y 5 de intervalos en máquina. Saltos a la cuerda con doble pasada pasó a casa y gimnasio. Respaldo: `respaldo_20261205a_catalogo_ejercicios`.
- **HIT todos los días (decidido 5/12)**: el generador agrega 1 ejercicio HIT al final de cada día (después de Hipertrofia; 3 rondas de 30 s con 15 s de pausa, cronómetro; respeta el lugar de entrenamiento y no repite en la semana). Las rutinas activas de todos los alumnos recibieron 1 HIT en los días que no tenían (respaldo `respaldo_20261205b_rutina_ejercicios`).
- En el editor del coach, el Bloque HIT aparece siempre en cada día. Si tiene ejercicios hay un botón "Dejar el HIT en blanco"; si está vacío figura como "Bloque HIT (en blanco)" con botón "＋ Agregar ejercicio HIT". En la página del alumno un HIT vacío no se muestra.

## Planes por alumno (confirmados por Mario el 5/12/2026)
- **5 días (12)**: Camilo, Carina, Gastón, Lorena Gilabert, María del Carmen, Mario, Micaela, Naty, Ana Clara, Ailen, Catalina, Graciela.
- **4 días (1)**: Javi Nesman (lunes, miércoles, jueves y viernes; no va los martes).
- **3 días en gimnasio (6)**: Carina Reta, Lucrecia, Marianela, Sofía, Pauli, Majo De la vega (Carina Reta está en receso, en espera: se deja como está, en 3 días, hasta saber si vuelve).
- **3 días en casa (2)**: Yolanda y Joaquín (Joaquín pasó a lugar "Casa").
- Los alumnos no guardan su cantidad de días: sale de la rutina activa. Si cambia, hay que regenerar la rutina con esa cantidad de días. Respaldos: `respaldo_20261205c_*` y `respaldo_20261205d_*`.

## Cambios del generador del 5/12/2026 (cobertura semanal)
- **Complementos semanales**: el día de cuádriceps suma 1 ejercicio de gemelos; el día de isquiotibiales suma 1 de aductores y 1 de espalda baja (hiperextensión lumbar). Van después de los ejercicios principales, con 3 series (2 en la semana de descarga).
- **Plan de 3 días**: 6 ejercicios de fuerza por día (antes 5; primero se probó con 7) cuando se usa el valor por defecto; así pecho, bíceps y tríceps no quedan con 1 solo ejercicio.
- **Máximo 1 peso muerto por día** (además del máximo de 1 encogimiento de trapecio).
- Ejercicios nuevos para casa: aductores acostado de costado, hiperextensión lumbar en el suelo, puente de glúteos en el suelo (2 versiones), patada de glúteo en cuatro apoyos, peso muerto rumano a una pierna, curl de isquiotibiales con toalla.
- Respaldos: `respaldo_20261205e_*` y `respaldo_20261205f_*`. Las rutinas ya armadas NO se regeneraron con estos cambios (decide Mario).

## Criterios de Mario para armar fuerza (5/12/2026, tarde)
- **Multiarticulares primero, monoarticulares al final, dentro de cada músculo** (decidido 5/12 tarde; no mezclado entre músculos). Además, cada músculo con 2 o más ejercicios lleva mezcla de multi y mono (mitad y mitad, mínimo 1 mono; si el músculo no tiene de un tipo, se completa con el otro, por ejemplo bíceps solo tiene monos). Los complementos van pegados a su músculo: sillón y gemelos después de cuádriceps; aductores y espalda baja después de isquiotibiales. Clasificación (columna `articulacion` en `catalogo_ejercicios`, Fuerza-Hipertrofia) (columna `articulacion` = Multi/Mono en `catalogo_ejercicios`; lo que no está marcado cuenta como Multi). Mono: extensión de cuádriceps, curls, aductores/abducción, patadas, hiperextensiones, talones, aperturas/cruces, pullover, elevaciones laterales/frontales, vuelo de pájaro, face pull, encogimientos, press francés y extensiones de tríceps, puentes de glúteos en el suelo/rana. Hip thrust con barra cuenta como Multi.
- **Días de glúteos**: siempre incluyen sentadilla búlgara (con mancuernas en gimnasio, apoyada en silla en casa). La sentadilla búlgara no se elige en días de cuádriceps.
- **Días de cuádriceps**: siempre suman "sillón de cuádriceps" (extensión de cuádriceps en máquina; en casa no hay equivalente).
- **Patada de glúteos en polea baja**: oculta (no le gusta a Mario); se puede volver a mostrar desde Catálogo.
- Respaldo: `respaldo_20261205g_catalogo_ejercicios` y `respaldo_20261205h_catalogo_ejercicios`.

## Regeneración final del 5/12/2026 (tarde)
- Se regeneraron las rutinas de los 21 alumnos con todos los criterios de arriba (foco, Core antes de Fuerza, HIT diario, complementos, búlgara/sillón, multi→mono por músculo). Mantienen su semana, perfil y cantidad de días. Las rutinas anteriores quedan guardadas (desactivadas). Respaldo: `respaldo_20261205i_rutinas` y `respaldo_20261205i_rutina_ejercicios`.
- Verificado: 1 rutina activa por alumno, 1 HIT por día, ningún ejercicio fuera del catálogo, ningún ejercicio de gimnasio en alumnos de casa.
- **Plan de 3 días: base de 6 ejercicios de fuerza por día** (decidido por Mario; con los complementos queda lunes 6, miércoles 8, viernes 8). Se regeneraron los 8 alumnos de 3 días. Respaldo: `respaldo_20261205j_*`.

## Vista previa al compartir el link (5/12/2026)
- `logo-zulues.jpg` (1200x630, en la raíz del repo) es la imagen que muestra WhatsApp al mandar los links de `alumno.html` y `comidas.html`, con etiquetas Open Graph en el `<head>`. Para cambiar la imagen: subir otra con el mismo nombre. WhatsApp guarda la vista previa en memoria; los links ya enviados pueden tardar en actualizarse.

## Ícono de acceso directo (5/12/2026)
- Íconos cuadrados con el logo: `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` (raíz del repo). `coach.html` además tiene `manifest-coach.webmanifest` (nombre "Panel Zulues", abre `coach.html`, pantalla completa). Si ya existía un acceso directo en el teléfono hay que borrarlo y volver a crearlo para que tome el ícono.

## App instalable para alumnos (5/12/2026)
- `alumno.html` arma un manifest dinámico con el id del alumno (nombre "Mi rutina", abre su rutina en pantalla completa) y guarda el id en el teléfono (`localStorage`, clave `zulues_alumno_id`); si la app se abre sin `?id=` usa el guardado. En Android: Chrome → tres puntitos → "Instalar app". En iPhone: Safari → Compartir → "Agregar a pantalla de inicio" (usa `apple-touch-icon.png`).
- Probado el armado del manifest en navegador de prueba; la instalación real en teléfono la prueba Mario.

## Pendiente / a verificar
- Mario está probando el editor nuevo y los carteles de foco durante unos días.
- Generadores de 3, 4 y 5 días probados el 4/12 (20 rutinas de prueba cada uno, revertidas): sin errores. Las rutinas de todos los alumnos ya se regeneraron.
- Mario va a cargar/ajustar ejercicios de cada día desde el editor.
- Idea futura (v2, pausada): IA conversacional para dudas del alumno.

## Cómo trabajar
1. Leer este archivo y revisar el último commit antes de tocar nada.
2. Hacer una sola cosa por vez.
3. Al terminar, actualizar este archivo (qué se hizo, qué queda).
4. Publicar los cambios en GitHub; no pedirle a Mario que suba archivos a mano.

## Envío por WhatsApp (5/12)
- Botón "Enviar por WhatsApp" en cada alumno (coach.html): abre WhatsApp con el mensaje de instalación (Android/iPhone) y el link personal `alumno.html?id=<id>`.
- Si el alumno tiene WhatsApp cargado (Editar → WhatsApp del alumno) abre su chat (+54 automático); si no, WhatsApp pide elegir contacto.
- Texto del mensaje: función `mensajeInstalacion` en coach.html.

## Orden por músculo al editar (6/12)
- Al agregar un ejercicio o cambiarlo por otro (coach.html) se llama `reordenarDiaPorMusculo`: bloques en su orden y, dentro de Fuerza, agrupado por músculo (categoria_simple + orden_musculo/10), multiarticulares antes que monoarticulares. El grupo conserva su lugar; un músculo nuevo va al final de Fuerza.
- Las flechas de mover a mano siguen funcionando, pero se pierden en el siguiente agregar/cambiar del mismo día.

## Aeróbico en plan de 5 días (8/12)
- Nuevo bloque "Aeróbico" (catálogo: 8 ejercicios, Gimnasio) entre Fuerza y HIT. En el plan de 5 días reemplaza al Bloque HIT (los planes de 3 y 4 días siguen con HIT).
- Por día: Lun bici suave 15-20 min; Mar cinta con inclinación o elíptico Zona 2 35-45; Mié opcional 15 min suaves / 8.000-10.000 pasos; Jue elíptico o bici Zona 2 35-45 (HIIT corto disponible en el catálogo para cambiar); Vie bici o elíptico Zona 2 suave 20-25.
- Generador `generar_rutina_semanal` actualizado; las 12 rutinas activas de 5 días se convirtieron (HIT → aeróbico). Respaldo: `respaldo_20261208a_rutina_ejercicios`.
- alumno.html: tarjeta sin series/reps, muestra minutos aprox. y notas; cuenta en la estimación de la sesión.

## Coach virtual con IA (12/12)
- Edge Function `coach-ia` (Supabase, verify_jwt=false): recibe {alumno_id, mensaje}, valida que el alumno exista y tenga `ia_activa`, arma contexto (ficha + rutina activa + últimos 12 mensajes), llama a la API de Anthropic y guarda en `ia_mensajes`. Límite 30 mensajes/24 h por alumno. Modelo por defecto `claude-haiku-5-5` (secret opcional `IA_MODEL`). Secret obligatorio: `ANTHROPIC_API_KEY`.
- Reglas del coach: español rioplatense, breve, sin diagnósticos; ante dolor/lesión responde con [ALERTA] (se guarda `alerta=true` y se marca en rojo en el panel).
- DB: `alumnos.ia_activa` (default false), tabla `ia_mensajes` (RLS: lectura anon para el panel; escritura solo la función).
- alumno.html: botón flotante "Coach virtual" solo si `ia_activa`. coach.html: botón "Coach virtual" en cada alumno con interruptor y conversación.

## Comidas: fecha visible (16/12)
- comidas.html: título "Hoy, miércoles 16/12", resumen semanal y gráfico con nombre del día (Mié 16/12). Motivo: alumnos creían que las comidas se repetían entre los días de la rutina (la pantalla de comidas es por fecha, no por día de entrenamiento). Datos revisados: sin duplicados.

## Videos de ejercicios (23/12)
- Columna `catalogo_ejercicios.video_url` (ruta relativa, ej. `videos/jalon-al-pecho.mp4`). Archivos en la carpeta `videos/` del repo (GitHub Pages).
- alumno.html: botón "▶ Ver cómo se hace" en la tarjeta del ejercicio si tiene video; abre un modal con el video en loop (muted, playsinline). No aparece si no hay video.
- coach.html: en la lista del catálogo, 🎬 junto al nombre si el ejercicio tiene video.
- Videos generados con Python/PIL + ffmpeg (2D, persona sentada, 15 s, 720x1280): prensa de piernas 70°, jalón al pecho agarre ancho, press de pecho en máquina, extensión de cuádriceps en máquina, remo sentado en máquina con apoyo de pecho. Para agregar uno: copiar el mp4 a `videos/` y hacer UPDATE de `video_url` en el catálogo.

### Video Press plano Smith (27/12)
- videos/press-banca-smith.mp4 (3D vista 3/4, aprobado por Mario) asignado a "Press plano en máquina guiada (Smith)".

### Video Remo sentado en polea (27/12)
- videos/remo-sentado-polea.mp4 (3D vista 3/4, aprobado por Mario) asignado al ejercicio de remo sentado en polea.

### Video Curl de isquiotibiales sentado (01/01/2027)
- videos/curl-isquiotibiales-sentado.mp4 (3D, aprobado por Mario) asignado a "Curl de isquiotibiales sentado en máquina".

### Video Pec deck (01/01/2027)
- videos/pec-deck.mp4 (3D, aprobado por Mario) asignado a "Aperturas en máquina (Pec Deck o mariposa)".

### Video Aperturas invertidas (01/01/2027)
- videos/aperturas-invertidas.mp4 (3D vista desde atrás, aprobado por Mario) asignado a "Aperturas invertidas en máquina (Pec Deck o contractor)".

### Video Prensa de piernas 45° (01/01/2027)
- videos/prensa-de-piernas-45.mp4 (3D, persona sentada, plataforma a 45°, aprobado por Mario) asignado a "Prensa de piernas 45°". Pendiente opcional: versión 70°.

### Video Prensa de piernas 70° (01/01/2027)
- videos/prensa-de-piernas-70.mp4 (3D, aprobado por Mario) asignado a "Prensa de piernas 70°".

### Video Press de pecho en máquina (01/01/2027)
- videos/press-de-pecho-maquina.mp4 (3D, rehecho y aprobado por Mario) asignado a "Press de pecho en máquina" (reemplaza el 2D anterior, que se había desactivado).
