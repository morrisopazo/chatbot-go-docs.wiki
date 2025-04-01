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
<p align="center">
  <img src="https://github.com/user-attachments/assets/004b2302-d400-46b8-a918-d704e8839f5e" />
</p>

# 3 Datos para SecretsManager
1. Para completar la integración de Whatsapp con Meta necesitará configurar los siguientes datos:
    a. **APP_ID**: identificador de la aplicación
    b. **APP_SECRET**: clave secreta de la aplicación
    c. **META_TOKEN**: token de acceso de meta (permanente o temporal)
    d. **VERIFY_TOKEN**: token de verificación al inscribir un usuario
    e. **VERSION**: un flag para activar el bot en la cuenta, deberá introducir un número distinto.

2. Para obtener los datos **APP_ID** y **APP_SECRET**, diríjase a la siguiente pantalla, deberá ingresar su contraseña de Facebook para mostrar la clave secreta.

<p align="center">
  <img src="https://github.com/user-attachments/assets/41a4af52-c510-4159-a535-a17abe32f61e" />
</p>

3. Ahora diríjase a la pantalla de configuración de API, aquí presione el botón **Generar un Token** y siga los pasos indicados para hacerlo. Este valor nos servirá para el campo **META_TOKEN**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e62af66f-0f90-4407-ae05-32b6a1430e4b" />
</p>

4. Diríjase al servicio de **AWS/Secretsmanager** y actualice los valores almacenados en los secretos de **chat/integration-meta** como se muestra a continuación.
Observe que necesita modificar el parámetro **VERSION** para que la app detecte el cambio. También, el parámetro **VERIFY_TOKEN** debe ser generado por el usuario, un valor aleatorio basta, por ejemplo: *META_1234ASDFG*.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4f3db013-53bb-4b51-89e1-d3778a93749c" />
</p>

5. De ser necesario, haga un “Force Deployment” al servicio the integration-meta en ECS. Y espere hasta que el servicio esté operativo.
6. Finalmente diríjase a la pantalla Configuración de Webhook, introduzca aquí el VERIFY_TOKEN que creó y la url de meta de la siguiente forma: https://api.example-domain.com/meta/webhook.
7. Si por alguna razón esta verificación falla, revise que el servicio de Meta está activo en ECS y Healthy, de ser ese el caso, espere un momento y vuelva a intentarlo.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f90281ec-2548-4965-be0a-1217fba6700a" />
</p>

# 4 Puesta en Productivo
## 4.1 Registro de Números
Debe contar con un número de tu propiedad, con código de país /área y con acceso a llamadas y SMS.

> #### Importante
> El número que elegirá para usar no debe contar con una cuenta vinculada de WhatsApp o WhatsApp Business, deberá eliminar estas cuentas si desea configurar este número con los pasos siguientes.

> #### Importante
> El portfolio de la empresa debe ser un negocio verificado para evitar errores de registro de nuevos números.

## 4.2 Activar Nuevo Número

# 5 Token Permanente
