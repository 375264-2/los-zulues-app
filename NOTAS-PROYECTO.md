# LOS ZULUES TRIBU FITNESS — Notas del proyecto

Última actualización: 3/12/2026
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

## Pendiente / a verificar
- Que Mario pruebe el editor nuevo y diga qué ajustar.
- Idea futura (v2, pausada): IA conversacional para dudas del alumno.

## Cómo trabajar
1. Leer este archivo y revisar el último commit antes de tocar nada.
2. Hacer una sola cosa por vez.
3. Al terminar, actualizar este archivo (qué se hizo, qué queda).
4. Publicar los cambios en GitHub; no pedirle a Mario que suba archivos a mano.
