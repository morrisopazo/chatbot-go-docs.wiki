# Documentación del CSS de ChatBot GO!
## Personalización de Estilos
El widget ChatBot GO! viene con un archivo CSS predeterminado que define la apariencia básica del componente. Los usuarios pueden personalizar los estilos agregando sus propias reglas CSS en sus proyectos, que se aplicarán sobre los estilos predeterminados del widget para adaptar la apariencia según sus necesidades.

A continuación se presenta el CSS predeterminado del widget con comentarios explicativos sobre cada sección y propiedad. Esto servirá como referencia para realizar ajustes específicos en tu propio CSS:
```css
@keyframes pulse {
    /* Animación de pulso para el ícono del chat en estado colapsado */
    0% {
        transform: scale(1);
        box-shadow: 0 0 0 0 rgba(22, 215, 88, 0.7);
    }
    70% {
        transform: scale(1.1);
        box-shadow: 0 0 10px 10px rgba(22, 215, 88, 0);
    }
    100% {
        transform: scale(1);
        box-shadow: 0 0 0 0 rgba(22, 215, 88, 0);
    }
}

:host(:not([collapsed])) {
    /* Estilos del widget expandido */
    display: block;
    border-radius: 8px;
    background-color: transparent;
    width: 300px;
    height: 400px;
    overflow: hidden;
    position: fixed;
    bottom: 16px;
    right: 16px;
    transition: all 0.5s ease-in-out; /* Transición suave */
}

:host([collapsed]) {
    /* Estilos del widget colapsado */
    height: 100px;
    background-color: transparent;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s ease;
    flex-direction: row;
    width: auto;
    bottom: 16px;
    right: 16px;
}

:host([collapsed]) .chat-header {
    /* Cabecera en estado colapsado */
    width: 70px;
    height: 70px;
    padding: 10px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(3deg, rgba(0,112,38,1) 0%, rgba(0,138,47,1) 47%, rgba(23,217,88,1) 100%);
    white-space: nowrap;
    animation: pulse 2s infinite;
}

:host([collapsed]) .chat-header img {
    /* Icono del chatbot en modo colapsado */
    width: 45px;
    height: 45px;
    padding: 10px;
}

:host([collapsed]) .welcome-bubble {
    /* Burbuja de bienvenida al colapsar */
    background-color: #007bff;
    color: white;
    padding: 10px;
    border-radius: 20px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    font-size: 14px;
    animation: fadein 0.5s, fadeout 0.5s 4.5s;
    flex: 1;
}

@keyframes fadein {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes fadeout {
    from { opacity: 1; }
    to { opacity: 0; }
}

.chat-header {
    /* Cabecera del chat en modo expandido */
    padding: 8px;
    background: linear-gradient(3deg, rgba(0,112,38,1) 0%, rgb(7, 167, 60) 47%, rgba(23,217,88,1) 100%);
    color: #ffffff;
    font-weight: bold;
    border-radius: 8px 8px 0 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
}

.chat-header span {
    flex-grow: 1;
    padding-left: 10px;
}

.messages {
    /* Área de mensajes */
    flex: 1;
    overflow-y: auto;
    padding: 24px;
    font-size: 14px;
    background-color: #ffffff;
    border-left: 1px solid #f4f2f2;
    border-right: 1px solid #f4f2f2;
}

.user-message {
    /* Estilo de los mensajes del usuario */
    background-color: #D4F1DE;
    padding: 10px;
    border-radius: 10px;
    max-width: 80%;
    align-self: flex-end;
}

.bot-message {
    /* Estilo de los mensajes del bot */
    background-color: #E5E5EA;
    padding: 10px;
    border-radius: 10px;
    max-width: 80%;
    align-self: flex-start;
}

.input-area {
    /* Área de entrada de texto */
    display: flex;
    padding: 8px;
    background-color: #ffffff;
    border: 1px solid #f4f2f2;
}

input:focus {
    /* Estilo del campo de entrada al recibir foco */
    border-color: #16D758;
    box-shadow: 0 0 5px rgba(22, 215, 88, 0.5);
}

button {
    /* Botón de enviar */
    padding: 8px 16px;
    border: none;
    background-color: #05ac3c;
    color: #fff;
    border-radius: 4px;
    cursor: pointer;
}
```
## Instrucciones de Personalización
Para modificar el estilo del widget, los usuarios pueden agregar un archivo CSS propio en su proyecto y redefinir las clases o selectores deseados. Los estilos en el archivo CSS personalizado sobrescribirán las reglas predeterminadas del widget debido a la cascada de CSS.
A continuación se presenta un ejemplo de personalización en CSS para el widget ChatBot GO!. Este CSS se puede agregar a su propio archivo `index.html` para ajustar la apariencia del chatbot:

### Ejemplo de Personalización del CSS
```css
/* Personalizar la apariencia del contenedor cuando el chat está expandido */
chat-bot:not([collapsed]) {
    background-color: #f9f9f9;
    border: 2px solid #e0e0e0;
    border-radius: 12px;
}

/* Cambiar el estilo de la cabecera en modo expandido */
chat-bot .chat-header {
    background: linear-gradient(45deg, #ff6f61, #ff9966);
    color: #fff;
    font-size: 16px;
    border-radius: 12px 12px 0 0;
}

/* Modificar el mensaje de bienvenida */
chat-bot .welcome-bubble {
    background-color: #ffcc00;
    color: #333;
    font-weight: bold;
}

/* Cambiar el estilo de los mensajes del usuario */
chat-bot .user-message {
    background-color: #ffe5d4;
    color: #333;
    font-size: 15px;
    border-radius: 15px 15px 0 15px;
}

/* Cambiar el estilo de los mensajes del bot */
chat-bot .bot-message {
    background-color: #e0f7fa;
    color: #00796b;
    font-size: 15px;
    border-radius: 15px 15px 15px 0;
}

/* Personalizar el área de entrada de texto */
chat-bot .input-area {
    background-color: #f1f1f1;
    border-top: 2px solid #e0e0e0;
}

/* Cambiar el estilo del botón de enviar */
chat-bot button {
    background-color: #ff6f61;
    color: #fff;
    font-weight: bold;
    border-radius: 8px;
    padding: 10px 20px;
}

```
### Explicación de Personalización
* **Contenedor Expandido:** Cambia el color de fondo y el borde del widget cuando está expandido.
* **Cabecera:** Ajusta el fondo de la cabecera con un degradado, cambia el color del texto y aumenta el tamaño de la fuente.
* **Mensaje de Bienvenida:** Cambia el color de fondo y el texto para que sea más llamativo.
* **Mensajes de Usuario y Bot:** Aplica colores personalizados y redondea los bordes para darle un estilo más suave.
* **Área de Entrada:** Cambia el fondo y agrega un borde en la parte superior para separar el área de entrada de los mensajes.
* **Botón de Enviar:** Personaliza el color de fondo y texto del botón de enviar, dándole un estilo más destacado.
Este ejemplo muestra cómo puedes modificar varios aspectos visuales del widget para adaptarlo a tus necesidades de diseño.