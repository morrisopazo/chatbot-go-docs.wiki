## Características de ChatBot

### Tipos de Usuario

**Guest (Invitado)**
- No requiere credenciales para interactuar.
- No guarda el historial de las conversaciones.
- El contenido de las respuestas es equivalente al de un usuario registrado.

**Usuario**
- Acceso mediante credenciales.
- Conserva el historial de las conversaciones.

**Admin (Administrador)**
- Usuario con privilegios adicionales.
- Capacidad de cargar y borrar archivos que alimentan el modelo de la aplicación.
- Administra los nombres y credenciales de usuarios normales.
Para mas detalle vea el Apartado [Administración de Usuarios](https://github.com/morrisopazo/chatbot-go-docs/wiki/5-Administraci%C3%B3n-de-usuarios).  

### Modelo y Datos
- El modelo se alimenta exclusivamente de los documentos proporcionados a través de la interfaz de administrador.
- La interfaz de usuario es similar a la de ChatGPT.com, ofreciendo una experiencia familiar en cuanto al manejo. Sin embargo, las interacciones de preguntas y respuestas se limitan al contenido cargado y no pueden compararse con la funcionalidad de ChatGPT.com.
- La aplicación no está conectada a internet y no utiliza modelos genéricos, por lo cual no puede responder preguntas fuera del alcance de los documentos cargados, como "¿qué día es hoy?".

### Respuestas y Contenido
- Todas las respuestas generadas por la aplicación están limitadas al contenido de los documentos proporcionados.

### Proceso de Documentos
- La aplicación soporta exclusivamente documentos PDF que contengan texto.
- Las imágenes incrustadas en los PDF, incluso si contienen texto, no son procesadas.
- Los PDF que son escaneos de imágenes no son procesados.
- El tiempo de procesamiento varía según la cantidad de texto contenido.
- En teoría, no hay límite de carga de documentos, pero esto impactará en los costos asociados al uso de almacenamiento y CPU en los servicios de AWS.
- En caso de procesar un documento incorrecto que pudiera generar respuestas no correspondientes, el contenido asociado se elimina junto con el documento.
Para mayor detalle vea [ Administración de documentos](https://github.com/morrisopazo/chatbot-go-docs/wiki/6-Administraci%C3%B3n-de-documentos). 


### Rendimiento y Personalización
- La velocidad de respuesta depende de varios factores y actualmente no es posible personalizar la ralentización de las respuestas.

### Logos y Marca
- Los logos del cliente deben cumplir con especificaciones en cuanto a nombre de archivos, extensión, calidad, tamaño y resolución, como se detalla en el apartado [Customización de Marca](https://github.com/morrisopazo/chatbot-go-docs/wiki/4-Customizaci%C3%B3n-de-marca). 

### Funcionalidades Adicionales
- El soporte lingüístico está limitado al español. Para soporte en múltiples idiomas, se requiere una versión personalizada de la aplicación.
- Cualquier funcionalidad no contemplada en este documento, como el cambio de posición o tamaño de los componentes de la interfaz, procesamiento de OCR, procesamiento de documentos que sean representaciones de imágenes, acceso a bases de datos y otras fuentes de datos, será considerada un proyecto y contrato aparte de esta aplicación. Estas personalizaciones no están incluidas en este producto.
- Actualmente, esta es la única interfaz y aplicación disponible. En el futuro, se contempla una solución como widget para integrar en aplicaciones legacy o servicios tipo API Rest, pero actualmente no están disponibles.

Esta estructura asegura una aplicación robusta y específica para el manejo de información contenida en documentos, garantizando una experiencia de usuario controlada y enfocada en los datos proporcionados.