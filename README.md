# taskflow

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

# TaskFlow

Aplicación móvil multiplataforma desarrollada en **Flutter** para la gestión académica y personal de actividades. Permite consultar, crear, editar, eliminar, buscar y filtrar tareas por título o estado, además de personalizar el nombre del usuario localmente.

* **Problema:** Organizar actividades académicas semanales e identificar rápidamente cuáles faltan por entregar.
* **Usuario objetivo:** Estudiantes universitarios que planifican entregas y tareas desde Android o Web.

---

## Requisitos

* **Flutter SDK** (`>= 3.24.0`) y **Dart SDK** (`>= 3.5.0`)
* **Android SDK** (API 34 recomendado) para compilar e instalar en dispositivos físicos o emuladores
* Un teléfono Android con depuración USB activada (probado en **Infinix Note 30 Pro · Android 14**) o navegador Google Chrome

---

## Instalación y ejecución

1. Clona el repositorio y accede a la carpeta del proyecto:
   ```bash
   git clone [https://github.com/DAKA-PL/Flutter_TaskFlow.git](https://github.com/DAKA-PL/Flutter_TaskFlow.git)
   cd Flutter_TaskFlow/taskflow

## Arquitectura

TaskFlow separa la interfaz, el estado, el dominio y el acceso a datos siguiendo esta cadena:

`View → ViewModel → Repository → TaskApiService → API`

* **`lib/main.dart`**: Punto de entrada que configura `Provider` e inyecta `TasksViewModel`.
* **`lib/app/taskflow_app.dart`**: Define el tema (`AppTheme`) y las rutas declarativas con `GoRouter` (`/` lista, `/new` formulario, `/task/:id` detalle y `/settings` configuración).
* **`lib/core/`**: Contiene `task_failure.dart` (manejo de errores), `user_preferences.dart` y `settings_screen.dart` (preferencias locales con `SharedPreferencesAsync`).
* **`lib/features/tasks/`**: Agrupa `domain/task.dart` (modelo), `data/task_api_service.dart` y `task_repository.dart` (conexión HTTP con `Dio`), y `presentation/` (`tasks_view_model.dart`, `task_list_screen.dart`, `task_search_controls.dart`, `task_detail_screen.dart` y `task_form_screen.dart`).

## API y limitaciones

* **URL base:** `https://jsonplaceholder.typicode.com`
* **Endpoints:** `GET /todos?userId=3` (listar), `POST /todos` (crear), `PATCH /todos/:id` (actualizar) y `DELETE /todos/:id` (eliminar).
* **Campos JSON:** `id` (`int`), `userId` (`int`), `title` (`String`) y `completed` (`bool`, mapeado a `isCompleted`), completando localmente `description` (`'Sin descripción (API)'`) y `priority` (`'Sin prioridad (API)'`).
* **Cambios simulados:** JSONPlaceholder responde con éxito (`200`/`201`), pero **simula las operaciones de escritura (`POST`, `PATCH`, `DELETE`) sin guardar cambios permanentes en el servidor**. Al reiniciar la app o recargar desde la API, los datos vuelven a su estado original.

## Pruebas

Ejecuta desde la raíz del proyecto:

flutter analyze
flutter test

## Capturas

### Lista principal y filtros (`/`)
![Lista principal de tareas](screenshots/lista.png)

### Detalle de tarea (`/task/:id`)
![Detalle de tarea](screenshots/detalle.png)

### Formulario de creación (`/new`)
![Formulario de nueva tarea](screenshots/formulario.png)

### Manejo de errores de red
![Manejo de errores y reintentar](screenshots/error.png)

## Alcance de TaskFlow

Problema: necesito organizar actividades académicas y saber cuáles faltan.
Usuario objetivo: estudiante que planifica entregas semanales.

### Historias de usuario y criterios de aceptación
1. Como estudiante, quiero listar mis tareas para ver qué debo hacer.
   Criterio: la lista muestra título, prioridad y estado de cada tarea.
2. Como estudiante, quiero abrir una tarea para leer su descripción.
   Criterio: al tocar una tarjeta aparece el detalle de la tarea elegida.
3. Como estudiante, quiero crear una tarea para registrar un pendiente.
   Criterio: el formulario guarda una tarea válida y la lista la muestra.
4. Como estudiante, quiero editar una tarea para corregir sus datos.
   Criterio: los cambios guardados aparecen en lista y detalle.
5. Como estudiante, quiero eliminar una tarea terminada para limpiar la lista.
   Criterio: después de confirmar, la tarea desaparece de la lista.

### Modelo de datos
Task: id (entero único), title (texto), description (texto),
priority (Alta, Media o Baja), isCompleted (verdadero/falso),
userId (entero que identifica al usuario de prueba).

### Pantallas previstas
Lista: tarjetas de tareas y acción para crear.
Detalle: información completa y futuras acciones de editar o eliminar.
Formulario: campos de título, descripción y prioridad.

### Requisitos no funcionales
La navegación debe tener textos comprensibles.
Un id inexistente debe mostrar un mensaje en vez de cerrar la app.

### Contrato de API que necesitaremos
GET /tasks        listar tareas
GET /tasks/:id    consultar detalle
POST /tasks       crear tarea
PATCH /tasks/:id  actualizar tarea
DELETE /tasks/:id eliminar tarea

La API concreta se elegirá después. Estas rutas son requisitos, no
direcciones de un servidor ya conectado.

## API de tareas

TaskFlow consume tareas reales desde una API REST de práctica mediante el paquete **Dio**, siguiendo la cadena de arquitectura `TaskApiService` → `RemoteTaskRepository` → `TasksViewModel`.

* **URL exacta del endpoint:** `https://jsonplaceholder.typicode.com/todos`
* **Parámetro de consulta aplicado:** `userId = 3` (`GET /todos?userId=3`), utilizado para filtrar únicamente las tareas pertenecientes al usuario seleccionado.
* **Campos recibidos desde el servidor (JSON):**
  * `id` (`int`): Identificador único de la tarea.
  * `title` (`String`): Título de la tarea.
  * `completed` (`bool`): Estado remoto, mapeado a la propiedad `isCompleted` del modelo `Task`.
  * `userId` (`int`): Identificador del usuario propietario.
* **Valores completados por defecto en TaskFlow (`Task.fromJson`):**
  * `description`: `'Sin descripción (API)'` (la API pública no incluye descripción).
  * `priority`: `'Sin prioridad (API)'` (la API pública no incluye nivel de prioridad).
* **Comportamiento del cambio de estado (Persistencia):**
  * Marcar una tarea como completada o pendiente desde la pantalla de detalle actualiza únicamente la copia en memoria almacenada en `RemoteTaskRepository` y notifica a las vistas mediante `Provider`. Al reiniciar la aplicación, los datos vuelven a descargarse desde el servidor con su estado original.

  ## Estados de interfaz en la consulta remota

TaskFlow distingue cuatro estados explícitos durante la carga de tareas desde la API mediante `TasksViewModel` (`ChangeNotifier`) y los renderiza de forma reactiva en `TaskListScreen` (`context.watch` y `context.read`):

* **Carga (`isLoading == true`):** Se muestra un `CircularProgressIndicator` acompañado del texto *"Cargando tareas desde el servidor..."* y se deshabilita el botón de recarga superior para evitar peticiones simultáneas. Se comprobó limitando la velocidad de red a *Slow 3G* en Chrome DevTools.
* **Éxito (`tasks.isNotEmpty`):** Renderiza las 20 tareas del usuario `3` dentro de un `RefreshIndicator` + `ListView.builder`, permitiendo actualizar deslizando hacia abajo o pulsando el ícono superior.
* **Vacío (`isEmpty == true`):** Se provocó cambiando temporalmente la constante `userId` a `9999` en `TaskApiService`. El servidor responde con HTTP 200 y lista vacía (`[]`), mostrando el ícono de bandeja vacía, el mensaje *"No hay tareas asignadas a este usuario."* y el botón **Actualizar**.
* **Error (`errorMessage != null`):** Se provocó activando el modo *Offline* en la pestaña *Network* de Chrome DevTools y pulsando el botón de actualizar. La pantalla muestra el ícono de desconexión, el mensaje *"No se pudieron cargar las tareas."* y el botón **Reintentar**, el cual vuelve a ejecutar `loadTasks()` y recupera la lista completa sin necesidad de reiniciar la app tras reactivar la red.

## Formulario de creación y validación de tareas

TaskFlow incorpora la pantalla `TaskFormScreen` en la ruta `/new` utilizando `Form`, `GlobalKey<FormState>` y controladores `TextEditingController` liberados en `dispose()`:

* **Validaciones personalizadas:** Requiere un título obligatorio de al menos 3 caracteres, admite descripción opcional y selección de prioridad (`Alta`, `Media`, `Baja`).
* **Fecha límite opcional:** Integra `showDatePicker` para seleccionar una fecha opcional sin bloquear el guardado si se omite.
* **Retorno de borrador:** Al pasar la validación, `context.pop(draft)` devuelve un objeto `TaskDraft` a `TaskListScreen`, mostrando un `SnackBar` de confirmación sin realizar aún envío remoto (`POST`).

## Operaciones CRUD HTTP (POST, PATCH y DELETE)

TaskFlow completa el ciclo de creación, edición y eliminación contra la API REST mediante **Dio** en `TaskApiService`:

* **Crear (`POST /todos`):** Envía un mapa JSON con `title`, `completed: false` y `userId`, incorporando la nueva tarea a la lista local tras confirmar la respuesta del servidor.
* **Actualizar (`PATCH /todos/:id`):** Permite editar el título desde `TaskDetailScreen` mediante un diálogo validado y actualiza la interfaz tras recibir confirmación HTTP.
* **Eliminar (`DELETE /todos/:id`):** Muestra un diálogo de confirmación (`AlertDialog`) antes de ejecutar la petición y eliminar el registro del listado.
* **Persistencia simulada en JSONPlaceholder:** Aunque la API responde con éxito a las peticiones `POST`, `PATCH` y `DELETE`, **simula las escrituras** sin guardarlas de forma permanente. Al reiniciar la aplicación o volver a consultar `GET /todos`, el servidor devuelve su catálogo original.


## Manejo de errores HTTP y recuperación

TaskFlow traduce los fallos técnicos de red y de servidor mediante la excepción de dominio `TaskFailure` (`lib/core/task_failure.dart`) en `RemoteTaskRepository`, mostrando mensajes claros al usuario sin exponer trazas técnicas:

* **Fallo de conexión:** Cuando no hay acceso a internet o se interrumpe la red, se muestra *"Revisa tu conexión a internet."* junto con el botón **Reintentar** para recuperar el listado.
* **Tiempo de espera agotado (Timeout):** Si `Dio` supera el límite configurado (`connectionTimeout` o `receiveTimeout`), se informa *"El servidor tardó demasiado."*
* **Errores del servidor (`4xx` / `5xx`):** Ante rutas inválidas o fallos remotos, se indica el código exacto recibido (por ejemplo, *"La API respondió con HTTP 404."*).
* **Prevención de envíos duplicados:** `TasksViewModel` utiliza la bandera `isSaving` para deshabilitar los botones de guardado y eliminación mientras una petición está en curso.


## Pruebas automatizadas (`flutter_test`)

El directorio `test/` verifica el flujo esencial de TaskFlow sin depender de conexión a internet mediante `FakeTaskRepository`:

* **Modelo (`test/task_model_test.dart`):** Valida el mapeo de `Task.fromJson` y los valores predeterminados en campos opcionales.
* **ViewModel (`test/tasks_view_model_test.dart`):** Comprueba la transición a estado vacío cuando no existen registros y el manejo de `TaskFailure` cuando `getTasks` falla.
* **Widgets (`test/task_widgets_test.dart`):** Verifica la validación de título obligatorio en `TaskFormScreen` y el renderizado del estado vacío en `TaskListScreen`.

## Persistencia de preferencias locales (`shared_preferences`)

TaskFlow utiliza `SharedPreferencesAsync` a través del servicio `UserPreferences` (`lib/core/user_preferences.dart`) para leer y guardar de forma asíncrona el nombre mostrado del usuario bajo la clave `user_name` desde `SettingsScreen` (`/settings`).

* **Alcance y seguridad:** Este dato corresponde exclusivamente a una **preferencia local no sensible** para personalizar la interfaz en el dispositivo; **no representa una sesión autenticada** ni almacena credenciales, contraseñas o tokens de acceso.

## Búsqueda, filtrado y accesibilidad

TaskFlow incorpora búsqueda en tiempo real y filtrado local sin alterar la colección original del repositorio:

* **Lista derivada (`TasksViewModel.visibleTasks`):** Filtra `tasks` por coincidencia insensible a mayúsculas en el título (`query`) y por estado pendiente (`onlyPending`), recalculando los resultados con `notifyListeners()` sin realizar nuevas peticiones HTTP.
* **Controles con estado (`TaskSearchControls`):** Conserva el texto del `TextEditingController` durante las reconstrucciones de la interfaz e incluye el botón **Limpiar filtros** para restablecer la vista completa y mostrar el mensaje `No hay resultados para estos filtros.` cuando no hay coincidencias.
* **Accesibilidad:** Todos los botones de solo ícono incluyen `tooltip`, los indicadores de estado combinan iconos distintos (`Icons.check_circle` y `Icons.radio_button_unchecked`) con etiquetas `semanticLabel`, y el diseño se adapta a tamaños de fuente grandes.



[X] La app inicia y consulta la API

[X] Lista y detalle muestran la tarea correcta

[X] Crear, editar y eliminar muestran éxito o error

[X] Reintentar recupera una carga fallida

[X] Filtros y preferencias funcionan

[X] flutter analyze y flutter test terminan bien