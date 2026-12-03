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


## Alcance de TaskFlow

Problema: necesito organizar mis actividades académicas para saber cuáles tengo pendientes y cuáles he completado.

Usuario objetivo: estudiantes universitarios que necesitan organizar sus tareas y entregas semanales.

### Historias de usuario y criterios de aceptación

1. Como estudiante, quiero ver mis tareas académicas para organizar mis actividades.
   Criterio: la lista muestra el título, la prioridad y el estado de cada tarea.

2. Como estudiante, quiero consultar los detalles de una tarea para conocer la actividad que debo realizar.
   Criterio: al seleccionar una tarea, aparece su descripción, prioridad, estado y usuario.

3. Como estudiante, quiero crear nuevas tareas para registrar mis actividades pendientes.
   Criterio: el formulario permite guardar una tarea válida y mostrarla en el listado.

4. Como estudiante, quiero editar una tarea para actualizar su información.
   Criterio: los cambios guardados aparecen correctamente en el listado y el detalle.

5. Como estudiante, quiero eliminar tareas que ya no necesito para mantener organizada mi lista.
   Criterio: después de confirmar la eliminación, la tarea desaparece del listado.

### Modelo de datos

Task:
- id: identificador único de la tarea (int).
- title: título de la tarea (String).
- description: descripción de la actividad (String).
- priority: prioridad Alta, Media o Baja (String).
- isCompleted: indica si está completada (bool).
- userId: identificador del usuario propietario (int).

### Pantallas previstas

Lista: muestra las tareas académicas y permitirá crear nuevas actividades.

Detalle: muestra la información completa de una tarea y permitirá editarla o eliminarla.

Formulario: permitirá ingresar el título, la descripción y la prioridad de una tarea.

### Requisitos no funcionales

- La navegación debe mostrar textos claros y comprensibles.
- Si se consulta un identificador inexistente, la aplicación debe mostrar un mensaje en lugar de cerrarse.

### Contrato de API que necesitaremos

GET /tasks        listar tareas
GET /tasks/:id    consultar el detalle de una tarea
POST /tasks       crear una tarea
PATCH /tasks/:id  actualizar una tarea
DELETE /tasks/:id eliminar una tarea

La API concreta se elegirá posteriormente. Estas rutas representan las operaciones previstas y todavía no corresponden a un servidor conectado.

## API de tareas

Para el Codelab 07 conecté TaskFlow con JSONPlaceholder, una API REST pública que proporciona datos de prueba. Utilicé Dio para realizar las peticiones HTTP y obtener las tareas que se muestran en la aplicación.

### URL y consulta utilizada

- URL base: https://jsonplaceholder.typicode.com
- Endpoint: `/todos`
- Método HTTP: `GET`
- Parámetro de consulta: `userId=2`
- URL completa: https://jsonplaceholder.typicode.com/todos?userId=2

Primero trabajé con el usuario 1 para comprobar la conexión. Después cambié el valor de `userId` a 2 y verifiqué que la aplicación mostrara tareas diferentes.

### Datos recibidos de la API

La respuesta JSON contiene cuatro campos:

- `userId`: identificador del usuario.
- `id`: identificador de la tarea.
- `title`: título de la tarea.
- `completed`: indica si la tarea está completada.

### Valores predeterminados

Mi modelo `Task` tiene seis propiedades, pero la API solo proporciona cuatro campos. Por eso, TaskFlow completa los datos faltantes con estos valores:

- `description`: Sin descripción (API).
- `priority`: Sin prioridad (API).

Además, el campo `completed` de la API se convierte en `isCompleted` dentro del modelo de TaskFlow.

### Arquitectura utilizada

La aplicación mantiene la arquitectura MVVM con Provider.

El servicio `TaskApiService` realiza la consulta HTTP mediante Dio. El repositorio `RemoteTaskRepository` obtiene las tareas del servicio. El modelo `Task` convierte los datos JSON y el `TasksViewModel` notifica a la interfaz cuando termina la carga.

También conservé `LocalTaskRepository` con las cinco tareas académicas de la sesión anterior como respaldo.

### Actualización del estado de las tareas

Actualmente puedo marcar una tarea como completada o pendiente desde su pantalla de detalle.

Sin embargo, este cambio se realiza únicamente en memoria. JSONPlaceholder se utiliza como API de práctica y TaskFlow todavía no guarda estos cambios permanentemente en el servidor.

Al reiniciar la aplicación, las tareas recuperan el estado que devuelve la API.


## Sesión 8 - Estados de la lista remota

En esta sesión mejoré la aplicación TaskFlow para mostrar
los diferentes estados de una consulta a la API REST,
manteniendo la arquitectura MVVM.

### Estados de la aplicación

- **Carga:** utilicé la opción 3G de las herramientas de
  desarrollador de Chrome para reducir la velocidad de
  conexión y observar el indicador de carga. Durante este
  proceso, el botón de actualización permanece deshabilitado.

- **Éxito:** con una conexión a internet y el userId = 2,
  la aplicación muestra las tareas obtenidas desde la API.
  También comprobé que se puede acceder al detalle de una
  tarea desde el listado.

- **Vacío:** cambié temporalmente el userId a 9999 en
  TaskApiService. La API devolvió una lista vacía y la
  aplicación mostró un mensaje con una opción para
  actualizar las tareas.

- **Error:** utilicé la opción Offline de Chrome DevTools
  y presioné el botón de actualización. La aplicación
  mostró un mensaje de error y el botón Reintentar.

### Prueba de reintento

Restablecí la conexión seleccionando No throttling y
presioné el botón Reintentar. La aplicación recuperó el
listado de tareas sin necesidad de reiniciarse.

### Personalización

Personalicé los mensajes de error y lista vacía, así como
los textos de las acciones de actualización, conservando
el funcionamiento del listado remoto y la navegación
al detalle.

### Configuración final

- API: JSONPlaceholder.
- Endpoint: https://jsonplaceholder.typicode.com/todos?userId=2
- Usuario: 2.
- Arquitectura: MVVM con Provider.
- Cliente HTTP: Dio.

Después de realizar las pruebas, restauré el userId a 2.
Los cambios de estado de las tareas siguen siendo locales
y pueden perderse al consultar nuevamente la API.


## Sesión 9 - Formulario de tareas

En esta sesión incorporé un formulario para preparar
nuevas tareas en TaskFlow, manteniendo la arquitectura
MVVM y los avances de las sesiones anteriores.

### Funcionalidades implementadas

- Formulario con título, descripción y prioridad.
- Validación de título obligatorio.
- Validación de mínimo 3 caracteres en el título.
- Selector de prioridad: Alta, Media y Baja.
- Navegación mediante la ruta /new.
- Botón flotante para abrir el formulario.
- Retorno de los datos mediante TaskDraft.
- Mensaje de confirmación mediante SnackBar.

### Trabajo autónomo incremental

Personalicé los mensajes de validación del título
e incorporé un selector de fecha mediante showDatePicker.

La fecha es opcional, por lo que el usuario puede
guardar el formulario sin seleccionarla.

### Pruebas realizadas

- Validación de título vacío.
- Validación de título de dos caracteres.
- Retorno de un formulario válido.
- Guardar el formulario sin seleccionar una fecha.

### Alcance de la sesión

El formulario devuelve un borrador temporal a la
pantalla del listado. Todavía no crea registros en
la API REST, ya que la petición POST se implementará
en la sesión 10.


## Sesión 10 - Operaciones CRUD con API REST

En esta sesión completé las operaciones CRUD de TaskFlow
mediante peticiones HTTP utilizando Dio y JSONPlaceholder,
manteniendo la arquitectura MVVM y Provider.

### Funcionalidades implementadas

- Creación de tareas mediante POST.
- Consulta de tareas mediante GET.
- Edición del título mediante PATCH.
- Eliminación de tareas mediante DELETE.
- Diálogo de confirmación antes de eliminar.
- Mensajes de éxito y error mediante SnackBar.
- Actualización del listado después de cada operación exitosa.

### Trabajo autónomo incremental

Completé el flujo de creación, edición y eliminación de
tareas utilizando la API REST y mapas JSON para enviar
los datos correspondientes.

### Pruebas realizadas

- Creación de una nueva tarea.
- Edición del título de una tarea existente.
- Cancelación de una eliminación.
- Eliminación de una tarea con confirmación.
- Manejo de errores de conexión al crear una tarea.
- Reinicio de la aplicación para comprobar la
  persistencia simulada.

### Limitaciones de la API

JSONPlaceholder simula las operaciones de escritura
mediante POST, PATCH y DELETE, pero no almacena
permanentemente los cambios.

Al realizar una nueva consulta o reiniciar la aplicación,
se recuperan los datos originales de la API.

La descripción y la prioridad de las tareas creadas
se conservan localmente durante la ejecución.


## Sesión 11 - Manejo de errores y recuperación

En esta sesión mejoré el manejo de errores de TaskFlow,
permitiendo distinguir diferentes fallos de la API REST
y evitando solicitudes repetidas durante las operaciones CRUD.

### Funcionalidades implementadas

- Creación de la excepción de dominio TaskFailure.
- Identificación de errores de conexión.
- Manejo de tiempos de espera agotados.
- Identificación de respuestas HTTP incorrectas.
- Mensajes de error comprensibles para el usuario.
- Recuperación mediante el botón Reintentar.
- Control de envíos mediante la bandera isSaving.
- Deshabilitación de botones durante las solicitudes.
- Restablecimiento del estado mediante finally.

### Trabajo autónomo incremental

Implementé el manejo de excepciones y el control de
envíos repetidos, manteniendo la arquitectura MVVM,
Provider y las operaciones CRUD de la sesión anterior.

### Pruebas realizadas

- Simulación de pérdida de conexión a internet.
- Recuperación mediante el botón Reintentar.
- Simulación de error HTTP 404.
- Restauración de la ruta original de la API.
- Creación de tareas con respuesta HTTP 201.
- Edición de tareas con respuesta HTTP 200.
- Eliminación de tareas con respuesta HTTP 200.
- Comprobación de solicitudes sin duplicados registrados.


## Sesión 12 - Pruebas de modelos, ViewModel y widgets

En esta sesión implementé pruebas automatizadas para
comprobar el funcionamiento de TaskFlow, utilizando
flutter_test y un repositorio falso en memoria, sin
depender de la conexión a la API REST.

### Funcionalidades implementadas

- Prueba unitaria de conversión de datos JSON al modelo Task.
- Creación de FakeTaskRepository para simular datos locales.
- Prueba del estado vacío del ViewModel.
- Prueba del manejo de errores durante la carga de tareas.
- Prueba de validación del título obligatorio del formulario.
- Prueba de visualización del estado vacío de la lista.
- Actualización de la prueba anterior del listado de tareas.

### Archivos de pruebas

- test/task_model_test.dart
- test/fake_task_repository.dart
- test/tasks_view_model_test.dart
- test/task_widgets_test.dart
- test/widget_test.dart

### Trabajo autónomo incremental

Implementé las pruebas del modelo, ViewModel y widgets
utilizando datos controlados en memoria. También actualicé
la prueba anterior para que se adapte al funcionamiento
actual de TaskFlow.

### Pruebas realizadas

- Conversión del campo completed y asignación de valores
  predeterminados en el modelo Task.
- Carga de una lista vacía en el ViewModel.
- Simulación de un error de conexión mediante TaskFailure.
- Validación del formulario al guardar un título vacío.
- Visualización del mensaje de lista vacía.
- Visualización del listado de tareas del repositorio local.

### Resultados obtenidos

Ejecuté las pruebas mediante el comando flutter test,
obteniendo los siguientes resultados:

- Total de pruebas: 6.
- Pruebas exitosas: 6.
- Pruebas fallidas: 0.
- Porcentaje de éxito: 100%.

También ejecuté las pruebas sin conexión a internet,
comprobando que funcionan correctamente sin consultar
JSONPlaceholder.

Resultado final: All tests passed!
