# Introducción

A continuación se describen los resultados obtenidos de la semana 6 separados por:
1. Listado de funcionalidades: Cada funcionalidad debe tener, como mínimo, una descripción.
2. Escenarios seleccionados para pruebas: Cada escenario debe tener, por lo menos, un identificador único, una descripción, y la funcionalidad asociada.
3. Resumen de pros y contras de cada herramienta.
4. Issues
5. Enlace video
6. Enlace estrategia de pruebas modificada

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


## Escenarios de pruebas - Kraken y Playwright

En la wiki del repositorio se detallan los 10 escenarios, y las funcionalidades asociadas, que se incluyen en las pruebas de esta semana. Se debe especificar los escenarios en cada herramienta (Kraken, y la herramienta de su elección). [5 puntos]

### Escenario Prueba 1:

* **Id**: 002 - Create Post

* **Descripción**: Crear un post incluyendo el título y el contenido. El post será publicado y se podrá ver en la lista de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 2:

* **Id**: 005 - Delete Post

* **Descripción**: Eliminar un post existente. Al ser eliminado, este ya no puede aparecer en la lista de posts.

* **Funcionalidad asociada**: Post

### Escenario Prueba 3:

* **Id**: 006 - Create Page
* **Descripción**: Crea una página ingresando su título y descripción. El objetivo es **Crear** la página y verificar su correcta creación mediante un mensaje de pop-up.
* **Funcionalidad asociada**: Page


### Escenario Prueba 4:


* **Id**: 010 - Delete Page
* **Descripción**: Elimina una página. El objetivo es **Eliminar** la página y confirmar que ya no aparece en el listado de páginas.
* **Funcionalidad asociada**: Page

### Escenario Prueba 5:

* **Id**: 011 - Create Member

* **Descripción**: Crea un member ingresando su nombre y correo. El objetivo es poder ver el member recién creado en el listado de members.

* **Funcionalidad asociada**: Members

### Escenario Prueba 6:


* **Id**: 016 - Create Tag

* **Descripción**: Crear un tag ingresando el tag name, tag description y tag slug. La idea es ver que el nuevo Tag se encuentra en la lista de Tags.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 7:

* **Id**: 017 - Edit Tag

* **Descripción**: Editar un tag actualizando el tag name, tag description y tag slug. La idea es ver que la nueva informacion del Tag se encuentre en la lista de Tags.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 8:

* **Id**: 018 - Delete Tag

* **Descripción**: La idea es eliminar uno de los tags existentes y verificar que ya no aparezca en la lista de Tags.

* **Funcionalidad asociada**: Tags

### Escenario Prueba 9:

* **Id**: 019 - Settings - set title and description

* **Descripción**: En la configuración de settings generales, se busca cambiar el título y la descripción general de ghost. Para confirmar los cambios, simplemente revisamos que la actualización se haya efectuado correctamente.

* **Funcionalidad asociada**: Settings

### Escenario Prueba 10:

* **Id**: 020 - Settings - set site timezone

* **Descripción**: En la configuración de settings generales, se busca cambiar timezone general de ghost. Para confirmar los cambios, simplemente revisamos que la actualización se haya efectuado correctamente.

* **Funcionalidad asociada**: Settings

## Issues

Se reportan por lo menos 5 diferencias visuales en el sistema de registro de incidencia del grupo, siguiendo el formato establecido por el grupo. [5 puntos]

Issue 1: [Issue_1_pruebas_regresion_visual](https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/35)

Issue 2: [Issue_2_pruebas_regresion_visual](https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/36)

Issue 3: [Issue_3_pruebas_regresion_visual](https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/37)

Issue 4: [Issue_4_pruebas_regresion_visual](https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/38)

Issue 5: [Issue_5_pruebas_regresion_visual](https://github.com/AnDevRmrz/pruebas-automatizadas-software/issues/39)

## Herramientas

En la wiki del repo se describen los pros y contras de las dos herramientas utilizadas para las pruebas de regresión visual. Los pros/contras deben ser coherentes con las características de las herramientas. [10 puntos]
### Resemble.js

Pros:

- Flexibilidad en la configuración de tolerancia: Permite ajustar los parámetros para identificar cambios mínimos entre imágenes, lo cual es útil para ignorar diferencias irrelevantes.
- Compatibilidad con múltiples formatos: Soporta diversos formatos de imagen, como PNG y JPEG, facilitando su integración en diferentes entornos.
- Análisis detallado de diferencias: Genera mapas de diferencias visualmente interpretables, destacando áreas específicas que han cambiado.

Contras:

- Limitaciones en análisis de precisión: No es ideal para detectar diferencias extremadamente pequeñas en imágenes de alta resolución.
- Documentación limitada: Comparada con otras herramientas, la documentación es básica y podría requerir investigación adicional para implementar configuraciones avanzadas.
- Escalabilidad limitada: Puede ser ineficiente al comparar un gran número de imágenes o en escenarios de integración continua con alta carga.


### PixelMatch

Pros:
- Alta precisión: Diseñado para comparaciones pixel a pixel, ideal para detectar diferencias mínimas entre imágenes.
- Compatible con flujos de trabajo modernos: Funciona bien en integraciones con frameworks de frontend y herramientas de testing como Puppeteer o Cypress.
- Configuración sencilla: Es fácil de implementar y utilizar, especialmente en proyectos donde ya se maneja Canvas o imágenes como parte del flujo de trabajo.

Contras:

- Limitación en visualización: Aunque detecta diferencias pixel a pixel, su salida visual es menos descriptiva que la de Resemble.js.
- Menos personalización: No tiene tantas opciones configurables para tolerancia u otros ajustes como Resemble.js.
- No destaca áreas específicas: A diferencia de Resemble.js, no identifica de forma nativa regiones específicas del cambio, sino que se basa en la comparación de píxeles global.


## Enlace video

En la wiki del repo se encuentra el enlace al video de explicación de procedimiento realizado en la semana para habilitar la toma de capturas de pantalla, las decisiones tomadas respecto a la construcción del reporte y una breve explicación de los resultados obtenidos en la semana. El video debe estar alojado en algún gestor de contenido (OneDrive, Youtube, etc), debe ser público o debe permitir el acceso a cuentas de la Universidad de Los Andes. [10 puntos]

## Estrategia de pruebas actualizada

En la wiki del repo se encuentran los enlaces a las estrategias de prueba actualizadas para incluir pruebas de regresión visual. Cada estrategia es coherentes con el presupuesto y las decisiones están bien soportados con datos adicionales que deben estar descritos o referenciados en la plantilla de la estrategia. Las estrategias deben estar alojadas en algún gestor de contenido (OneDrive, Google Drive, etc.), debe ser público o debe permitir el acceso a cuentas de la Universidad de Los Andes. [10 puntos]

Link Repo: [semana_6_estrategias_pruebas_actualizadas](https://drive.google.com/drive/folders/1vs9MlCeGFBjfbLoyDa4MKh1lgBmySf-9?usp=sharing)

