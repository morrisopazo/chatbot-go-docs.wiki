Firma de Modelos Bedrock para ChatbotGo con AWS

Para comenzar con la firma de modelos en Bedrock, siga estos pasos:  
1. Ingrese la cuenta AWS y acceda al servicio [Bedrock - Model Access](https://us-east-1.console.aws.amazon.com/bedrock/home?region=us-east-1#/modelaccess).
2. En la parte superior de la interfaz verá un botón amarillo "Enable model access".
3. Solicite acceso a los siguientes modelos específicos como se muestra en la captura:

![image](https://github.com/morrisopazo/chatbot-go-docs/assets/53320265/d824eda6-39b8-4c00-a7d2-be2ddc3c2dc0)

4. Para los modelos Anthropic será necesario enviar un formulario, especifique los siguientes datos:
   - Nombre de la empresa (cliente)
   - Rubro
   - URL de su sitio web
   - Motivo de la solicitud: "We want to deploy a chatbot".

![bedrock anthropic](https://github.com/morrisopazo/chatbot-go-docs/assets/8976036/848b7a72-1193-40b1-bbe9-8e8911d726ec)

5. Si encuentra un error que impide la firma de los modelos seleccionados, es posible que se deba a que la cuenta es nueva y no tiene historial de gastos. En este caso, asegúrese de activar una instancia EC2 t2.small durante 15 minutos y vuelva a intentarlo.



