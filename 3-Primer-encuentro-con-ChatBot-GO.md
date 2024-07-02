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