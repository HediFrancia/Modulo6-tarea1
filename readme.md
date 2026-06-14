# API REST de Estudiantes con Express.js

Este proyecto consiste en un servidor backend construido con **Express.js** que gestiona una lista de estudiantes llamada **alumnos**  almacenada en memoria local mediante un array de JavaScript (datos quemados, sin base de datos).

El servidor implementa las operaciones y responde utilizando el formato estándar **JSON**, asignando los códigos de estado HTTP correctos para cada tipo de respuesta.

## Características

* **Sin Base de Datos:** Los datos se manejan en un array en tiempo de ejecución.
* **Respuestas JSON:** Intercambio de datos estandarizado.


##  Requisitos Previos

Antes de iniciar, debemos  de instalar:

* **Node.js** 
* Un gestor de paquetes como **npm** (incluido con Node)

## Métodos
Por defecto, Express no sabe cómo interpretar los cuerpos de mensajes estructurados en JSON. Este middleware intercepta todas las peticiones entrantes y transforma el formato JSON del cuerpo (`body`) en un objeto nativo de JavaScript accesible a través de `req.body`.

### Lectura (GET)
* **General:** Retorna todo el arreglo sin mutaciones. Código `200 OK`.
* **Específico:** Accede a los parámetros de la URL mediante `req.params.id`.  y usa el método de arreglos `.find()` para localizarlo. Si no existe, detiene la ejecución inmediatamente con un `return` enviando un `404 Not Found`.

### Escritura (POST)
1. Extrae las propiedades del cuerpo de la petición.
2. Valida la existencia de los datos obligatorios. Si alguno falta, se responde con un código de error de cliente `400 Bad Request`.
3. Calcula el nuevo `id` basándose de forma segura en el último elemento del arreglo (evitando colisiones en caso de eliminaciones previas).
4. Utiliza `.push()` para anexarlo al array y retorna el recurso creado bajo el código `201 Created`.

### Actualización (PUT)
* Usa `.findIndex()` para verificar la posición del recurso.

### Eliminación (DELETE)
* Verifica la existencia previa empleando para poder eliminarlo
