# Requisitos Previos para la Instalación de ChatBot GO en Infraestructura AWS

Para la instalación de ChatBot Go!, es necesario completar los siguientes pasos previos:

## Verificación de Recursos Disponibles
1. **Disponibilidad de Recursos AWS**: Asegúrese de que hay disponibilidad de los recursos necesarios en la región donde se va a desplegar ChatBot GO. Esto incluye instancias de VPS, interfaces de red elásticas, entre otros.

## Creación de Bucket
2. **Bucket para Estado de Instalación**: ChatBot GO guarda el estado de la instalación en un bucket de Amazon S3. Este bucket debe ser creado previamente con un nombre predeterminado.

## Registro en MO Repository de AWS ECR
3. **Cuenta en MO Repository**: Antes de la instalación, es necesario registrar el AWS account_id del cliente en los repositorios de componentes de software de MorrisOpazo. Esto permite la descarga e instalación de los componentes necesarios.

## Dominio
4. **Dominio Preexistente**: Se debe contar previamente con un dominio al cual se publicará la aplicación. Este dominio debe estar registrado y configurado correctamente.

## Certificado para el Dominio
5. **Certificado en AWS Route 53**: Crear un certificado SSL para el dominio mencionado anteriormente utilizando AWS Certificate Manager (ACM) y configurarlo en AWS Route 53.

## Consideraciones Adicionales
Algunos de estos pasos pueden ser opcionales, dependiendo de la infraestructura ya existente del cliente, como es el caso del dominio. En general, durante la reunión de kickoff se determina qué actor (Ingenieros de Morris Opazo o el cliente) se encargará de cada tema, o si lo harán en conjunto.
