# Spec 001 — MVP de habits-cli

## Contexto y objetivo
Quien estudia por su cuenta abandona sus hábitos por falta de seguimiento visible.
Esta funcionalidad ofrece una CLI mínima para crear hábitos de estudio, marcar el
cumplimiento de hoy y ver la racha de días consecutivos, de modo que la constancia
se vuelva visible y fácil de mantener. El objetivo es el ciclo completo
crear → marcar → consultar, sin nada más.

## Usuarios
Estudiantes y personas que aprenden a programar y trabajan en la terminal. Un único
usuario por máquina; sin cuentas, perfiles ni sincronización.

## Historias de usuario
- H1: Como estudiante quiero crear un hábito con un nombre para tener registrado lo
  que quiero practicar cada día.
- H2: Como estudiante quiero marcar un hábito como hecho hoy para dejar constancia
  de mi constancia diaria.
- H3: Como estudiante quiero ver mis hábitos con su racha actual para saber si voy
  manteniendo el ritmo.

## Requisitos funcionales (criterios de aceptación en EARS)
Los nombres de comando (`add`, `done`, `list`) forman parte del contrato visible.
Los detalles de sintaxis, ayuda y textos exactos de los mensajes se concretan en el plan.

### Crear hábito (H1)
- RF-1: CUANDO el usuario cree un hábito con un nombre no vacío, sin límite de
  longitud, que no exista, EL SISTEMA lo registrará y confirmará la creación
  (salida 0).
- RF-2: SI el nombre ya existe, comparando sin distinguir mayúsculas/minúsculas y
  tras recortar espacios al inicio y al final, ENTONCES EL SISTEMA no creará un
  duplicado e informará del conflicto (salida distinta de 0).
- RF-3: SI el nombre está vacío o contiene solo espacios, ENTONCES EL SISTEMA
  rechazará la creación con un mensaje de error (salida distinta de 0).

### Marcar como hecho (H2)
- RF-4: CUANDO el usuario marque un hábito existente como hecho, EL SISTEMA
  registrará la fecha de hoy, entendida como la fecha local del equipo, como
  completada y lo confirmará (salida 0).
- RF-5: SI el hábito ya está marcado como hecho hoy, ENTONCES EL SISTEMA lo
  comunicará sin duplicar el registro (salida 0).
- RF-6: SI el hábito no existe, ENTONCES EL SISTEMA mostrará un error que sugiera
  consultar el listado (salida distinta de 0).

### Listar con rachas (H3)
- RF-7: CUANDO el usuario pida el listado, EL SISTEMA mostrará una línea por hábito
  con su nombre, su racha actual en días y si está hecho hoy, ordenados por racha
  descendente y, a igual racha, por nombre alfabético (salida 0).
- RF-8: MIENTRAS no exista ningún hábito, EL SISTEMA responderá al listado con un
  mensaje que invite a crear el primero (salida 0).

### Reglas transversales
- RF-9: EL SISTEMA calculará la racha como el número de días de calendario
  consecutivos completados, contando hacia atrás desde hoy si hoy está completado o
  desde ayer si hoy no lo está, tomando como referencia la fecha local del equipo;
  si el último día completado es anterior a ayer, la racha será 0.
- RF-10: EL SISTEMA conservará los hábitos y sus días completados entre ejecuciones,
  sin pérdida de datos al cerrar.
- RF-11: SI los datos guardados existen pero no pueden leerse como datos válidos,
  ENTONCES EL SISTEMA abortará con un mensaje claro, no sobrescribirá los datos y
  devolverá salida distinta de 0.
- RF-12: EL SISTEMA devolverá salida 0 cuando la operación tenga éxito y distinta de
  0 cuando falle.

## Requisitos no funcionales
- Interfaz solo de terminal; sin interfaz gráfica.
- Respuesta perceptiblemente inmediata (< 1 s) con datos de uso personal; sin acceso
  a red.
- Multiplataforma: macOS, Linux y Windows.
- Mensajes al usuario en español, claros y accionables: tras un error el usuario debe
  saber qué hacer.
- Un solo usuario por máquina; los datos son privados y locales.

## Casos límite
- Doble marcado el mismo día → idempotente (RF-5).
- Último día completado = ayer y hoy aún no marcado → la racha se conserva (RF-9).
- Último día completado anterior a ayer → racha 0 (RF-9).
- Hueco de uno o más días dentro del historial → la racha se corta en el hueco (RF-9).
- Nombres que solo difieren en mayúsculas o en espacios exteriores → duplicado (RF-2).
- Nombre vacío o solo espacios → error (RF-3).
- Nombres muy largos → permitidos, sin longitud máxima (RF-1).
- Marcar un hábito inexistente → error accionable (RF-6).
- Primer uso, sin datos previos → se comporta como "sin hábitos" (RF-8).
- Datos guardados corruptos → abortar sin sobrescribir (RF-11).
- Nombres con acentos, espacios internos o signos → permitidos (RF-1).

## Fuera de alcance
- Editar, renombrar o borrar hábitos.
- Marcar o desmarcar fechas pasadas o futuras.
- Estadísticas históricas, gráficas o porcentajes de cumplimiento.
- Recordatorios, notificaciones o integración con el calendario.
- Sincronización, cuentas o varios usuarios por máquina.
- TUI o cualquier interfaz que no sea la terminal.
- Metas por hábito (p. ej. "3 veces por semana"); la racha solo mide días
  consecutivos.

## Criterios de finalización
- Cada RF tiene al menos un test automático que lo verifica y la suite completa pasa
  en verde.
- Demo manual del flujo crear → marcar → listar, incluido el caso de racha
  conservada desde ayer.
- Todos los casos límite de esta spec están cubiertos por tests.
- No queda ninguna duda abierta bloqueante.