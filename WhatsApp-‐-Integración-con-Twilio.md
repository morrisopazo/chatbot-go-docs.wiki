# 1 Características Generales
- Rapidez en configuración
- Documentación clara y completa
- Soporte a cliente
- Capacidades variadas de interacción por medio de whatsapp
Uso de la API oficial de Meta WhatsApp
## 1.2 Seguridad
Twilio soporta comunicaciones seguras y encriptadas a través del protocolo HTTPS. Twilio no emitirá un certificado TLS/SSL, por lo que esto debe hacerse desde el proveedor de dominio adquirido.

Twilio también hace uso de tokens de acceso para las interacciones con las herramientas de SDKs, voz, conversaciones, y video. Estos son tokens de corta duración que autentican las solicitudes de parte del cliente.

**Fuentes:**
- https://security.twilio.com/
- https://www.twilio.com/en-us/security
- https://www.twilio.com/docs/usage/security

# 1.3 Precio

Al crear una cuenta nueva, se necesitará hacer un upgrade a esta para obtener las capacidades completas de Twilio WhatsApp. Aquí se solicitará abonar un monto mínimo de $20 además de una verificación de identidad.

Para el caso de un bot conversacional a través de Twilio, el precio aplicado será en la modalidad de  Service conversation, así que elegiremos esta opción en la calculadora. Con una estimación de 1,000 conversaciones y 10 mensajes en cada una de estas (10,000 mensajes en total), el cobró estimado será de $50 para la región de Chile.

<p align="center">
  <img src="https://github.com/user-attachments/assets/319ef630-6491-4bc2-9c2b-beff15aafb26" />
</p>

También es recomendado activar una característica de auto-recharge para que la plataforma cargue un monto determinado cada vez que se alcance un monto mínimo. Podremos personalizar nuestras notificaciones al consumir estos créditos cargados.

**Fuentes:**
- https://www.twilio.com/en-us/whatsapp/pricing
- https://help.twilio.com/articles/223135607-How-do-I-set-an-automatic-payment-recharge-trigger-

# 2 Creación de cuenta y configuración
## 2.1 Requerimientos para Registro en Twilio
1. Acceso a correo para creación de la cuenta.
2. Acceso a un número de teléfono (bandeja de entrada y llamadas telefónicas).
3. Portfolio comercial verificado en plataforma Business Meta.

> ### Nota
> Recuerde que el número de teléfono no debe estar asociado a una cuenta ya existente de Whatsapp Messaging o Whatsapp Business.

## 2.2 Upgrade de cuenta
Para ser capaces de acceder a las funcionalidades completas de Twilio, será necesario actualizar nuestra cuenta. Siga estos pasos:
1. Ingrese a su cuenta de Twilio
2. En la parte superior izquierda verá los créditos que tiene disponibles, y asu lado, el botón “Upgrade”
3. Este proceso solicitará la siguiente información:
    1. ID de persona (licencia de manejo, pasaporte, visa o identificación nacional).
    2. Información acerca de la empresa / persona individual: país, ciudad, dirección, código postal, nombre, número identificador de la empresa, página web, rubro.
    3. Información de taxes si aplica.
    4. Medio de pago para abonar a la cuenta.
4. Complete los pasos requeridos, recuerde que necesita una webcam para tomar foto de su ID.
5. Complete la información del negocio
6. Elija el monto a abonar en la cuenta, el mínimo es $20 y un máximo de $2,000
7. Le pedirá agregar un método de pago habilitado para tarjetas Visa o MasterCard.
8. Luego de realizar el pago, su cuenta contará con todas las herramientas necesarias para trabajar con Twilio.

**Fuentes:**
- https://wiki.splynx.com/addons_modules/whatsapp/upgrade-twilio

# 3 Configuración Twilio + Whatsapp
## 3.1 Creación de WhatsApp Sender

## 3.2 Creación de WhatsApp Messaging Service
## 3.3 Integración de Webhook
## 3.4 Personalización de foto de perfil e información de WhatsApp