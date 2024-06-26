## Características de ChatBot

### Tipos de Usuario

**Guest (Invitado)**
- No requiere credenciales para interactuar.
- No guarda el historial de las conversaciones.
- Puede interactuar con el bot de la misma forma que un usuario convencional, se consultarán los documentos cargados.

**Usuario**
- Acceso mediante credenciales.
- Conserva el historial de las conversaciones.

**Admin (Administrador)**
- Capacidad de cargar y borrar archivos que alimentan el modelo de la aplicación.
- Administración de credenciales de otros usuarios.
- Capacidad de configuración del módulo de WhatsApp.  
 
Para mas detalle vea el apartado [Administración de Usuarios](https://github.com/morrisopazo/chatbot-go-docs/wiki/5-Administraci%C3%B3n-de-usuarios).  

### Modelo Gen AI y Consideraciones
- El modelo se alimenta exclusivamente de los documentos proporcionados a través de la interfaz de administrador.
- La interfaz de usuario es similar a la de las opciones comerciales más populares, ofreciendo una experiencia familiar en cuanto al manejo.
- Las interacciones de preguntas y respuestas se limitan al contenido cargado, el modelo no cuenta con acceso a internet, por lo tanto una pregunta fuera del alcance de este como "¿qué día es hoy?" no podrá ser respondida.

### Procesamiento de Documentos
- La aplicación soporta exclusivamente documentos en formatos **.pdf .docx** y **.txt** con contenido en texto plano.
- Las imágenes incrustadas en los PDF, incluso si contienen texto, no son procesadas en la versión base de Chatbot GO!.
- Los documentos PDF que contengan páginas escaneadas serán interpretados como imágenes, y por lo tanto no serán procesados.
- El tiempo de procesamiento varía según el tamaño y complejidad del documento.
- En teoría, no hay límite de carga de documentos, pero esto impactará en los costos asociados al uso de almacenamiento y CPU en los servicios de AWS.
- Al eliminar un documento cargado, se borrarán tanto el archivo como demás referencias a él en distintas bases de datos que Chatbot GO! utiliza.  

Para mayor detalle vea [ Administración de documentos](https://github.com/morrisopazo/chatbot-go-docs/wiki/6-Administraci%C3%B3n-de-documentos). 

### Consideraciones Adicionales
- La velocidad de respuesta depende de varios factores y actualmente no es posible personalizar la ralentización o aceleración de estas.
- Los logos del cliente deben cumplir con especificaciones en cuanto a nombre de archivos, extensión, calidad, tamaño y resolución, como se detalla en el apartado [Customización de Marca](https://github.com/morrisopazo/chatbot-go-docs/wiki/4-Customizaci%C3%B3n-de-marca). 

### Funcionalidades Adicionales
- El soporte lingüístico está limitado al español. Para soporte en múltiples idiomas, se requiere una versión personalizada de la aplicación.
- Cualquier funcionalidad no contemplada en este documento, como el cambio de posición o tamaño de los componentes de la interfaz, procesamiento de OCR, procesamiento de documentos que sean representaciones de imágenes, acceso a bases de datos y otras fuentes de datos, será considerada un proyecto y contrato aparte de esta aplicación. Estas personalizaciones no están incluidas en este producto.
- Actualmente, esta es la única interfaz y aplicación disponible. En el futuro, se contempla una solución como widget para integrar en aplicaciones legacy o servicios tipo API Rest, pero actualmente no están disponibles.

### Funcionalidades Adicionales
- El soporte lingüístico está limitado al español. Para soporte en múltiples idiomas, se requiere una versión personalizada de la aplicación.
- Cualquier funcionalidad no contemplada en este documento, como el cambio de posición o tamaño de los componentes de la interfaz, procesamiento de OCR, procesamiento de documentos que sean representaciones de imágenes, acceso a bases de datos y otras fuentes de datos, será considerada un proyecto y contrato aparte de esta aplicación. Estas personalizaciones no están incluidas en este producto.
- Actualmente, esta es la única interfaz y aplicación disponible. En el futuro, se contempla una solución como widget para integrar en aplicaciones legacy o servicios tipo API Rest, pero actualmente no están disponibles.