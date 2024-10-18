# 1.1 Propósito
<p align="justify">
  <strong>ProLink Network</strong> ProLink Network es una red social dedicada a profesionales, diseñada para facilitar la conexión y el crecimiento en el mundo laboral. Nuestro objetivo es ofrecer un espacio donde los usuarios puedan buscar trabajo, expandir su red de contactos y compartir conocimientos en un entorno exclusivamente profesional. A través de nuestra plataforma, buscamos crear un ecosistema colaborativo donde cada usuario pueda impulsar su carrera, conectarse con otros expertos y descubrir nuevas oportunidades laborales de manera directa y eficiente.
</p>

# 1.2 Convenciones del Documento

Este documento utiliza las siguientes convenciones para garantizar la claridad y consistencia en la descripción de los requisitos y las historias de usuario:

- **Requisitos Funcionales**: Los requisitos funcionales se identifican mediante el prefijo **RFN** seguido de un número secuencial. Por ejemplo, **RFN001** hace referencia al primer requisito funcional. Esto permite una fácil identificación y trazabilidad de los requisitos funcionales a lo largo del ciclo de desarrollo.

- **Requisitos No Funcionales**: Los requisitos no funcionales se identifican mediante el prefijo **RQNFN** seguido de un número secuencial. Por ejemplo, **RQNFN000** indica el primer requisito no funcional. Este sistema de nomenclatura permite diferenciarlos claramente de los funcionales.

- **Historias de Usuario**: Las historias de usuario se identifican con el prefijo **HU** seguido de un número secuencial. Por ejemplo, **HU001** corresponde a la primera historia de usuario. Las historias de usuario describen la funcionalidad del sistema desde la perspectiva del usuario final, facilitando la comprensión de los requerimientos de negocio.

- **Tipografía**:
  - **Negrita**: Palabras clave o términos esenciales del sistema.
  - *Cursiva*: Comentarios o aclaraciones adicionales.
  - `Monoespaciado`: Se utiliza para hacer referencia a fragmentos de código, nombres de funciones o comandos relevantes.

- **Términos Técnicos**: Los términos técnicos utilizados en este documento siguen las recomendaciones definidas en la norma ISO/IEC para la especificación de software. Cualquier término especial que no esté cubierto por dicha norma será claramente definido en la sección de [Referencias](#15-referencias).

Estas convenciones ayudan a garantizar que los diferentes tipos de requisitos y las historias de usuario sean interpretados de manera uniforme y precisa por todos los miembros del equipo y lectores del documento.

# 1.3 Audiencia Destinada y Sugerencias de Lectura

Este documento está dirigido a una audiencia diversa, que incluye:

- **Desarrolladores**: Los desarrolladores utilizarán este documento como guía principal para implementar las funcionalidades del sistema. Se recomienda que comiencen leyendo la sección de [Descripción](#2-descripción) y luego procedan a los [Requisitos Funcionales](#requisitos-funcionales) y [Requisitos No Funcionales](#requisitos-no-funcionales), donde se detallan las especificaciones técnicas.

- **Gerentes de Proyecto**: Los gerentes de proyecto pueden referirse a este documento para entender el alcance del proyecto y hacer seguimiento del progreso. Deberían enfocarse inicialmente en la sección de [Propósito](#propósito) y en la [Perspectiva del Producto](#perspectiva-del-producto), para luego profundizar en los [Supuestos y Dependencias](#supuestos-y-dependencias) que podrían afectar la planificación del proyecto.

- **Equipo de Marketing**: Este documento puede proporcionar al equipo de marketing una visión clara de las funcionalidades clave del producto para comunicarlo a los clientes. Se sugiere que revisen la sección de [Funciones del Producto](#funciones-del-producto) y [Clases de Usuarios](#clases-de-usuarios) para comprender los beneficios y las audiencias meta del sistema.

- **Usuarios Finales**: Los usuarios finales podrían utilizar este documento para entender cómo interactuarán con el sistema. Aunque este documento está orientado principalmente a los desarrolladores y otros miembros del equipo técnico, las historias de usuario en la sección de [Historias de Usuario](#historias-de-usuario) les proporcionarán una idea clara de las capacidades esperadas del producto.

- **Testers**: El equipo de pruebas puede usar este documento para identificar las funcionalidades clave que deben ser verificadas durante la fase de testing. Se les recomienda leer detenidamente la sección de [Requisitos Funcionales](#requisitos-funcionales), así como las [Interfaces de Usuario](#interfaces-de-usuario) y [Interfaces de Comunicación](#interfaces-de-comunicaciones).

### Sugerencias de Lectura

- **Desarrolladores**: Se recomienda seguir la siguiente secuencia: [Descripción](#2-descripción), [Requisitos Funcionales](#requisitos-funcionales), y luego [Requisitos No Funcionales](#requisitos-no-funcionales).
- **Gerentes de Proyecto**: Comenzar por [Propósito](#propósito) y [Perspectiva del Producto](#perspectiva-del-producto), luego revisar [Supuestos y Dependencias](#supuestos-y-dependencias).
- **Usuarios Finales**: Revisar las [Historias de Usuario](#historias-de-usuario) para comprender la funcionalidad desde una perspectiva de uso.
- **Testers**: Enfocarse en [Requisitos Funcionales](#requisitos-funcionales) y [Requisitos No Funcionales](#requisitos-no-funcionales) para desarrollar los casos de prueba.

Este documento está estructurado para que cada audiencia pueda acceder a las secciones más relevantes según su rol en el proyecto, facilitando la navegación y comprensión de los requerimientos del sistema.


# 1.4 Alcance del Producto
# 1.5 Referencias