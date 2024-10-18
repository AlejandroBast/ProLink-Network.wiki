# 4 Características del Sistema

## 4.1 ID: HU001 - Inicio de Sesión\

### 4.1.1 Descripción y Prioridad
<p align="justify">
El sistema permitirá a los usuarios registrados iniciar sesión en la plataforma ProLink Network ingresando su dirección de correo electrónico y contraseña. Esta funcionalidad es de alta prioridad, ya que es fundamental para que los usuarios accedan a sus cuentas y gestionen su información profesional.
</p>


### 4.1.2 Secuencia de estimulo/respuesta
**Estimulo:** El usuario completa el formulario de registro.
- El usuario accede a la página de inicio de sesión.
- Introduce su dirección de correo electrónico y contraseña.
- El sistema valida las credenciales ingresadas.
- Si las credenciales son correctas, el sistema permite el acceso y redirige al usuario a su página de inicio.
- Si las credenciales son incorrectas, el sistema muestra un mensaje de error indicando que el correo o la contraseña son incorrectos.


**Respuesta:** El sistema valida la información y crea el perfil del usuario.

### 4.1.3 Requisitos Funcionales
RQF001 | Los usuarios ya   registrados deben poder iniciar secion con correo electronico y contraseña
-- | --

### 4.1.4 Historias de Usuario
**Como** usuario registrado, **quiero** poder iniciar sesión en la plataforma ProLink Network utilizando mi correo electrónico y contraseña, para acceder a mi cuenta y gestionar mi perfil y oportunidades laborales.


### 4.1.5 Mockup 
![Screenshot 2024-10-13 151915](https://github.com/user-attachments/assets/d0f03b8d-4b19-4d50-b9a1-7a05b09abc37)


## 4.2 ID: HU006 - Cambio de Contraseña 

### 4.2.1 Descripción y Prioridad
<p align="justify">
El sistema permitirá a los usuarios registrados cambiar su contraseña actual por una nueva. Esta funcionalidad es de alta prioridad, ya que es esencial para mantener la seguridad de las cuentas de usuario.
</p>


### 4.2.2 Secuencia de estimulo/respuesta
**Estimula:** El usuario accede a la página de cambio de contraseña.
- Introduce su contraseña actual y la nueva contraseña.
- El sistema valida que la contraseña actual ingresada sea correcta.
- Si la contraseña actual es válida, el sistema actualiza la contraseña y notifica al usuario con un mensaje de éxito.
- Si la contraseña actual es incorrecta, el sistema muestra un mensaje de error.

**Respuesta:** Se hace el cambio exitoso de contraseña

### 4.2.3 Requisitos Funcionales
RQF026 | los usuarios   deben poder cambiar su contraseña
-- | --

### 4.2.4 Historias de Usuario
**Como** usuario registrado, **quiero** poder cambiar mi contraseña introduciendo mi contraseña actual

### 4.2.5 Mockup 
![hg](https://github.com/user-attachments/assets/816a977e-3379-4ca5-a8d4-30d1f153f7eb)


## 4.3 ID: HU014 - Los usuarios pueden revisar ofertas de empleo

### 4.3.1 Descripción y Prioridad
<p align="justify">
El sistema permitirá a los usuarios registrados revisar ofertas de empleo disponibles en ProLink Network. Los usuarios podrán buscar empleos según sus intereses, habilidades y ubicación. Esta funcionalidad es de alta prioridad, ya que facilita a los usuarios el acceso a oportunidades laborales relevantes.
</p>

### 4.3.2 Secuencia de estimulo/respuesta
- El usuario accede a la página de ofertas de empleo.
- Introduce filtros como título de empleo, ubicación, o sector para buscar ofertas específicas.
- El sistema muestra una lista de ofertas de empleo que cumplen con los criterios ingresados.
- El usuario puede hacer clic en una oferta de empleo para ver los detalles completos.
- El sistema muestra los detalles de la oferta, incluyendo requisitos, descripción del empleo y el proceso de aplicación.


### 4.3.3 Requisitos Funcionales
RQF065 | 
<p align="justify">
los usuarios pueden revisar ofertas de empleos 
</p>

-- | --

### 4.3.4 Historias de Usuario
**Como** usuario registrado, **quiero** poder revisar las ofertas de empleo publicadas en la plataforma

### 4.3.5 Mockup
![image](https://github.com/user-attachments/assets/88909d3c-b148-4daa-948e-f7d748a36e02)

//////////////////////////////////////////////////////////////////////////////////////////////////////////////

## 4.4 ID: HU018 - El perfil puede ser privado

### 4.4.1 Descripción y Prioridad
<p align="justify">
El sistema permitirá a los usuarios configurar su perfil como privado, lo que restringirá el acceso a su información a otros usuarios de ProLink Network. Esta funcionalidad es de alta prioridad para garantizar que los usuarios tengan control sobre la visibilidad de su información personal y profesional.
</p>


### 4.4.2 Secuencia de estimulo/respuesta
- El usuario accede a la configuración de su perfil.
- Selecciona la opción para hacer su perfil privado.
- El sistema cambia el estado del perfil a privado, restringiendo el acceso a la información del perfil para otros usuarios.
- Si el perfil es privado, solo el propio usuario y ciertos administradores con permisos específicos podrán ver la información completa del perfil.
- Si el perfil está público, cualquier usuario registrado en ProLink Network podrá visualizar la información del perfil.


### 4.4.3 Requisitos Funcionales
RQF083 | Permite a los   usuarios hacer su perfil privado para no lo vea nadie
-- | --

### 4.4.4 Historias de Usuario
**Como** usuario registrado, **quiero** poder hacer mi perfil privado, publico  o solo para mi

### 4.4.5 Mockup
![image](https://github.com/user-attachments/assets/3c246c1b-55df-47f2-8eac-061bea1efc81)
