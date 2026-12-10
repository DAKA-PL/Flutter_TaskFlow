# Presentación escrita de TaskFlow

## 1. Proyecto
- Repositorio: https://github.com/DAKA-PL/Flutter_TaskFlow
- APK: Generado mediante `flutter build apk --release` en `build/app/outputs/flutter-apk/app-release.apk` (51.6 MB, probado en dispositivo físico Infinix Note 30 Pro · Android 14).
- Problema que resuelve: Facilita a los estudiantes la organización de sus actividades académicas semanales desde una interfaz móvil clara y accesible. Permite consultar tareas pendientes, filtrarlas por título o estado, revisar su prioridad y registrar nuevos pendientes sin perder visibilidad de las entregas.
- Usuario objetivo: Estudiantes universitarios que necesitan planificar y dar seguimiento diario a sus tareas académicas desde Android o navegador Web.
- Historial: el repositorio muestra al menos 16 commits del curso.

## 2. Resultado de la aplicación
![Listado remoto de tareas](capturas/lista.png)
*Muestra la pantalla principal con las 20 tareas descargadas desde la API, diferenciando estados completados y pendientes junto con la barra de búsqueda y filtro en tiempo real.*

![Detalle de una tarea](capturas/detalle.png)
*Al seleccionar una tarjeta de la lista, muestra la información completa de la tarea y habilita las acciones para marcarla como completada, editar su título o eliminarla con confirmación.*

![Formulario y validación](capturas/formulario.png)
*Presenta el formulario de creación de tareas con validación de título obligatorio (mínimo 3 caracteres), descripción opcional, selector de prioridad y fecha límite.*

![Error recuperable y Reintentar](capturas/error.png)
*Ante la pérdida de conexión a internet o tiempo de espera agotado, muestra un mensaje claro al usuario y el botón Reintentar para recuperar la lista sin reiniciar la aplicación.*

## 3. Cómo funciona
- Arquitectura: View → ViewModel → Repository → TaskApiService → API.
- API y endpoint utilizado: `https://jsonplaceholder.typicode.com` mediante los endpoints `GET /todos?userId=3` (listar tareas), `POST /todos` (crear), `PATCH /todos/:id` (actualizar título o estado) y `DELETE /todos/:id` (eliminar).
- Flujo comprobado: Carga remota del listado de tareas (`GET`), navegación declarativa con `GoRouter` al detalle de una tarea (`/task/:id`), creación mediante formulario validado (`/new`), filtrado combinado en memoria (`visibleTasks`) y recuperación ante fallos de red con el botón Reintentar.
- Pruebas: `flutter analyze` finaliza sin advertencias ni errores (`No issues found!`) y `flutter test` ejecuta satisfactoriamente las pruebas unitarias del modelo (`Task.fromJson`), lógica del `TasksViewModel` y widgets (`TaskFormScreen` y `TaskListScreen`) (`All tests passed!`).
- Limitación conocida: JSONPlaceholder es una API pública de pruebas que responde con códigos HTTP 200/201, pero simula las operaciones de escritura (`POST`, `PATCH`, `DELETE`) sin persistir los cambios permanentemente en el servidor; al recargar desde la API se restaura el catálogo original.