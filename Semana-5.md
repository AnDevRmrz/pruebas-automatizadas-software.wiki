# Introducción

A continuación se describen los resultados obtenidos de la semana 5 separados por:
1. Listado de funcionalidades: Cada funcionalidad debe tener, como mínimo, una descripción.
2. Escenarios seleccionados para pruebas: Cada escenario debe tener, por lo menos, un identificador único, una descripción, y la funcionalidad asociada.
3. Resumen de pros y contras de cada herramienta.


## Funcionalidades

En la wiki del repositorio se detallan las 5 funcionalidades bajo pruebas con la información solicitada. [2 puntos] NOTA: si quieren definir más funcionalidades lo pueden hacer. El mínimo de funcionalides es 5.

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
En la wiki del repositorio se describen los 20 escenarios de pruebas con la información solicitada. [3 puntos]

### Escenario Prueba 1:

* **Id**: 001 - List Posts

* **Descripción**: Se listan todos los posts creados en la aplicación de ghost con la posibilidad de filtrarlos por el estado.

* **Funcionalidad asociada**: Post

### Escenario Prueba 2:

* **Id**: 002 - Create Post

* **Descripción**: Crear un post incluyendo el título y el contenido. El post será publicado y se podrá ver en la lista de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 3:

* **Id**: 003 - Analytic Post

* **Descripción**: En la lista de posts, podemos ir a la sección de analytics de un post en particular. La idea es revisar dichas métricas.

* **Funcionalidad asociada**: Post

### Escenario Prueba 4:

* **Id**: 004 - Edit Post

* **Descripción**: Editar la información de un post ingresando un nuevo título y una nueva descripción. La idea es poder ver reflejados esos cambios en la lista de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 5: 

* **Id**: 005 - Delete Post

* **Descripción**: Eliminar un post existente. Al ser eliminado, este ya no puede aparecer en la lista de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 6

* **Id**: 006 - Create Page
* **Descripción**: Crea una página ingresando su título y descripción. El objetivo es **Crear** la página y verificar su correcta creación mediante un mensaje de pop-up.
* **Funcionalidad asociada**: Page

### Escenario Prueba 7

* **Id**: 007 - Edit Page
* **Descripción**: Edita una página cambiando su título y descripción. El objetivo es **Editar** la página y ver los cambios reflejados en el listado de páginas.
* **Funcionalidad asociada**: Page

### Escenario Prueba 8

* **Id**: 008 - Preview Page
* **Descripción**: Permite ver una página ya creada tal como se vería desplegada en la nube. El objetivo es **Permitir** la visualización del título y la descripción de la página como la vería un usuario.
* **Funcionalidad asociada**: Page

### Escenario Prueba 9

* **Id**: 009 - Filter Page
* **Descripción**: Crea una página en modo draft y utiliza el filtro para confirmar que el único draft visible es el recientemente creado. El objetivo es **Filtrar** el listado para ver el título y el atributo draft en el filtro aplicado.
* **Funcionalidad asociada**: Page

### Escenario Prueba 10

* **Id**: 010 - Delete Page
* **Descripción**: Elimina una página. El objetivo es **Eliminar** la página y confirmar que ya no aparece en el listado de páginas.
* **Funcionalidad asociada**: Page


### Escenario Prueba 11:

* **Id**: 011 - Create Member

* **Descripción**: Crea un member ingresando su nombre y correo. El objetivo es poder ver el member recién creado en el listado de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 12:

* **Id**: 012 - Edit Member

* **Descripción**: Edita un member actualizando su nombre y correo. Los cambios deben verse reflejados en el listado de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 13:

* **Id**: 013 - Delete Member

* **Descripción**: Elimina un miembro. Después de ser eliminado, no se debe ver en el listado de miembros.

* **Funcionalidad asociada**: Members

### Escenario Prueba 14:

* **Id**: 014 - Create Member with Invalid Email

* **Descripción**: Intenta crear un miembro utilizando un correo no válido. Debería mostrarse un error indicando que el correo es incorrecto y no debería aparecer un nuevo miembro con el correo inválido en la lista de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 15:

* **Id**: 015 - Filter Member

* **Descripción**: Filtra los miembros que se muestran en la lista de members usando un nombre.

* **Funcionalidad asociada**: Members

### Escenario Prueba 16

* **Id**: 016 - Create Tag

* **Descripción**: Crear un tag ingresando el tag name, tag description y tag slug. La idea es ver que el nuevo Tag se encuentra en la lista de Tags.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 17

* **Id**: 017 - Edit Tag

* **Descripción**: Editar un tag actualizando el tag name, tag description y tag slug. La idea es ver que la nueva informacion del Tag se encuentre en la lista de Tags.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 18:

* **Id**: 018 - Delete Tag

* **Descripción**: La idea es eliminar uno de los tags existentes y verificar que ya no aparezca en la lista de Tags.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 19

* **Id**: 019 - Settings - set title and description

* **Descripción**: En la configuración de settings generales, se busca cambiar el título y la descripción general de ghost. Para confirmar los cambios, simplemente revisamos que la actualización se haya efectuado correctamente.

* **Funcionalidad asociada**: Settings


### Escenario Prueba 20

* **Id**: 020 - Settings - set site timezone

* **Descripción**: En la configuración de settings generales, se busca cambiar timezone general de ghost. Para confirmar los cambios, simplemente revisamos que la actualización se haya efectuado correctamente.

* **Funcionalidad asociada**: Settings

## Herramientas

En la wiki del repo se describen los pros y contras de las dos herramientas utilizadas. Estos deben ser coherentes con las características de las herramientas. [15 puntos]

### Playwright

Pros: 

- La documentación de playwright es muy clara. Nos ayudó bastante para automatizar todos los escenarios.
- Es multiplataforma. Funciona sin problemas en windows, linux y mac.
- Su implementación es adaptable por lo que hay varias formas de lograr un proyecto de automatización.
- Es un framework más estable. Tiene una comunidad enorme que lo soporta.

Contras:

- El manejo de eventos asíncronos por cada acción dentro del DOM puede llegar a ser algo confuso o complicado de manejar.


### Kraken

Pros:

- La definición de escenarios de prueba utilizando Gherkins es muy intuitiva.
- Los steps a definir asociados a los escenarios de prueba también son fáciles de conectar.
- Para las personas que no son tan técnicas, estas pruebas vienen siendo muy recomendadas ya que la definición de Gherkins ayuda a entender qué se quiere realizar con la automatización de pruebas.

Contras:

- Hay que instalar un componente llamado ADB, inluso si sólo se quiere automatizar un proyecto web.
- No hay documentación suficiente para apoyarse.
- No logramos unir varios escenarios de prueba definidos en un solo archivo **.feature**. Esto lo vemos como un contra porque coincidimos que tiene mas sentido reunir las pruebas dentro de un mismo archivo.
- No encontramos una forma estandarizada para ejecutar una prueba en particular. Todas se tienen que ejecutar secuencialmente.
- Se intentó ejecutar la automatización de las pruebas en sistemas windows pero simplemente no fuimos capaces de hacerlo funcionar. Al pasarlo a Linux, funcionó sin ningún problema.
