## Disponibilidad de Recursos AWS
Asegúrese de que hay disponibilidad suficiente de los recursos necesarios en la región donde se va a desplegar ChatBot Go! Esto incluye:
- Disponibilidad de *VPCs*
- Disponibilidad de *EIPs addresses*
- Disponibilidad de *buckets S3*

## Acceso a la Cuenta del Cliente
Para llevar a cabo el proceso de despliegue de ChatBot Go, es indispensable contar con acceso a la cuenta del cliente. Este acceso puede gestionarse de las siguientes maneras:

1. **Cuenta SSO (recomendado)**: Utilizando un sistema de Single Sign-On con acceso desde el AWS Portal asociado a una cuenta.
2. **Usuario IAM con Acceso a Consola**: Creando un usuario IAM con acceso a la consola.

Es esencial que este acceso esté garantizado con suficiente antelación al proceso de despliegue. Se recomienda que las cuentas de [Fabian Aguero](faguero@morrisopazo.com) y [Paolo Falcon](pfalcon@morrisopazo.com) sean consideradas para este propósito, es importante coordinar con el equipo técnico previamente para determinar a quién se otorgarán las credenciales.  

### Adquisición de Dominio
Es requisito que el dominio/subdominio donde se alojará la web app de Chatbot Go! sea gestionado desde la consola AWS. Para esto es necesario que el cliente cuente con dominios ya adquiridos en la consola, o por lo contrario, compre uno nuevo exclusivamente para esta solución desde el servicio [AWS Route 53](https://us-east-1.console.aws.amazon.com/route53/v2/home?region=us-east-1#Home).  

Este proceso puede realizarse de manera independiente o con nuestra asistencia, en caso de requerir nuestra ayuda, se necesitarán los datos del comprador con antelación, según se muestra en la imagen adjunta. Además, la dirección de correo electrónico proporcionada debe pertenecer a una persona involucrada en el proceso, ya que será necesario confirmar la compra del dominio mediante un correo electrónico que incluirá un enlace de verificación.
<p align="center">
  <img src="https://github.com/morrisopazo/chatbot-go-docs/assets/8976036/74bedf9a-c60e-4ddc-b834-c7180d8b0f99" />
</p>

> ### Importante
> - Morris & Opazo se encarga únicamente de gestionar la compra del dominio, facilitando el proceso. Sin embargo, no contaremos con acceso a los datos de pago del cliente.
> - La compra de dominio desde Route 53 no se puede efectuar con créditos de la cuenta de AWS, solo se aceptan los medios de pago asociados a la cuenta.

## Actividad en Cuentas de AWS Nuevas

Para cuentas de AWS nuevas, es necesario generar alguna actividad que demuestre que la cuenta está activa antes de proceder con la compra de dominios. Para esto, será necesario mantener activa una instancia **t2.small** el suficiente tiempo para generar un gasto mínimo en la cuenta (apróx. 15 min). Si se requiere asistencia para este proceso, nuestro equipo está disponible para ayudar. 

Si se requiere asistencia para este proceso, nuestro equipo está disponible para ayudar.

