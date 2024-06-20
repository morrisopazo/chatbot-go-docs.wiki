# Personalización de Imágenes:

### Imágenes por Defecto

ChatBot GO se instala con un conjunto de imágenes predeterminadas que pertenecen a [MorrisOpazo.com](MorrisOpazo.com). Estas imágenes están contenidas en un archivo comprimido denominado [web-media-custom.zip](https://mo-chat-go-artifacts-905418032146.s3.amazonaws.com/web-media-custom/web-media-custom.zip). Este archivo sirve como referencia para conocer el tamaño, nombre, resolución y extensión de las imágenes.

#### Pasos para Personalizar las Imágenes

1. **Descarga del Archivo**: Descargue el archivo comprimido [web-media-custom.zip](https://mo-chat-go-artifacts-905418032146.s3.amazonaws.com/web-media-custom/web-media-custom.zip) desde la fuente proporcionada.
2. **Descompresión del Archivo**: Descomprima el archivo en su equipo local para acceder a las imágenes de referencia.
3. **Reemplazo de Imágenes**: Sustituya las imágenes predeterminadas con las de su propia marca, asegurándose de mantener el mismo nombre, resolución y extensión de los archivos originales.

### Subida de Imágenes Personalizadas

Una vez que las imágenes hayan sido personalizadas, deberán subirse a un bucket de AWS S3 específico del cliente, siguiendo estos pasos:

1. **Nombre del Bucket**: El bucket se llama `chatbot-web-custom-{ID_CUENTA}`, donde `{ID_CUENTA}` es el identificador único de su cuenta.
2. **Estructura del Bucket**: Los archivos personalizados deben ubicarse en una de las siguientes estructuras dentro del bucket:
   - `chatbot-web-custom-{ID_CUENTA}/`
   - `chatbot-web-custom-{ID_CUENTA}/static/media/`

#### Nota Importante

Es crucial que todos los archivos mantengan el nombre, resolución y extensión originales para asegurar una integración sin problemas con la aplicación ChatBot GO.

### Titulo de la aplicación 

### Colores y fonts