# Personalización de Imágenes:

### Imágenes por Defecto:
ChatBot GO se instala con un conjunto de imágenes por defecto que pertenecen a MorrisOpazo.com. Existe un archivo comprimido llamado [web-media-custom.zip](https://mo-chat-go-artifacts-905418032146.s3.amazonaws.com/web-media-custom/web-media-custom.zip) que contiene estos archivos para que sirvan de referencia en cuanto a tamaño, nombre, resolución y extensión.
 Si desea cambiar estos archivos por los de su marca, deberá descargar el archivo comprimido, descomprimirlo y reemplazar los originales por los de su marca, siempre respetando el nombre, resolución y extensión.

### Subida de Imágenes Personalizadas:
 Una vez personalizados los archivos, deben subirse a un bucket de AWS S3 del cliente con el nombre _**chatbot-web-custom-{ID_CUENTA}**_, reemplazando los archivos del bucket por los propios. Estos archivos deben ubicarse en la estructura `chatbot-web-custom-{ID_CUENTA}/` o en `chatbot-web-custom-{ID_CUENTA}/static/media/` según corresponda.