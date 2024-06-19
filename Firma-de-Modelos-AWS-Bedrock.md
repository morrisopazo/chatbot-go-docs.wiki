Firma de Modelos Bedrock para ChatbotGo con AWS

Para comenzar con la firma de modelos en Bedrock, siga estos pasos:

1. Ingrese a la cuenta del cliente y acceda al servicio de Bedrock.
2. En el menú izquierdo, ubique la opción "Model access".
3. Solicite acceso a los siguientes modelos específicos:
   - Amazon -> Titan Embeddings G1 - Text
   - Anthropic -> Claude
   - Anthropic -> Claude Instant
4. Para los modelos Anthropic, complete un formulario de solicitud con los siguientes datos:
   - Nombre de la empresa (cliente)
   - Rubro
   - URL de su sitio web
   - Motivo de la solicitud: "Queremos implementar un chatbot".
5. Si encuentra un error que impide la firma de los modelos seleccionados, es posible que se deba a que la cuenta es nueva y no tiene historial de gastos. En este caso, levante una instancia EC2 t2.small durante 15 minutos y vuelva a intentar la firma de los modelos.