Los perfiles de usuario son componentes que nos permiten controlar aspectos de la interacción de determinados usuarios con nuestra plataforma.

Tal y como lo muestra la figura, esto significa que podemos hacer uso de diferentes perfiles para hacer que el chatbot se comporte de una forma o de otra para distintos grupos de usuarios. Desde los componentes **perfiles** somos capaces de configurar:
1. **colecciones:** colecciones que a las que el perfil tendrá acceso (public, ventas, soporte, etc.).
2. **nro. documentos de búsqueda:** cantidad de documentos que serán consultados en cada pregunta del usuario (por defecto 4).
3. **nro. de mensajes del historial:** número par representativo de la cantidad de mensajes del historial a las que el bot tendrá acceso por cada pregunta (por defecto 50).
4. **prompt:** estructura de la información e instrucciones que utilizará el modelo por cada pregunta, se divide de la siguiente forma:
    1. **historial:** historial de mensajes de la conversación actual.
    2. **contexto:** información extraída de los documentos considerados "relevantes" para responder la pregunta del usuario.
    3. **system:** instrucciones directas al modelo (rol, nombre, reglas, ejemplos de respuestas, consideraciones, ejemplos, etc.).
    4. **pregunta:** pregunta hecha por el usuario