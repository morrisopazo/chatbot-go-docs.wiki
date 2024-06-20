### Acceso a la Cuenta del Cliente

Para llevar a cabo el proceso de despliegue de ChatBot GO, es indispensable contar con acceso a la cuenta del cliente. Este acceso puede gestionarse de las siguientes maneras:

1. **SSO con Claves de Acceso Temporales**: Utilizando un sistema de Single Sign-On con claves temporales.
2. **Usuario IAM con Claves de Acceso Generadas**: Creando un usuario IAM con las credenciales necesarias.

Es esencial que este acceso esté garantizado con suficiente antelación al proceso de despliegue. Se recomienda que las cuentas de [Fabian Aguero](faguero@morrisopazo.com) y [Paolo Falcon](pfalcon@morrisopazo.com) sean consideradas para este propósito. Es importante coordinar con el equipo técnico previamente para determinar a quién se otorgarán las credenciales. No es necesario enviar las credenciales por correo electrónico; simplemente deben estar operativas y tener los permisos adecuados. Los ingenieros encargados del despliegue conocerán las credenciales justo antes de iniciar el proceso
### Dominio Disponible

El cliente debe contar con un dominio o subdominio adecuado para alojar la aplicación, por ejemplo, [chatbot.minegocio.com](chatbot.minegocio.com). Si el cliente no dispone de un dominio, será necesario adquirirlo a través del servicio [AWS Route 53](https://us-east-1.console.aws.amazon.com/route53/v2/home?region=us-east-1#Home). Este proceso puede realizarse de manera independiente o con nuestra asistencia. En caso de requerir nuestra ayuda, se necesitarán los datos del comprador con antelación, según se muestra en la imagen adjunta.

Además, la dirección de correo electrónico proporcionada debe pertenecer a una persona involucrada en el proceso, ya que será necesario confirmar la compra del dominio mediante un correo electrónico que incluirá un enlace de verificación.


![formulario_dominio](https://github.com/morrisopazo/chatbot-go-docs/assets/8976036/74bedf9a-c60e-4ddc-b834-c7180d8b0f99) 

### Nota Importante

Morris Opazo se encarga únicamente de gestionar la compra del dominio, facilitando el proceso, pero no tiene acceso a los datos de pago del cliente. La compra se realiza en la cuenta de AWS del cliente y no se puede efectuar con créditos de la cuenta de AWS; solo se aceptan los medios de pago asociados a la cuenta.

### Actividad en Cuentas de AWS Nuevas

Para cuentas de AWS nuevas, es necesario generar alguna actividad que demuestre que la cuenta está activa antes de proceder con la compra de dominios o la generación de certificados. Se recomienda crear una máquina virtual en el servicio AWS EC2, manteniéndola activa el tiempo suficiente para generar un gasto mínimo en la cuenta de destino de ChatBot GO. Este paso es crucial para habilitar otras funcionalidades.

Si se requiere asistencia para este proceso, nuestro equipo está disponible para ayudar.

