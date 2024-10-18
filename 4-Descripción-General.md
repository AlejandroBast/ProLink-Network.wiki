# 2.1 Perspectiva del Producto

ProLink Network es una nueva red social profesional diseñada para conectar a usuarios en busca de oportunidades laborales y fomentar el networking en el ámbito profesional. A diferencia de otras plataformas existentes, que suelen abarcar una amplia gama de temas y enfoques, ProLink Network se enfoca exclusivamente en facilitar conexiones significativas entre profesionales y empleadores.

Este producto no es un reemplazo de plataformas existentes, sino que busca llenar un vacío en el mercado al proporcionar un entorno dedicado y especializado para el desarrollo de carreras. ProLink Network se desarrollará como un sistema autónomo, pero tendrá la capacidad de integrarse con otras herramientas y aplicaciones relacionadas con el empleo y el desarrollo profesional, como servicios de búsqueda de empleo, plataformas de aprendizaje en línea y sistemas de gestión de recursos humanos.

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
ProLink Network es una innovadora red social profesional diseñada para conectar a profesionales en búsqueda de oportunidades laborales con empresas y reclutadores. A diferencia de otras plataformas, ProLink se enfoca exclusivamente en el ámbito profesional, proporcionando un espacio seguro y eficiente para el networking y la colaboración. Este mapa de contexto ilustra los principales actores, funcionalidades y objetivos de ProLink, destacando cómo se interrelacionan para crear un ecosistema que facilite el crecimiento profesional y la búsqueda de empleo.

![Diagrama de Contexto](https://github.com/user-attachments/assets/b8bf910b-1815-44ef-91ce-cbb826b1dd27)


# 2.3 Clases de Usuarios y Características

ProLink Network está diseñada para varios tipos de usuarios, cada uno con características y necesidades específicas:

- **Profesionales**: Usuarios que buscan empleo o mejorar su red de contactos.
- **Empresas y Reclutadores**: Representantes de organizaciones que buscan talentos.
- **Instituciones Educativas**: Universidades y centros de formación que proporcionan información sobre programas educativos.
 
/////////////////////AQUI VA LA IMAGEN DEL MAPA DE CLASES SI TUBIERA UNOOOO!!!
////////////
////////////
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

3. **Instituciones Educativas**:
   - **Frecuencia de Uso**: Moderada, interactúan en la plataforma para promocionar programas y conectar con estudiantes.
   - **Conocimientos Técnicos**: Nivel básico a intermedio en el uso de plataformas digitales.
   - **Objetivos**: Ofrecer información relevante sobre programas educativos y establecer vínculos con profesionales.

# 2.4 Entorno de Operación

ProLink Network será una plataforma web responsiva, diseñada para operar en una amplia gama de dispositivos y entornos. El sistema está diseñado para garantizar la máxima accesibilidad y un rendimiento óptimo, independientemente del dispositivo o sistema operativo utilizado.

1. **Plataformas de Hardware**:
   - **Dispositivos de Escritorio**: ProLink Network estará optimizada para operar en computadoras de escritorio y portátiles que utilicen los sistemas operativos más comunes, incluyendo:
     - **Windows**: Compatible con versiones desde Windows 10 en adelante.
     - **macOS**: Compatible con versiones modernas de macOS, desde Mojave en adelante.
   - **Dispositivos Móviles**: Se asegurará de que la plataforma funcione eficientemente en dispositivos móviles, tanto teléfonos como tabletas, con los siguientes sistemas operativos:
     - **iOS**: Compatible con versiones desde iOS 13 en adelante.
     - **Android**: Compatible con versiones desde Android 9.0 (Pie) en adelante.

2. **Navegadores Web Compatibles**:
   ProLink Network será una aplicación web optimizada para los navegadores más utilizados, garantizando un funcionamiento fluido en los siguientes:
   - **Google Chrome** (versiones más recientes).
   - **Mozilla Firefox** (versiones más recientes).
   - **Safari** (para macOS e iOS, versiones más recientes).
   - **Microsoft Edge** (versiones más recientes).

3. **Arquitectura Backend**:
   El backend de ProLink Network será alojado en la nube para asegurar escalabilidad y confiabilidad. El sistema estará diseñado con una arquitectura basada en **microservicios**, lo que permitirá distribuir las cargas de trabajo y gestionar múltiples subsistemas de manera eficiente. Utilizará una **base de datos relacional** que garantizará la consistencia de los datos y la facilidad de acceso a información relevante.

4. **Componentes de Software**:
   - **Base de Datos**: Se utilizará un sistema de bases de datos relacional como **PostgreSQL** o **MySQL** para manejar la información de los usuarios, conexiones y oportunidades laborales de manera eficiente.
   - **Servicios en la Nube**: La plataforma estará alojada en proveedores de servicios en la nube como **AWS** o **Azure**, garantizando alta disponibilidad, balanceo de carga y escalabilidad automática según el tráfico y uso de la plataforma.
   - **APIs de Integración**: La plataforma también dependerá de varias APIs de terceros para la autenticación de usuarios , análisis de habilidades y recomendaciones, y otras funcionalidades críticas.

5. **Consideraciones de Rendimiento**:
   - **Velocidad de Carga**: Se priorizará la velocidad de carga, utilizando técnicas como **caching**, **lazy loading** de componentes y **compresión** de archivos.
   - **Optimización para Dispositivos Móviles**: Se implementarán principios de **mobile-first design**, garantizando que la plataforma sea completamente usable en pantallas pequeñas, con una interfaz amigable y controles táctiles optimizados.

6. **Entorno de Desarrollo**:
   El equipo de desarrollo utilizará herramientas y entornos modernos, como **Docker** para contenedorización, y sistemas de control de versiones como **Git** para el manejo eficiente del código fuente. Además, se implementarán pruebas automatizadas y continuas (CI/CD) para garantizar la calidad del software.

7. **Seguridad y Privacidad**:
   ProLink Network operará bajo estrictos estándares de seguridad, asegurando que todas las interacciones sean seguras:
   - **Cifrado SSL/TLS**: Toda la comunicación entre el servidor y el cliente será cifrada utilizando protocolos SSL/TLS.
   - **Cumplimiento con el GDPR**: La plataforma cumplirá con las regulaciones de protección de datos personales, como el **Reglamento General de Protección de Datos (GDPR)** de la Unión Europea, garantizando la privacidad y el manejo seguro de la información de los usuarios.
   - **Autenticación Multifactor (MFA)**: Se implementarán medidas de seguridad adicionales, como la autenticación multifactor, para proteger las cuentas de los usuarios.

8. **Convivencia con Otros Sistemas**:
   ProLink Network será compatible con servicios y sistemas externos a través de integraciones API que permitirán:
   - **Validación de Identidad**: A través de plataformas de autenticación como Google.
   - **Análisis de Datos**: Servicios de análisis y reportes que proporcionarán métricas de rendimiento a los usuarios y administradores de la plataforma.


