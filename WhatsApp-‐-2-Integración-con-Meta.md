> #### Importante
> - La siguiente documentación de la integración con Meta está estrictamente enfocada en cuentas de Facebook activas y con negocios **verificados**.
> - Si no cuenta con un perfil verificado y una app creada, siga los pasos de la guía de esta misma documentación [WhatsApp - 1 Verificación de Portfolio Comercial](https://github.com/morrisopazo/chatbot-go-docs/wiki/WhatsApp-%E2%80%90-1-Verificaci%C3%B3n-Portfolio-Meta)

# 1 Configuración Aplicación Developers Meta
1. Vuelve a la consola de administración de Go en [meta.developers/apps](https://developers.facebook.com/apps/)
2. Ahora ingresa en la configuración de WhatsApp, selecciona el portfolio comercial que creamos en la sección anterior.
3. Ahora seleccione la siguiente opción para abrir la ventana de gestión de API de WhatsApp.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f1308c96-cfb7-4ca9-a3ba-e3c5dc5f1f06" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/0825e7ca-ffc2-4e4f-9100-49ff3d3c9d01" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/10e64c6d-03cb-4f3e-aa5b-811918e6225b" />
</p>

# 2 Habilitar Número de WhatsApp
> #### Nota
> - Las siguientes instrucciones se enfocan en preparar un número de prueba. Esta no es la configuración definitiva para la puesta en productivo.

1. Dirigirse, en el mismo menú de **WhatsApp/Configuración**, agregar la suscripción a **messages** como se muestra a continuación.
2. Finalmente, debe agregar un número en la sección **Para**, con el fin de probar el servicio de mensajería de **WhatsApp** con este usuario.

<p align="center">
  <img src="https://github.com/user-attachments/assets/817ee89f-c252-4963-b729-e7cbd6c1aeaf" />
</p>

# 3 Datos para SecretsManager
