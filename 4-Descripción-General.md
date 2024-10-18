# 2.1 Perspectiva del Producto

<p align="justify">
ProLink Network es una nueva red social profesional diseñada para conectar a usuarios en busca de oportunidades laborales y fomentar el networking en el ámbito profesional. A diferencia de otras plataformas existentes, que suelen abarcar una amplia gama de temas y enfoques, ProLink Network se enfoca exclusivamente en facilitar conexiones significativas entre profesionales y empleadores.
</p>

<p align="justify">
Este producto no es un reemplazo de plataformas existentes, sino que busca llenar un vacío en el mercado al proporcionar un entorno dedicado y especializado para el desarrollo de carreras. ProLink Network se desarrollará como un sistema autónomo, pero tendrá la capacidad de integrarse con otras herramientas y aplicaciones relacionadas con el empleo y el desarrollo profesional, como servicios de búsqueda de empleo, plataformas de aprendizaje en línea y sistemas de gestión de recursos humanos.
</p>

#### Componentes del Sistema

El sistema se compone de varios módulos principales, que incluyen:

- **Gestión de Perfiles de Usuario**: Permite a los usuarios crear y gestionar su perfil profesional.
- **Búsqueda de Empleo**: Funcionalidad que permite a los usuarios buscar y aplicar a ofertas de trabajo.
- **Conexiones y Networking**: Herramientas para conectar y comunicarse con otros profesionales.
- **Publicaciones y Contenido**: Espacio para compartir y consumir contenido relevante para el desarrollo profesional.

**Diagrama de Componentes del Sistema:**

```mermaid
graph TD;
    A[Usuario] -->|Interacción| B[ProLink Network];
    B --> C[Base de datos de perfiles];
    B --> D[Servicio de autenticación];
    B --> E[Servicio de búsqueda de empleo];
```

# 2.2 Funciones del Producto
<p align="justify">
ProLink Network es una innovadora red social profesional diseñada para conectar a profesionales en búsqueda de oportunidades laborales con empresas y reclutadores. A diferencia de otras plataformas, ProLink se enfoca exclusivamente en el ámbito profesional, proporcionando un espacio seguro y eficiente para el networking y la colaboración. Este mapa de contexto ilustra los principales actores, funcionalidades y objetivos de ProLink, destacando cómo se interrelacionan para crear un ecosistema que facilite el crecimiento profesional y la búsqueda de empleo.
</p>

![Diagrama de Contexto](https://github.com/user-attachments/assets/b8bf910b-1815-44ef-91ce-cbb826b1dd27)


# 2.3 Clases de Usuarios y Características

<p align="justify">
ProLink Network está diseñada para varios tipos de usuarios, cada uno con características y necesidades específicas:
</p>



- **Profesionales**: Usuarios que buscan empleo o mejorar su red de contactos.
- **Empresas y Reclutadores**: Representantes de organizaciones que buscan talentos.
- **Instituciones Educativas**: Universidades y centros de formación que proporcionan información sobre programas educativos.
 
/////////////////////AQUI VA LA IMAGEN DEL MAPA DE CLASES SI TUBIERA UNOOOO!!!
![Screenshot 2024-10-17 234628](https://github.com/user-attachments/assets/925331d1-609f-45aa-9b3c-2e345dac3590)
////////////
////////////

#### 2.3.1 Características de las Clases de Usuario

1. **Profesionales**:
   - **Frecuencia de Uso**: Alta, ya que utilizan la plataforma para buscar empleos y hacer networking regularmente.
   - **Conocimientos Técnicos**: Varían desde principiantes hasta expertos en sus campos.
   - **Objetivos**: Encontrar empleo, mejorar habilidades y expandir la red profesional.

2. **Empresas y Reclutadores**:
   - **Frecuencia de Uso**: Moderada, utilizan la plataforma principalmente para publicar ofertas de empleo y buscar candidatos.
   - **Conocimientos Técnicos**: Generalmente poseen un nivel intermedio de conocimientos sobre plataformas digitales y reclutamiento.
   - **Objetivos**: Atraer talento, llenar vacantes y gestionar relaciones con candidatos.

# 2.4 Entorno de Operación

<p align="justify">
ProLink Network será una plataforma web responsiva, diseñada para operar en una amplia gama de dispositivos y entornos. El sistema está diseñado para garantizar la máxima accesibilidad y un rendimiento óptimo, independientemente del dispositivo o sistema operativo utilizado.
</p>

1. **Plataformas de Hardware**:
   - **Dispositivos de Escritorio**: ProLink Network estará optimizada para operar en computadoras de escritorio y portátiles que utilicen los sistemas operativos más comunes, incluyendo:
     - **Windows**: Compatible con versiones desde Windows 10 en adelante.
     - **macOS**: Compatible con versiones modernas de macOS, desde Mojave en adelante.
   - **Dispositivos Móviles**: Se asegurará de que la plataforma funcione eficientemente en dispositivos móviles, tanto teléfonos como tabletas, con los siguientes sistemas operativos:
     - **iOS**: Compatible con versiones desde iOS 13 en adelante.
     - **Android**: Compatible con versiones desde Android 9.0 (Pie) en adelante.

2. **Navegadores Web Compatibles**:
<p align="justify"> 
ProLink Network será una aplicación web optimizada para los navegadores más utilizados, garantizando un funcionamiento fluido en los siguientes:
</p>
   - **Google Chrome** (versiones más recientes).
   - **Mozilla Firefox** (versiones más recientes).
   - **Safari** (para macOS e iOS, versiones más recientes).
   - **Microsoft Edge** (versiones más recientes).



# 2.5 Restricciones de Diseño e Implementación
<p align="justify">
El desarrollo de ProLink Network estará sujeto a las siguientes restricciones de diseño e implementación, que influirán en las decisiones técnicas y funcionales del sistema:
</p>


1. **Políticas Corporativas y Regulaciones**:
   - **Cumplimiento Legal**: La plataforma deberá cumplir con normativas internacionales de privacidad y protección de datos, como el **GDPR** para usuarios de la Unión Europea y la **CCPA** para usuarios en EE.UU.
   - **Accesibilidad**: El diseño de la plataforma seguirá las **Pautas de Accesibilidad para el Contenido Web para garantizar accesibilidad a personas con discapacidades

2. **Limitaciones de Hardware**:
   - **Requerimientos de Almacenamiento y Memoria**: Se optimizarán las operaciones de procesamiento de datos para evitar sobrecargar los servidores en la nube, manteniendo un uso eficiente de recursos.
   - **Escalabilidad**: Se garantizará la capacidad de escalar los recursos a medida que crezca la base de usuarios.

3. **Interoperabilidad con Otros Sistemas**:
   - ProLink Network debe integrarse con servicios de autenticación mediante (Google) y sistemas de pago como **PayPal**.
   - Las **APIs** utilizadas seguirán estándares comunes para facilitar la interoperabilidad.

4. **Tecnologías y Herramientas Específicas**:
   - **Lenguajes de Programación**: El desarrollo estará basado en **Django** y **Python** para toda la lógica del servidor. Se utilizarán **HTML** y **CSS** para el frontend, garantizando un diseño limpio y eficiente, y **JavaScript** solo si es absolutamente necesario.
  

5. **Protocolos de Comunicación**:
   - Toda la comunicación entre el servidor y los clientes será mediante **HTTPS**, garantizando la seguridad de los datos.
   - Los protocolos utilizados asegurarán **bajas latencias** y alta disponibilidad para las funcionalidades críticas.

6. **Consideraciones de Mantenimiento**:
   - **Mantenibilidad**: El código seguirá las mejores prácticas de desarrollo, con documentación clara y pruebas automatizadas para asegurar la fácil actualización del sistema.
   - **Compatibilidad de Versiones**: Se garantizará que las actualizaciones no rompan la compatibilidad con versiones anteriores.

<p align="justify">
Estas restricciones asegurarán que el desarrollo de ProLink Network cumpla con los requisitos técnicos, legales y de negocio.
</p>



# 2.6 Documentación del Usuario

La documentación del usuario para ProLink Network incluirá los siguientes componentes:

1. **Manual del Usuario**: Descripción completa de funcionalidades y uso de la plataforma, con ejemplos prácticos.

2. **Guía de Inicio Rápido**: Resumen conciso para nuevos usuarios sobre cómo registrarse y utilizar la plataforma.

3. **Ayuda en Línea**: Sistema de soporte accesible desde la plataforma con artículos, preguntas frecuentes y tutoriales.

4. **Tutoriales en Video**: Videos que guiarán a los usuarios a través de las características clave de la plataforma.

5. **Documentación Técnica**: Información para desarrolladores sobre APIs y pautas de integración.

<p align="justify">
La documentación estará disponible en formatos digitales accesibles, como PDF y HTML, y se actualizará regularmente para reflejar mejoras en la plataforma.
</p>


# 2.7 Suposiciones y Dependencias

<p align="justify">
Esta sección detalla las suposiciones y dependencias que podrían afectar los requisitos de ProLink Network:
</p>

1. **Suposiciones**:
   - Se asume que los usuarios tendrán acceso a dispositivos con capacidad de navegación por internet y que utilizarán navegadores modernos compatibles con HTML5 y CSS3.
   - Se presume que los usuarios tienen un nivel básico de habilidades digitales para navegar y utilizar plataformas en línea.
   - Se asume que los servicios de autenticación de terceros (como Google y LinkedIn) estarán disponibles y operativos para la integración en la plataforma.

2. **Dependencias**:
   - La implementación de ProLink Network dependerá de la disponibilidad de bibliotecas y herramientas de desarrollo en **Django** y **Python**.
   - La plataforma requerirá la integración con servicios externos para procesamiento de pagos (Stripe, PayPal) y servicios de autenticación (OAuth).
   - La funcionalidad de la plataforma dependerá de la infraestructura de servidores y servicios en la nube, asegurando disponibilidad y escalabilidad.

<p align="justify">
Estas suposiciones y dependencias deben ser revisadas regularmente para garantizar que no afecten el desarrollo y el funcionamiento de ProLink Network.
</p>




![Screenshot 2024-10-17 234628](https://github.com/user-attachments/assets/8816ef4b-9201-48a4-9ee0-aa50aa17048e)



