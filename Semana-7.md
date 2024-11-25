# Introducción

A continuación se describen los resultados obtenidos de la semana 7 separados por:
1. Listado de funcionalidades: Cada funcionalidad debe tener, como mínimo, una descripción.
2. Escenarios seleccionados para pruebas: Cada escenario debe tener, por lo menos, un identificador único, una descripción, y la funcionalidad asociada, 120 en total.
3. Decision de eleccion de herramienta.
4. Issues

## Funcionalidades

### Funcionalidad 1: Pages


Descripción: La funcionalidad de Page Management permite la creación, edición, previsualización, filtrado y eliminación de páginas dentro del sistema de administración de contenido (CMS). Con esta funcionalidad, los usuarios pueden gestionar páginas para su sitio web, ya sea creando contenido nuevo, actualizando información existente o filtrando y organizando el contenido en draft, publicado o destacado.

Usos:

* Crear Página: Permite a los usuarios crear una nueva página ingresando un título y una descripción. Una vez creada, la página aparece en el listado con su estado (por ejemplo, draft, published o scheduled).

* Editar Página: Proporciona la capacidad de editar páginas ya existentes, permitiendo modificar el título y la descripción. Los cambios realizados se reflejan en el listado de páginas.

* Previsualizar Página: Los usuarios pueden ver una vista previa de cómo se vería la página cuando esté publicada en el sitio, lo cual es útil para verificar el diseño y el contenido desde la perspectiva de un usuario final.

* Filtrar Páginas: Permite aplicar filtros al listado de páginas, como mostrar solo páginas en draft, publicadas o destacadas. Los filtros adicionales incluyen el tipo de acceso (público, solo para miembros, solo para miembros de pago) y el autor de la página.

* Eliminar Página: Los usuarios pueden eliminar una página del listado de manera definitiva. Esta acción asegura que el contenido no deseado o antiguo sea removido del sitio.

* Publicar Página: Una vez que una página está lista, el usuario puede publicarla, lo que hace que el contenido esté disponible para los visitantes del sitio.

### Funcionalidad 2: Posts


Descripción: La funcionalidad de Post Management permite a los usuarios crear, editar, previsualizar, filtrar y eliminar publicaciones en un sitio web. Este sistema de gestión es esencial para organizar y controlar el contenido que será visible para los visitantes del sitio, brindando opciones para programar, destacar y establecer el acceso a las publicaciones según diferentes niveles de visibilidad y autoría.

Usos:

* Crear Publicación: Permite a los usuarios iniciar una nueva publicación ingresando un título y el contenido. Esta publicación puede guardarse en modo draft o publicarse directamente para que esté visible en el sitio.

* Editar Publicación: Brinda la capacidad de modificar una publicación existente, permitiendo cambiar el título, contenido, etiquetas y configuración de acceso. Los cambios se reflejan inmediatamente en el listado de publicaciones.

* Previsualizar Publicación: Los usuarios pueden ver una vista previa de cómo se verá la publicación en el sitio, permitiendo verificar la apariencia y el contenido desde la perspectiva de un usuario final antes de publicar.

* Filtrar Publicaciones: Ofrece varios filtros para organizar el listado de publicaciones, tales como mostrar solo borradores, publicaciones destacadas o publicaciones programadas. Los filtros adicionales incluyen el acceso (público, solo para miembros, solo para miembros de pago), autor y etiquetas.

* Eliminar Publicación: Permite al usuario eliminar una publicación, asegurando que contenido obsoleto o innecesario ya no esté disponible en el sitio.

* Publicar o Programar Publicación: Los usuarios pueden publicar una entrada inmediatamente o programarla para que se publique en una fecha y hora específicas. Esta opción es útil para planificar la visibilidad del contenido.

* Configurar Acceso y Características Adicionales: En la configuración de cada publicación, los usuarios pueden definir el acceso, asignar etiquetas, añadir imágenes destacadas y ajustar opciones avanzadas como inyección de código o metadatos para SEO y tarjetas de redes sociales.

### Funcionalidad 3: Tags

Descripción: La funcionalidad de Tag Management permite a los usuarios organizar y categorizar el contenido mediante el uso de etiquetas (tags). Estas etiquetas pueden ser públicas, visibles para todos los visitantes, o internas, usadas solo para la organización interna del sitio. Los usuarios pueden personalizar cada etiqueta con colores, imágenes y configuraciones avanzadas de metadatos y tarjetas de redes sociales para mejorar la visibilidad en motores de búsqueda y redes sociales.

Usos:

* Crear Nueva Etiqueta: Permite crear una etiqueta nueva, asignándole un nombre, color, imagen, y descripción. Los usuarios pueden establecer si la etiqueta será pública o interna según sus necesidades de organización de contenido.

* Editar Etiqueta: Los usuarios pueden modificar etiquetas existentes, cambiando detalles como el nombre, el color, la imagen, el slug (URL amigable) y la descripción. Esta flexibilidad permite actualizar y mantener la estructura de etiquetas de manera organizada.

* Organizar Publicaciones por Etiquetas: Las etiquetas se pueden asignar a publicaciones específicas para clasificarlas en el sitio. Esto facilita que los visitantes encuentren contenido relacionado o específico mediante filtros basados en etiquetas.

* Configurar Metadatos y Tarjetas Sociales: Cada etiqueta cuenta con opciones de personalización avanzada para SEO y redes sociales, como metadatos, configuración de tarjeta para Facebook y otras redes sociales, e inyección de código. Esto permite mejorar la visibilidad y el atractivo del contenido en diferentes plataformas.

* Visualizar y Gestionar Listado de Etiquetas: Los usuarios pueden ver todas las etiquetas creadas en un listado que muestra el nombre, el slug y la cantidad de publicaciones asociadas a cada etiqueta. Esto facilita la revisión rápida y la gestión de las etiquetas aplicadas en el contenido del sitio.

### Funcionalidad 4: Members

Descripción: La funcionalidad de Member Management permite a los administradores gestionar los suscriptores del sitio, creando y organizando listas de miembros que pueden suscribirse a contenidos y recibir newsletters. Esta herramienta es clave para desarrollar y retener una audiencia, permitiendo enviar contenido exclusivo a los miembros y controlar su participación en el sitio.

Usos:

* Agregar Nuevo Miembro: Permite añadir manualmente un nuevo miembro proporcionando su nombre, correo electrónico y etiquetas personalizadas para una mejor organización. Los administradores también pueden agregar notas internas para cada miembro.

* Gestionar Suscripciones a Newsletters: Los administradores pueden activar o desactivar la suscripción de cada miembro a las newsletters, controlando si recibirán o no correos electrónicos de actualización.

* Filtrar y Buscar Miembros: La herramienta ofrece una amplia variedad de filtros para organizar y segmentar a los miembros. Los filtros incluyen parámetros como nombre, correo, fecha de suscripción, última vez que se vio, tasa de apertura de correos, y más, facilitando la segmentación y análisis de la audiencia.

* Editar Información del Miembro: Permite actualizar la información básica de un miembro, como su nombre, correo y etiquetas. Los administradores también pueden ver la actividad del miembro, como el historial de engagement y la información de suscripción.

* Importar y Exportar Miembros: Los administradores pueden importar listas de miembros desde un archivo CSV o exportar la lista completa para integrarla con otras herramientas de marketing o análisis.

* Funciones Avanzadas de Gestión: Opciones avanzadas permiten impersonar al miembro, cerrar sesión en todos los dispositivos o eliminarlo completamente de la base de datos de suscriptores.

* Análisis de Engagement: Muestra estadísticas de interacción con los correos, como la tasa de apertura y clics, para evaluar la efectividad de las campañas de email y el engagement de cada miembro.

### Funcionalidad 5: Settings

**Descripción:** La sección de **Settings** en Ghost permite a los administradores configurar y personalizar los aspectos esenciales del sitio web. Esta área facilita la administración de la identidad del sitio, el diseño, el acceso de los miembros y las integraciones avanzadas con otras herramientas.

**Usos:**

- **Configuración Básica:**
  - **Title & Description:** Establece el título y la descripción del sitio, visibles en motores de búsqueda y navegadores.
  - **Site Timezone:** Configura la zona horaria del sitio para que las publicaciones reflejen la fecha y hora correctas.
  - **Publication Language:** Selecciona el idioma principal del sitio para mejorar la accesibilidad y el SEO.
  - **Meta Data:** Proporciona información adicional para motores de búsqueda, optimizando la visibilidad en Google.

- **Personalización del Sitio:**
  - **Design & Branding:** Permite personalizar la apariencia del sitio, incluyendo temas, colores y el logo, para alinear el diseño con la marca.
  - **Navigation:** Configura menús primarios y secundarios para facilitar la navegación de los usuarios.
  - **Announcement Bar:** Destaca mensajes importantes o promociones en la parte superior del sitio.

- **Membresías:**
  - **Portal Settings:** Personaliza el flujo de registro y suscripción de los miembros, permitiendo una experiencia de usuario amigable.
  - **Access:** Define las opciones de acceso y suscripción, incluyendo quién puede registrarse y el nivel de acceso a los contenidos.
  - **Tiers:** Configura planes de suscripción con precios personalizados, y utiliza **Stripe** para procesar pagos de membresía.
  - **Analytics:** Activa el seguimiento de datos como aperturas de correos y clics en enlaces para entender el engagement de los miembros.

- **Crecimiento:**
  - **Recommendations:** Permite recomendar publicaciones a la audiencia y recibir recomendaciones de otros sitios.
  - **Embeddable Signup Form:** Facilita el crecimiento de la audiencia mediante formularios de registro que pueden insertarse en cualquier parte de la web.

- **Newsletters y Email:**
  - **Newsletter Sending:** Activa el envío de newsletters y establece si los posts se enviarán por email a los suscriptores.
  - **Default Recipients:** Configura los destinatarios predeterminados para cada nuevo contenido publicado.
  - **Mailgun Integration:** Integra Mailgun para envíos masivos de correos, mejorando la capacidad de distribución de newsletters.

- **Configuración Avanzada:**
  - **Integrations:** Conecta el sitio con aplicaciones como **Zapier**, **Slack** y **Unsplash** para mejorar la funcionalidad y la automatización.
  - **Migration Tools:** Permite importar y exportar contenido y suscriptores desde y hacia otras plataformas (ej. Substack, Medium, Mailchimp).
  - **Code Injection:** Añade código personalizado en el sitio, ideal para rastreadores o personalización avanzada.
  - **Labs:** Área para probar funciones experimentales de Ghost.
  - **History:** Registra los eventos del sistema, útil para revisar cambios y actividades recientes.
  - **Danger Zone:** Opción para eliminar todo el contenido del sitio de forma permanente, útil en situaciones de reinicio completo.


## Escenarios de pruebas

Descripción de las estrategias usadas y cómo se integran estas estrategias en los escenarios de pruebas. Se debe evidenciar en la descripción que se usan las tres estrategias solicitadas: pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio. [20 puntos]

**Consideraciones:**
- En el feature de pages se agrego un escenario de limpiar los datos antes de empezar con el siguiente pool, eliminando todas las paginas justo antes del comienzo de los escenarios restantes.

### Escenarios de prueba - Estrategia Datos Aleatorios

Los datos se generaron con la libreria de Faker de javascript.


### Escenarios de prueba - Estrategia pool de datos (pseudo) aleatorio dinámico 

Para el pool de datos (pseudo) aleatorio dinámico se usaron los datos generados desde mockaroo, y se conectaron a la API gratuita del mismo por el endpoint GET, donde se observan para cada feature las siguientes columnas:

* Post: ENDPOINT GET 
  - https://my.api.mockaroo.com/Post.json?key=a74153e0
  - https://my.api.mockaroo.com/PostLongExcerpt.json?key=a74153e0
  - https://my.api.mockaroo.com/PostLongTitle.json?key=a74153e0
![image](https://github.com/user-attachments/assets/9067d70c-3735-441a-aa50-9f98fd4a4754)

* Page: ENDPOINT GET - https://my.api.mockaroo.com/Page.json?key=93170200
![image](https://github.com/user-attachments/assets/fee93dd5-0b7d-4457-8bf5-c8bd45788519)

* Tag: ENDPOINT GET - https://my.api.mockaroo.com/tag.json?key=75b08cb0
![image](https://github.com/user-attachments/assets/0ffceff4-2a5d-4b0d-8b92-63f38d969566)

* Member: ENDPOINT GET 
  - https://my.api.mockaroo.com/Member.json?key=a74153e0
  - https://my.api.mockaroo.com/MemberInvalidEmail.json?key=a74153e0
  - https://my.api.mockaroo.com/MemberLongNote.json?key=a74153e0
  - https://my.api.mockaroo.com/MemberLongName.json?key=a74153e0
![image](https://github.com/user-attachments/assets/e26f3c15-daf2-4b79-8125-131e16ece63b)

* Settings: ENDPOINT GET - https://my.api.mockaroo.com/settings.json?key=75b08cb0
![image](https://github.com/user-attachments/assets/b4fa4f1f-dd77-47a7-b274-24e8bedf3920)

### Escenarios de prueba - Estrategia pool de datos a-priori

Para el pool de datos a-priori se usaron los datos generados desde mockaroo, y se descargaron en formato JSON en la carpeta del repositorio "data", donde se observan para cada feature las siguientes columnas:

* Post:
  - data/post/post_data.json
  - data/post/post_long_excerpt_data.json
  - data/post/post_long_title_data.json
![image](https://github.com/user-attachments/assets/9067d70c-3735-441a-aa50-9f98fd4a4754)

* Page: data/page.json
![image](https://github.com/user-attachments/assets/fee93dd5-0b7d-4457-8bf5-c8bd45788519)

* Tag: data/tag_input.json
![image](https://github.com/user-attachments/assets/0ffceff4-2a5d-4b0d-8b92-63f38d969566)

* Member: 
  - data/member/member_data.json
  - data/member/member_invalid_email_data.json
  - data/member/member_long_name_data.json
  - data/member/member_long_note_data.json
![image](https://github.com/user-attachments/assets/e26f3c15-daf2-4b79-8125-131e16ece63b)

* Settings: data/settings_input.json
![image](https://github.com/user-attachments/assets/b4fa4f1f-dd77-47a7-b274-24e8bedf3920)

### Escenario Prueba 01:

* **Id**: 001 Create Post - Random Data

* **Descripción**: Se valida que con la información registrada en el post se pueda realizar la publicación del mismo.

* **Funcionalidad asociada**: Post

### Escenario Prueba 02:

* **Id**: 002 Edit Post - Random Data

* **Descripción**: Se crea un post y luego se edita. Se valida que el post se actualice en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 02:

* **Id**: 003 Delete Post - Random Data

* **Descripción**: Se crea un post y luego se elimina. Se valida que el post no exista en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 04:

* **Id**: 004 Create Post With a Title Longer Than 255 Characters - Random Data

* **Descripción**: Se crea un post con título mayor a 255 caracteres. Se valida que se muestre un error.

* **Funcionalidad asociada**: Post

### Escenario Prueba 05:

* **Id**: 005 Edit Post With a Title Longer Than 255 Characters - Random Data

* **Descripción**: Se crea un post, se edita y se le asigna un título con una longitud mayor a 255 caracteres y se valida que se muestre un error.

* **Funcionalidad asociada**: Post

### Escenario Prueba 06:

* **Id**: 006 Create Post With a Excerpt Longer Than 300 Characters - Random Data

* **Descripción**: Se intenta crea un post con un excerpt mayor a 300 caracteres. Se valida que falle y que no aparezca en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 07:

* **Id**: 007 Edit Post With a Excerpt Longer Than 300 Characters - Random Data

* **Descripción**: Se crea un post, se intenta editar un post con un excerpt mayor a 300 caracteres. Se valida que falle y que no aparezca las ediciones en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 08:

* **Id**: 008 - Create Tag With Huge Title - Random Data

* **Descripción**: Se intenta crear un tag con un título mayor a 191 caracteres. Se valida que se muestre un mensaje de error.

* **Funcionalidad asociada**: Tag

### Escenario Prueba 09:

* **Id**: 009 - Create Tag With Huge Description - Random Data

* **Descripción**: Se intenta crear un tag con una descripción mayor a 500 caracteres. Se valida que se muestre un mensaje de error.

* **Funcionalidad asociada**: Tag

### Escenario Prueba 10:

* **Id**: 010 - Settings - Set General Language With Huge Value- Random Data

* **Descripción**: Se intenta guardar un valor muy largo en el campo de language de la aplicación. Se valida que el valor haya sido guardado.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 11:

* **Id**: 011 Create Post - Pseudo Random Data Pool

* **Descripción**: Se valida que con la información registrada en el post se pueda realizar la publicación del mismo.

* **Funcionalidad asociada**: Post

### Escenario Prueba 12:

* **Id**: 012 Edit Post - Pseudo Random Data Pool

* **Descripción**: Se crea un post y luego se edita. Se valida que el post se actualice en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 13:

* **Id**: 013 Delete Post - Pseudo Random Data Pool

* **Descripción**: Se crea un post y luego se elimina. Se valida que el post no exista en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 14:

* **Id**: 014 Create Post With a Title Longer Than 255 Characters - Pseudo Random Data Pool

* **Descripción**: Se crea un post con título mayor a 255 caracteres. Se valida que se muestre un error.

* **Funcionalidad asociada**: Post

### Escenario Prueba 15:

* **Id**: 015 Edit Post With a Title Longer Than 255 Characters - Pseudo Random Data Pool

* **Descripción**: Se crea un post, se edita y se le asigna un título con una longitud mayor a 255 caracteres y se valida que se muestre un error.

* **Funcionalidad asociada**: Post

### Escenario Prueba 16:

* **Id**: 016 Create Post With a Excerpt Longer Than 300 Characters - Pseudo Random Data Pool

* **Descripción**: Se intenta crea un post con un excerpt mayor a 300 caracteres. Se valida que falle y que no aparezca en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 17:

* **Id**: 017 Edit Post With a Excerpt Longer Than 300 Characters - Pseudo Random Data Pool

* **Descripción**: Se crea un post, se intenta editar un post con un excerpt mayor a 300 caracteres. Se valida que falle y que no aparezca las ediciones en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 18:

* **Id**: 018 - Create Tag With Huge Title - Pseudo Random Data Pool

* **Descripción**: Se intenta crear un tag con un título mayor a 191 caracteres. Se valida que se muestre un mensaje de error.

* **Funcionalidad asociada**: Tag

### Escenario Prueba 19:

* **Id**: 019 - Create Tag With Huge Description - Pseudo Random Data Pool

* **Descripción**: Se intenta crear un tag con una descripción mayor a 500 caracteres. Se valida que se muestre un mensaje de error.

* **Funcionalidad asociada**: Tag

### Escenario Prueba 20:

* **Id**: 020 - Settings - Set General Language With Huge Value - Pseudo Random Data Pool

* **Descripción**: Se intenta guardar un valor muy largo en el campo de language de la aplicación. Se valida que el valor haya sido guardado.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 21:

* **Id**: 021 Create Post - A-priori Data Pool

* **Descripción**: Se valida que con la información registrada en el post se pueda realizar la publicación del mismo.

* **Funcionalidad asociada**: Post

### Escenario Prueba 22:

* **Id**: 022 Edit Post - A-priori Data Pool

* **Descripción**: Se crea un post y luego se edita. Se valida que el post se actualice en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 23:

* **Id**: 023 Delete Post - A-priori Data Pool

* **Descripción**: Se crea un post y luego se elimina. Se valida que el post no exista en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 24:

* **Id**: 024 Create Post With a Title Longer Than 255 Characters - A-priori Data Pool

* **Descripción**: Se crea un post con título mayor a 255 caracteres. Se valida que se muestre un error.

* **Funcionalidad asociada**: Post

### Escenario Prueba 25:

* **Id**: 025 Edit Post With a Title Longer Than 255 Characters -A-priori Data Pool

* **Descripción**: Se crea un post, se edita y se le asigna un título con una longitud mayor a 255 caracteres y se valida que se muestre un error.

* **Funcionalidad asociada**: Post

### Escenario Prueba 26:

* **Id**: 026 Create Post With a Excerpt Longer Than 300 Characters - A-priori Data Pool

* **Descripción**: Se intenta crea un post con un excerpt mayor a 300 caracteres. Se valida que falle y que no aparezca en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 27:

* **Id**: 027 Edit Post With a Excerpt Longer Than 300 Characters - A-priori Data Pool

* **Descripción**: Se crea un post, se intenta editar un post con un excerpt mayor a 300 caracteres. Se valida que falle y que no aparezca las ediciones en el listado de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 28:

* **Id**: 028 - Create Tag With Huge Title - A-priori Data Pool

* **Descripción**: Se intenta crear un tag con un título mayor a 191 caracteres. Se valida que se muestre un mensaje de error.

* **Funcionalidad asociada**: Tag

### Escenario Prueba 29:

* **Id**: 029 - Create Tag With Huge Description - A-priori Data Pool

* **Descripción**: Se intenta crear un tag con una descripción mayor a 500 caracteres. Se valida que se muestre un mensaje de error.

* **Funcionalidad asociada**: Tag

### Escenario Prueba 30:

* **Id**: 030 - Settings - Set General Language With Huge Value - A-priori Data Pool

* **Descripción**: Se intenta guardar un valor muy largo en el campo de language de la aplicación. Se valida que el valor haya sido guardado.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 31:

* **Id**: 031 - Create Page Valid Data - Random Data

* **Descripción**: Crear una page incluyendo el título y el contenido con datos validos. El page será publicado y se podrá ver en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 32:

* **Id**: 032 - Create Page Invalid Data - Random Data

* **Descripción**: Crear una Page con datos invalidos incluyendo el título y el contenido. El titulo excede los 255 caracteres permitidos por ghost. La Page no podrá será publicada.

* **Funcionalidad asociada**: Page

### Escenario Prueba 33:

* **Id**: 033 - Edit Page Valid Data - Random Data

* **Descripción**: Editar una page cambiando el título y el contenido. La page será editada y se podrá ver actualizada en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 34:

* **Id**: 034 - Edit Page Invalid Data - Random Data

* **Descripción**: Editar una page cambiando el título y el contenido. El nuevo titulo excede los 255 caracteres permitidos y por lo tanto, La page no será editada.

* **Funcionalidad asociada**: Page

### Escenario Prueba 35:

* **Id**: 035 - Preview Page Valid Data - Random Data

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título y la descripción se encuentran.

* **Funcionalidad asociada**: Page

### Escenario Prueba 36:

* **Id**: 036 - Preview Page with Button Valid Data - Random Data

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título, la descripción y el boton con nombre que lleva a una nueva url, se encuentran.

* **Funcionalidad asociada**: Page

### Escenario Prueba 37:

* **Id**: 037 - Preview Page with Button Invalid Data - Random Data

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título, la descripción y el botón con nombre que lleva a una nueva url, se encuentran. Sin embargo, la url del boton no se coloca en formato de URL y ghost no muestra un error por esto.

* **Funcionalidad asociada**: Page

### Escenario Prueba 38:

* **Id**: 038 - Filter Draft Page Valid Data - Random Data

* **Descripción**: Filtrar las paginas por draft y verificar que la página creada se encuentra en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 39:

* **Id**: 039 - Filter Draft Page Invalid Data - Random Data

* **Descripción**: Filtrar las paginas por draft y verificar que la página creada se encuentra en la lista de pages. Sin embargo, la página al salir y no guardar se deja con el título que excede los 255 caracteres y ghost no arroja un error de longitud de título sino de no guardar cambios.

* **Funcionalidad asociada**: Page

### Escenario Prueba 40:

* **Id**: 040 - Delete Page - Random Data

* **Descripción**: Se crea una Page y se elimina de forma exitosa desde la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 41:

* **Id**: 041 - Create Page Valid Data - Pseudo Random Data Pool

* **Descripción**: Crear una page incluyendo el título y el contenido con datos validos. El page será publicado y se podrá ver en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 42:

* **Id**: 042 - Create Page Invalid Data - Pseudo Random Data Pool

* **Descripción**: Crear una Page con datos invalidos incluyendo el título y el contenido. El titulo excede los 255 caracteres permitidos por ghost. La Page no podrá será publicada.

* **Funcionalidad asociada**: Page

### Escenario Prueba 43:

* **Id**: 043 - Edit Page Valid Data - Pseudo Random Data Pool

* **Descripción**: Editar una page cambiando el título y el contenido. La page será editada y se podrá ver actualizada en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 44:

* **Id**: 044 - Edit Page Invalid Data - Pseudo Random Data Pool

* **Descripción**: Editar una page cambiando el título y el contenido. El nuevo titulo excede los 255 caracteres permitidos y por lo tanto, La page no será editada.

* **Funcionalidad asociada**: Page

### Escenario Prueba 45:

* **Id**: 045 - Preview Page Valid Data - Pseudo Random Data Pool

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título y la descripción se encuentran.

* **Funcionalidad asociada**: Page

### Escenario Prueba 46:

* **Id**: 046 - Preview Page with Button Valid Data - Pseudo Random Data Pool

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título, la descripción y el boton con nombre que lleva a una nueva url, se encuentran.

* **Funcionalidad asociada**: Page

### Escenario Prueba 47:

* **Id**: 047 - Preview Page with Button Invalid Data - Pseudo Random Data Pool

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título, la descripción y el botón con nombre que lleva a una nueva url, se encuentran. Sin embargo, la url del boton no se coloca en formato de URL y ghost no muestra un error por esto.

* **Funcionalidad asociada**: Page

### Escenario Prueba 48:

* **Id**: 048 - Filter Draft Page Valid Data - Pseudo Random Data Pool

* **Descripción**: Filtrar las paginas por draft y verificar que la página creada se encuentra en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 49:

* **Id**: 049 - Filter Draft Page Invalid Data - Pseudo Random Data Pool

* **Descripción**: Filtrar las paginas por draft y verificar que la página creada se encuentra en la lista de pages. Sin embargo, la página al salir y no guardar se deja con el título que excede los 255 caracteres y ghost no arroja un error de longitud de título sino de no guardar cambios.

* **Funcionalidad asociada**: Page

### Escenario Prueba 50:

* **Id**: 050 - Delete Page - Pseudo Random Data Pool

* **Descripción**: Se crea una Page y se elimina de forma exitosa desde la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 51:

* **Id**: 051 - Create Page Valid Data - A-priori Data Pool

* **Descripción**: Crear una page incluyendo el título y el contenido con datos validos. El page será publicado y se podrá ver en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 52:

* **Id**: 052 - Create Page Invalid Data - A-priori Data Pool

* **Descripción**: Crear una Page con datos invalidos incluyendo el título y el contenido. El titulo excede los 255 caracteres permitidos por ghost. La Page no podrá será publicada.

* **Funcionalidad asociada**: Page

### Escenario Prueba 53:

* **Id**: 053 - Edit Page Valid Data - A-priori Data Pool

* **Descripción**: Editar una page cambiando el título y el contenido. La page será editada y se podrá ver actualizada en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 54:

* **Id**: 054 - Edit Page Invalid Data - A-priori Data Pool

* **Descripción**: Editar una page cambiando el título y el contenido. El nuevo titulo excede los 255 caracteres permitidos y por lo tanto, La page no será editada.

* **Funcionalidad asociada**: Page

### Escenario Prueba 55:

* **Id**: 055 - Preview Page Valid Data - A-priori Data Pool

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título y la descripción se encuentran.

* **Funcionalidad asociada**: Page

### Escenario Prueba 56:

* **Id**: 056 - Preview Page with Button Valid Data - A-priori Data Pool

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título, la descripción y el boton con nombre que lleva a una nueva url, se encuentran.

* **Funcionalidad asociada**: Page

### Escenario Prueba 57:

* **Id**: 057 - Preview Page with Button Invalid Data - A-priori Data Pool

* **Descripción**: Previsualizar la page que se crea de forma exitosa, validando que el título, la descripción y el botón con nombre que lleva a una nueva url, se encuentran. Sin embargo, la url del boton no se coloca en formato de URL y ghost no muestra un error por esto.

* **Funcionalidad asociada**: Page

### Escenario Prueba 48:

* **Id**: 058 - Filter Draft Page Valid Data - A-priori Data Pool

* **Descripción**: Filtrar las paginas por draft y verificar que la página creada se encuentra en la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 59:

* **Id**: 059 - Filter Draft Page Invalid Data - A-priori Data Pool

* **Descripción**: Filtrar las paginas por draft y verificar que la página creada se encuentra en la lista de pages. Sin embargo, la página al salir y no guardar se deja con el título que excede los 255 caracteres y ghost no arroja un error de longitud de título sino de no guardar cambios.

* **Funcionalidad asociada**: Page

### Escenario Prueba 60:

* **Id**: 060 - Delete Page - A-priori Data Pool

* **Descripción**: Se crea una Page y se elimina de forma exitosa desde la lista de pages.

* **Funcionalidad asociada**: Page

### Escenario Prueba 61:

* **Id**: 061 - Create Tag - Random Data

* **Descripción**: Crea un tag ingresando su nombre, slug, descripción y un color. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 62:

* **Id**: 062 - Create Tag - Pseudo Random Data Pool

* **Descripción**: Crea un tag ingresando su nombre, slug, descripción y un color. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 63:

* **Id**: 063 - Create Tag - A-priori Data Pool

* **Descripción**: Crea un tag ingresando su nombre, slug, descripción y un color. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 64:

* **Id**: 064 - Edit Tag - Random Data

* **Descripción**: Este escenario primero crea un tag ingresando su nombre, slug, descripción y un color. Luego, actualiza todos estos valores por unos nuevos. Al final, se valida que todo haya sido guardado correctamente. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 65:

* **Id**: 065 - Edit Tag - Pseudo Random Data Pool

* **Descripción**: Este escenario primero crea un tag ingresando su nombre, slug, descripción y un color. Luego, actualiza todos estos valores por unos nuevos. Al final, se valida que todo haya sido guardado correctamente. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 66:

* **Id**: 066 - Edit Tag - A-priori Data Pool

* **Descripción**: Este escenario primero crea un tag ingresando su nombre, slug, descripción y un color. Luego, actualiza todos estos valores por unos nuevos. Al final, se valida que todo haya sido guardado correctamente. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 67:

* **Id**: 067 - Delete Tag - Random Data

* **Descripción**: La idea es crear un tag con los datos necesarios para luego eliminarlo. La validación se realiza en la lista de tags, revisando que el tag ya no existe. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 68:

* **Id**: 068 - Delete Tag - Pseudo Random Data Pool

* **Descripción**: La idea es crear un tag con los datos necesarios para luego eliminarlo. La validación se realiza en la lista de tags, revisando que el tag ya no existe. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 69:

* **Id**: 069 - Delete Tag - A-priori Data Pool

* **Descripción**: La idea es crear un tag con los datos necesarios para luego eliminarlo. La validación se realiza en la lista de tags, revisando que el tag ya no existe. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 70:

* **Id**: 070 - Create Tag With Metadata - Random Data

* **Descripción**: Este escenario consiste en crear un tag ingresando la información de Meta. Igualmente, se valida que dicho tag haya sido creaado correctamente. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 71:

* **Id**: 071 - Create Tag With Metadata - Pseudo Random Data Pool

* **Descripción**: Este escenario consiste en crear un tag ingresando la información de Meta. Igualmente, se valida que dicho tag haya sido creaado correctamente. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 72:

* **Id**: 072 - Create Tag With Metadata - A-priori Data Pool

* **Descripción**: Este escenario consiste en crear un tag ingresando la información de Meta. Igualmente, se valida que dicho tag haya sido creaado correctamente. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 73:

* **Id**: 073 - Create Tag With X Card - Random Data

* **Descripción**: Este escenario consiste en crear un tag ingresando la información de X (red social). Igualmente, se valida que dicho tag haya sido creaado correctamente. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 74:

* **Id**: 074 - Create Tag With X Card - Pseudo Random Data Pool

* **Descripción**: Este escenario consiste en crear un tag ingresando la información de X (red social). Igualmente, se valida que dicho tag haya sido creaado correctamente. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 75:

* **Id**: 075 - Create Tag With X Card - A-priori Data Pool

* **Descripción**: Este escenario consiste en crear un tag ingresando la información de X (red social). Igualmente, se valida que dicho tag haya sido creaado correctamente. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 76:

* **Id**: 076 - Settings - Set General Title and Description - Random Data

* **Descripción**: El objetivo es cambiar el título y la descripción general de ghost. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 77:

* **Id**: 077 - Settings - Set General Title and Description - Pseudo Random Data Pool

* **Descripción**: El objetivo es cambiar el título y la descripción general de ghost. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 78:

* **Id**: 078 - Settings - Set General Title and Description - A-priori Data Pool

* **Descripción**: El objetivo es cambiar el título y la descripción general de ghost. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 79:

* **Id**: 079 - Settings - Set General Language - Random Data

* **Descripción**: La idea es cambiar el lenguaje general de todos los sitios o posts generados por ghost. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 80:

* **Id**: 080 - Settings - Set General Language - Pseudo Random Data Pool

* **Descripción**: La idea es cambiar el lenguaje general de todos los sitios o posts generados por ghost. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 81:

* **Id**: 081 - Settings - Set General Language - A-priori Data Pool

* **Descripción**: La idea es cambiar el lenguaje general de todos los sitios o posts generados por ghost. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 82:

* **Id**: 082 - Settings -Edit Meta Data - Random Data

* **Descripción**: Se busca cambiar los datos de Meta para esta instalación de ghost. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 83:

* **Id**: 083 - Settings - Edit Meta Data - Pseudo Random Data Pool

* **Descripción**: Se busca cambiar los datos de Meta para esta instalación de ghost. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 84:

* **Id**: 084 - Settings - Edit Meta Data - A-priori Data Pool

* **Descripción**: Se busca cambiar los datos de Meta para esta instalación de ghost. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 85:

* **Id**: 085 - Settings -Edit X Card Data - Random Data

* **Descripción**: Modifica los datos de la red social X para la instacia de ghost en ejecución. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 86:

* **Id**: 086 - Settings - Edit X Card Data - Pseudo Random Data Pool

* **Descripción**: Modifica los datos de la red social X para la instacia de ghost en ejecución. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 87:

* **Id**: 087 - Settings - Edit X Card Data - A-priori Data Pool

* **Descripción**: Modifica los datos de la red social X para la instacia de ghost en ejecución. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 88:

* **Id**: 088 - Settings -Edit Facebook Data - Random Data

* **Descripción**: Cambia la información de la cuenta de facebook asociada a esta instalación de ghost. Los inputs se resuelven utilizando datos aleatorios con faker js.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 89:

* **Id**: 089 - Settings - Edit Facebook Data - Pseudo Random Data Pool

* **Descripción**: Cambia la información de la cuenta de facebook asociada a esta instalación de ghost. Los inputs se resuelven utilizando un pool de datos pseudo-aleatorio dinámico con mockaroo schemas.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 90:

* **Id**: 090 - Settings - Edit Facebook Data - A-priori Data Pool

* **Descripción**: Cambia la información de la cuenta de facebook asociada a esta instalación de ghost. Los inputs se resuelven utilizando un pool de datos a-priori generado por mockaroo.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 91:

* **Id**: 091 - Create Member - Random Data

* **Descripción**: Crea un member ingresando su nombre, correo, label y nota. El objetivo es poder ver el member recién creado en el listado de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 92:

* **Id**: 092 - Create Member - Pseudo Random Data Pool

* **Descripción**: Crea un member ingresando su nombre, correo, label y nota. El objetivo es poder ver el member recién creado en el listado de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 93:

* **Id**: 093 - Create Member - A-priori Data Pool

* **Descripción**: Crea un member ingresando su nombre, correo, label y nota. El objetivo es poder ver el member recién creado en el listado de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 94:

* **Id**: 094 - Create Member With Empty Email - Random Data

* **Descripción**: Intenta crear un miembro sin un valor para el correo electrónico. Debería mostrarse un error indicando que el correo es obligatorio y no debería aparecer un nuevo miembro con el nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 95:

* **Id**: 095 - Create Member With Empty Email - Pseudo Random Data Pool

* **Descripción**: Intenta crear un miembro sin un valor para el correo electrónico. Debería mostrarse un error indicando que el correo es obligatorio y no debería aparecer un nuevo miembro con el nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 96:

* **Id**: 096 - Create Member With Empty Email - A-priori Data Pool

* **Descripción**: Intenta crear un miembro sin un valor para el correo electrónico. Debería mostrarse un error indicando que el correo es obligatorio y no debería aparecer un nuevo miembro con el nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 97:

* **Id**: 097 - Create Member With Invalid Email - Random Data

* **Descripción**: Intenta crear un miembro utilizando un correo no válido. Debería mostrarse un error indicando que el correo es incorrecto y no debería aparecer un nuevo miembro con el correo inválido en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 98:

* **Id**: 098 - Create Member With Invalid Email - Pseudo Random Data Pool

* **Descripción**: Intenta crear un miembro utilizando un correo no válido. Debería mostrarse un error indicando que el correo es incorrecto y no debería aparecer un nuevo miembro con el correo inválido en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 99:

* **Id**: 099 - Create Member With Invalid Email - A-priori Data Pool

* **Descripción**: Intenta crear un miembro utilizando un correo no válido. Debería mostrarse un error indicando que el correo es incorrecto y no debería aparecer un nuevo miembro con el correo inválido en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 100:

* **Id**: 100 - Create Member With Note Longer Than 500 Characters - Random Data

* **Descripción**: Intenta crear un miembro utilizando una nota con una longitud aleatoria superior a 500. Debería mostrarse un error indicando que la longitud de la nota no está dentro de los parámetros esperados y no debería aparecer un nuevo miembro con el correo y nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members 


### Escenario Prueba 101:

* **Id**: 101 - Create Member With Note Longer Than 500 Characters - Pseudo Random Data Pool

* **Descripción**: Intenta crear un miembro utilizando una nota con una longitud aleatoria superior a 500. Debería mostrarse un error indicando que la longitud de la nota no está dentro de los parámetros esperados y no debería aparecer un nuevo miembro con el correo y nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 102:

* **Id**: 102 - Create Member With Note Longer Than 500 Characters - A-priori Data Pool

* **Descripción**: Intenta crear un miembro utilizando una nota con una longitud aleatoria superior a 500. Debería mostrarse un error indicando que la longitud de la nota no está dentro de los parámetros esperados y no debería aparecer un nuevo miembro con el correo y nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 103:

* **Id**: 103 - Create Member With Name Longer Than 191 Characters - Random Data

* **Descripción**: Intenta crear un miembro utilizando un nombre con una longitud aleatoria superior a 191. Debería mostrarse un error indicando que la longitud del nombre no está dentro de los parámetros esperados y no debería aparecer un nuevo miembro con el correo y nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 104:

* **Id**: 104 - Create Member With Name Longer Than 191 Characters - Pseudo Random Data Pool

* **Descripción**: Intenta crear un miembro utilizando un nombre con una longitud aleatoria superior a 191. Debería mostrarse un error indicando que la longitud del nombre no está dentro de los parámetros esperados y no debería aparecer un nuevo miembro con el correo y nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 105:

* **Id**: 105 - Create Member With Name Longer Than 191 Characters - A-priori Data Pool

* **Descripción**: Intenta crear un miembro utilizando un nombre con una longitud aleatoria superior a 191. Debería mostrarse un error indicando que la longitud del nombre no está dentro de los parámetros esperados y no debería aparecer un nuevo miembro con el correo y nombre ingresado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 106:

* **Id**: 106 - Edit Member - Random Data

* **Descripción**: Edita un member actualizando su nombre, correo, label y nota. Los cambios deben verse reflejados en el listado de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 107:

* **Id**: 107 - Edit Member - Pseudo Random Data Pool

* **Descripción**: Edita un member actualizando su nombre, correo, label y nota. Los cambios deben verse reflejados en el listado de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 108:

* **Id**: 108 - Edit Member - A-priori Data Pool

* **Descripción**: Edita un member actualizando su nombre, correo, label y nota. Los cambios deben verse reflejados en el listado de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 109:

* **Id**: 109 - Edit Member With Empty Email - Random Data

* **Descripción**: Crea un member y luego lo intenta editar sin pasar un valor para el correo electrónico. Debería mostrarse un error indicando que el correo es obligatorio y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 110:

* **Id**: 110 - Edit Member With Empty Email - Pseudo Random Data Pool

* **Descripción**: Crea un member y luego lo intenta editar sin pasar un valor para el correo electrónico. Debería mostrarse un error indicando que el correo es obligatorio y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 111:

* **Id**: 111 - Edit Member With Empty Email - A-priori Data Pool

* **Descripción**: Crea un member y luego lo intenta editar sin pasar un valor para el correo electrónico. Debería mostrarse un error indicando que el correo es obligatorio y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 112:

* **Id**: 112 - Edit Member With Invalid Email - Random Data

* **Descripción**: Crea un member y luego lo intenta editar utilizando un correo no válido. Debería mostrarse un error indicando que el correo es incorrecto y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 113:

* **Id**: 113 - Edit Member With Invalid Email - Pseudo Random Data Pool

* **Descripción**: Crea un member y luego lo intenta editar utilizando un correo no válido. Debería mostrarse un error indicando que el correo es incorrecto y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 114:

* **Id**: 114 - Edit Member With Invalid Email - A-priori Data Pool

* **Descripción**: Crea un member y luego lo intenta editar utilizando un correo no válido. Debería mostrarse un error indicando que el correo es incorrecto y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 115:

* **Id**: 115 - Edit Member With Note Longer Than 500 Characters - Random Data

* **Descripción**: Crea un member y luego lo intenta editar utilizando una nota con una longitud aleatoria superior a 500. Debería mostrarse un error indicando que la longitud de la nota no está dentro de los parámetros esperados y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 116:

* **Id**: 116 - Edit Member With Note Longer Than 500 Characters - Pseudo Random Data Pool

* **Descripción**: Crea un member y luego lo intenta editar utilizando una nota con una longitud aleatoria superior a 500. Debería mostrarse un error indicando que la longitud de la nota no está dentro de los parámetros esperados y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 117:

* **Id**: 117 - Edit Member With Note Longer Than 500 Characters - A-priori Data Pool

* **Descripción**: Crea un member y luego lo intenta editar utilizando una nota con una longitud aleatoria superior a 500. Debería mostrarse un error indicando que la longitud de la nota no está dentro de los parámetros esperados y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 118:

* **Id**: 118 - Edit Member With Name Longer Than 191 Characters - Random Data

* **Descripción**: Crea un member y luego lo intenta editar utilizando un nombre con una longitud aleatoria superior a 191. Debería mostrarse un error indicando que la longitud del nombre no está dentro de los parámetros esperados y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 119:

* **Id**: 119 - Edit Member With Name Longer Than 191 Characters - Pseudo Random Data Pool

* **Descripción**: Crea un member y luego lo intenta editar utilizando un nombre con una longitud aleatoria superior a 191. Debería mostrarse un error indicando que la longitud del nombre no está dentro de los parámetros esperados y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

### Escenario Prueba 120:

* **Id**: 120 - Edit Member With Name Longer Than 191 Characters - A-priori Data Pool

* **Descripción**: Crea un member y luego lo intenta editar utilizando un nombre con una longitud aleatoria superior a 191. Debería mostrarse un error indicando que la longitud del nombre no está dentro de los parámetros esperados y no debería aparecer el member editado en la lista de members.

* **Funcionalidad asociada**: Members 

## Playwright

Hemos optado por utilizar exclusivamente Playwright como herramienta de automatización debido a su flexibilidad y capacidad para manejar las funcionalidades específicas de cada componente del código que deseamos probar. En comparación con Kraken, Playwright nos ofrece una mayor libertad para implementar escenarios de prueba más detallados y personalizados. Además, la adopción del patrón Page Object facilita significativamente la gestión del código, mejorando su escalabilidad y manteniendo una estructura clara y reutilizable en nuestras pruebas automatizadas.

Playwright lo destacamos por su compatibilidad con múltiples navegadores y su capacidad para ejecutar pruebas de manera confiable, lo que lo convierte en una herramienta ideal. Su soporte para la creación de pruebas y su amplia documentación también contribuyen a reducir la curva de aprendizaje y permiten un desarrollo más ágil del framework de pruebas. Estas características nos brindan no solo una mayor robustez en la automatización, sino también la posibilidad de integrar de forma eficiente las pruebas en nuestro flujo de desarrollo continuo (CI/CD).



## Issues

Se reportan, en el sistema de registro de incidencias, por lo menos 10 defectos por manejo de datos inválidos. [20 puntos]

* Issue 1: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/51
* Issue 2: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/52
* Issue 3: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/58
* Issue 4: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/59
* Issue 5: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/60
* Issue 6: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/61
* Issue 7: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/62
* Issue 8: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/63
* Issue 9: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/69
* Issue 10: https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/70