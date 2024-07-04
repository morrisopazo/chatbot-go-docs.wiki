## Acceso a la Cuenta del Cliente
Para llevar a cabo el proceso de despliegue de ChatBot Go!, es indispensable contar con acceso a la cuenta del cliente. Este acceso puede gestionarse de las siguientes maneras:

1. **Cuenta SSO (recomendado)**: Utilizando un sistema de Single Sign-On con acceso desde el AWS Portal asociado a una cuenta.
2. **Usuario IAM con Acceso a Consola**: Creando un usuario IAM con acceso a la consola.

Es esencial que este acceso esté garantizado con suficiente antelación al proceso de despliegue. Se recomienda que las cuentas de [Fabian Aguero](faguero@morrisopazo.com) y [Paolo Falcon](pfalcon@morrisopazo.com) sean consideradas para este propósito, es importante coordinar con el equipo técnico previamente para determinar a quién se otorgarán las credenciales.  

## Verificación de Disponibilidad de Recursos
Asegúrese de que hay disponibilidad suficiente de los recursos necesarios en la región donde se va a desplegar ChatBot Go! Esto incluye:
- Disponibilidad de *VPCs*
- Disponibilidad de *EIPs addresses*
- Disponibilidad de *buckets S3*

## Recursos Clave
1. **Bucket para Estado de Instalación**: ChatBot Go! guarda el estado de la instalación en un bucket de Amazon S3. Este bucket debe ser creado previamente con un nombre predeterminado.
2. **Route 53 Hosted Zone**: aquí se gestionará el dominio o subdominio especificado para que Chatbot Go! opere. Una *hosted zone* será creada automáticamente si realizó la compra de dominio desde AWS.
3. **Certificado SSL**: para que el dominio que redirija a la solución de Chatbot Go! pueda funcionar correctamente, será necesaria la creación y aprobación de un certificado SSL.

## Actividad en Cuentas de AWS Nuevas
Para cuentas de AWS nuevas, es necesario generar alguna actividad que demuestre que la cuenta está activa antes de proceder con la compra de dominios. Para esto, será necesario mantener activa una instancia **t2.small** el suficiente tiempo para generar un gasto mínimo en la cuenta (apróx. 15 min). Si se requiere asistencia para este proceso, nuestro equipo está disponible para ayudar. 

Si se requiere asistencia para este proceso, nuestro equipo está disponible para ayudar.