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

El producto descrito en este documento es una aplicación de software diseñada para gestionar una red social profesional llamada **ProLink Network**. El propósito principal de esta plataforma es conectar a profesionales de diversas industrias, permitiéndoles crear perfiles, compartir experiencias laborales, buscar oportunidades de trabajo, y establecer conexiones profesionales significativas.

El software tiene como objetivos principales:

- **Facilitar la creación de perfiles profesionales** que resuman la experiencia, habilidades, y logros de los usuarios.
- **Conectar a los usuarios con oportunidades laborales**, incluyendo la posibilidad de postularse a empleos y recibir recomendaciones automáticas basadas en sus perfiles.
- **Permitir la interacción profesional** mediante el envío de mensajes, recomendaciones y la creación de publicaciones en un muro profesional.
- **Ofrecer herramientas de networking**, tales como recomendaciones de contactos, búsqueda avanzada de profesionales, y grupos de discusión por sector o área de interés.

### Beneficios clave del producto:

- **Mejora de oportunidades laborales**: Los usuarios pueden descubrir trabajos relevantes de acuerdo a sus perfiles, así como ser descubiertos por reclutadores.
- **Expansión de redes profesionales**: La plataforma permite crear conexiones de calidad, ayudando a los usuarios a ampliar su red de contactos dentro de su industria.
- **Promoción de perfiles**: Los usuarios pueden destacar sus habilidades y logros a través de recomendaciones y publicaciones, incrementando su visibilidad dentro de la red profesional.

Este software está alineado con la estrategia corporativa de crear un ecosistema profesional enfocado en la creación de conexiones laborales de alto valor, diferenciándose de otras plataformas por su enfoque exclusivo en profesionales y oportunidades laborales.

El alcance de este documento cubre la primera versión del sistema, que incluye las funciones descritas anteriormente. Actualizaciones o expansiones del producto que incluyan características adicionales se abordarán en documentos futuros de especificación de requisitos.

Requisitos Funcionales
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/qalej/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/qalej/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:left;
	border:.5pt solid windowtext;
	background:#F2CEEF;
	mso-pattern:black none;}
.xl64
	{color:black;
	text-align:left;
	border:.5pt solid windowtext;
	background:#F2CEEF;
	mso-pattern:black none;}
.xl65
	{text-align:left;
	border:.5pt solid windowtext;
	background:#C1F0C8;
	mso-pattern:black none;}
.xl66
	{text-align:left;
	border:.5pt solid windowtext;
	background:#94DCF8;
	mso-pattern:black none;}
.xl67
	{font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#94DCF8;
	mso-pattern:black none;}
.xl68
	{text-align:left;
	border:.5pt solid windowtext;
	background:yellow;
	mso-pattern:black none;}
.xl69
	{font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:yellow;
	mso-pattern:black none;}
.xl70
	{font-weight:700;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:#F2CEEF;
	mso-pattern:black none;}
.xl71
	{font-weight:700;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:#94DCF8;
	mso-pattern:black none;}
.xl72
	{font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:#94DCF8;
	mso-pattern:black none;}
.xl73
	{font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#94DCF8;
	mso-pattern:black none;}
.xl74
	{font-weight:700;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:#C1F0C8;
	mso-pattern:black none;}
.xl75
	{font-weight:700;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:yellow;
	mso-pattern:black none;}
.xl76
	{font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:yellow;
	mso-pattern:black none;}
.xl77
	{font-weight:700;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:#83CCEB;
	mso-pattern:black none;}
.xl78
	{font-weight:700;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:#44B3E1;
	mso-pattern:black none;}
.xl79
	{font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	border:.5pt solid windowtext;
	background:#44B3E1;
	mso-pattern:black none;}
.xl80
	{background:#44B3E1;
	mso-pattern:black none;}
.xl81
	{text-align:left;
	border:.5pt solid windowtext;
	background:#44B3E1;
	mso-pattern:black none;}
.xl82
	{font-weight:700;
	text-align:left;
	border:.5pt solid windowtext;
	background:#44B3E1;
	mso-pattern:black none;}
.xl83
	{font-weight:700;
	text-align:left;
	border:.5pt solid windowtext;
	background:#F2CEEF;
	mso-pattern:black none;}
-->

</head>

<body link="#467886" vlink="#96607D">


ID     | DESCRIPCIÓN 
--     | --
RQF001 | Los usuarios ya   registrados deben poder iniciar secion con correo electronico y contraseña
RQF002 | Los usuarios ya   registrados deben poder iniciar secion con Google
RQF003 | Los usuarios ya   registrados deben poder iniciar secion con facebook
RQF004 | Los usuarios ya   registrados deben poder iniciar secion con instagram
RQF005 | Los usuarios deben   poder registrarse utilizando su dirección de correo electrónico
RQF006 | Los usuarios deben   poder registrar una contraseña de mas de 8 caracteres debe incluir un numero,   un mayuscula, y carácter especial
RQF007 | Los usuarios deben   poder registrar su nombre
RQF008 | Los usuarios deben   poder registrar un NickName(apodo)
RQF009 | Los usuarios deben   poder registrar uno o mas numeros telefonicos
RQF010 | Los usuarios deben   poder registrar su genero
RQF011 | Los usuarios deben   poder registrar su fecha de nacimiento
RQF012 | Los usuarios deben   poder registrarse utilizando google
RQF013 | Los usuarios deben   poder registrarse utilizando facebook
RQF014 | Los usuarios deben   poder registrarse utilizando instagram
RQF015 | Debe haber un metodo   de autenticacion de correo electronico
RQF016 | Debe haber un metodo   de recuperación de contraseñas por medio del correo registrado
RQF017 | los usuarios deben   poder incluir una direccion de residencia
RQF018 | los usuarios deben   poder incluir una experiencia laboral
RQF019 | los usuarios deben   poder incluir una educación
RQF020 | los usuarios deben   poder incluir habilidades
RQF021 | los usuarios deben   poder incluir certificaciones
RQF022 | los usuarios deben   poder cargar de una foto de perfil.
RQF023 | los usuarios deben   poder cargar un banner personalizado.
RQF024 | los usuarios deben   poder editar su nombre
RQF025 | los usuarios deben   poder editar su NickName(apodo)
RQF026 | los usuarios deben   poder cambiar su contraseña
RQF027 | los usuarios deben   poder cambiar su correo
RQF028 | los usuarios deben   poder editar su numero telefonico
RQF029 | los usuarios deben   poder editar su genero
RQF030 | los usuarios deben   poder editar su direccion de residencia
RQF031 | los usuarios deben   poder editar su experiencia laboral
RQF032 | los usuarios deben   poder editar su educacion
RQF033 | los usuarios deben   poder editar sus habilidades
RQF034 | los usuarios deben   poder editar sus certificaciones
RQF035 | los usuarios deben   poder cambiar su foto de perfil
RQF036 | los usuarios deben   poder cambiar su banner
RQF037 | los usuarios deben   poder cargar su curriculum
RQF038 | Los usuarios deben   poder enviar solicitudes de conexión.
RQF039 | Los usuarios deben   poder recibir solicitudes de conexión.
RQF040 | Los usuarios deben   poder aceptar solicitudes de conexiones
RQF041 | Los usuarios deben   poder rechazar solicitudes de conexiones
RQF042 | Los usuarios deben   poder eliminar conexiones
RQF043 | los usuarios deben   póder agregar contactos
RQF044 | los usuarios deben   poder eliminar contactos
RQF045 | los usuarios deben   poder bloquear contactos
RQF046 | los usuarios deben   poder crear un grupo de varios contactos
RQF047 | Permitir a los   usuarios publicar actualizaciones de estado
RQF048 | Permitir a los   usuarios compartir publicaciones de otros usuarios
RQF049 | Permitir a los   usuarios compartir publicaciones de empresas
RQF050 | permitir a los   usuarios editar las actualizaciones de estado
RQF051 | Permitir a las   empresas cerrar las ofertas de empleo
RQF052 | permitir a los   usuarios postularse a las ofertas de empleo
RQF053 | los usuarios deben   poder eliminar la publicacion de los articulos
RQF054 | los usuarios deben   poder  editar la publicacion de los   articulos
RQF055 | Los usuarios deben   poder compartir imágenes
RQF056 | los usuarios deben   poder compartir videos
RQF057 | los usuarios deben   poder compartir documentos
RQF058 | los usuarios pueden   interactuar con las publicaciones con un"me gusta"
RQF059 | Los usuarios pueden   subir un comentario a una publicacion
RQF060 | Los usuarios pueden   editar un comentario realizado a una publicacion
RQF061 | Los usuarios pueden   eliminar comentarios realizados a una publicacion
RQF062 | los usuarios deben   poder buscar perfiles por medio de un buscador filtrable
RQF063 | los usuarios pueden   revisar perfiles de otros usuarios
RQF064 | Los usuarios pueden   revisar a perfiles de empresas
RQF065 | los usuarios puden   revisar ofertas de empleos
RQF066 | las empresas pueden   buscar postulantes por medio de un buscador filtrable
RQF067 | Permitir a las   empresas publicar ofertas de empleo.
RQF068 | Permitir a Las   empresas editar las ofertas de empleo publicadas
RQF069 | Permitir a las   empresas eliminar las ofertas de empleo publicadas
RQF070 | permitir a los   usuarios eliminar las publicaciones de estado
RQF071 | Los usuarios deben   poder publicar artículos
RQF072 | permitir a los   usuarios salirse de la postulacion de ofertas de empleo
RQF073 | perrmitir a las   empresas aceptar un postulado a una oferta de empleo
RQF074 | permitir a las   empresas eliminar un postulado a una ofeta de empleo
RQF075 | permitir a los   usuarios enviar mensajes a los demas usuarios
RQF076 | Permitir a los   usuarios enviar mesajes a las empresas
RQF077 | Permite a las   empresas enviar mesajes a los postulados
RQF078 | permite a las   empresas enviar mesajes a los usuarios
RQF079 | Permite a las   empresas eliminar mensajes
RQF080 | permite a las   empresas editar los mensajes
RQF081 | Permite a los   usuarios eliminar mensajes
RQF082 | Permite a los   usuarios editar mensajes
RQF083 | Permite a los   usuarios hacer su perfil privado para no lo vea nadie
RQF084 | Permite a los   usuarios hacer su perfil publico para todos
RQF085 | Permite a los   usuarios hacer su perfil visible solo para usuarios seleccionados
RQF086 | Los usuarios deben   poder cambiar el idioma
RQF087 | Los usuarios deben   poder cambiar las opciones de notificación
RQF088 | permitir a los   usuarios compartir publicaciones en facebook
RQF089 | permitir a los   usuarios compartir publicaciones en instagram



</body>

</html>


# 1.5 Referencias

Este documento de especificación de requisitos de software (SRS) hace referencia a los siguientes recursos y documentos externos, los cuales son fundamentales para la comprensión y desarrollo del proyecto **ProLink Network**:

1. **Guía de Estilo de Interfaz de Usuario**  
   Este documento establece las pautas y estándares para el diseño de la interfaz gráfica de usuario (GUI) de la plataforma **ProLink Network**, incluyendo directrices sobre disposición, colores, tipografía y elementos interactivos.  
   - Título: Guía de Estilo de Interfaz de Usuario  
   - Versión: 2.3  
   - Fecha: Marzo 2024  
   - Autor: Departamento de Diseño UI/UX  
   - Ubicación: [Enlace a documento interno]  

2. **Especificación de Requisitos del Sistema**  
   Este documento describe los requisitos generales y específicos de hardware y software necesarios para el desarrollo y despliegue de **ProLink Network**. Incluye detalles sobre los servidores, almacenamiento, y la arquitectura técnica subyacente.  
   - Título: Especificación de Requisitos del Sistema  
   - Versión: 1.1  
   - Fecha: Febrero 2024  
   - Autor: Departamento de Infraestructura TI  
   - Ubicación: [Enlace a documento interno]  

3. **Normas ISO/IEC 25010:2011**  
   Este estándar internacional define el modelo de calidad para productos de software, que servirá de referencia para evaluar la calidad del sistema **ProLink Network** en términos de usabilidad, eficiencia, fiabilidad y mantenibilidad.  
   - Título: ISO/IEC 25010:2011 - Sistemas y software de ingeniería: Requisitos de calidad del producto  
   - Ubicación: [ISO - Link oficial]  

4. **Documentación del Proyecto Visión y Alcance**  
   Documento que describe la visión general del proyecto, los objetivos de negocio y el alcance general de **ProLink Network**. Este documento es una referencia clave para entender los objetivos estratégicos del software.  
   - Título: Visión y Alcance del Proyecto **ProLink Network**  
   - Versión: 1.0  
   - Fecha: Enero 2024  
   - Autor: Gerencia de Producto  
   - Ubicación: [Enlace a documento interno]  

Estas referencias proporcionan el contexto necesario para el desarrollo de **ProLink Network**, asegurando que todos los elementos estén alineados con los estándares y objetivos del proyecto. Se recomienda consultar estos documentos durante el proceso de desarrollo y validación del sistema.
