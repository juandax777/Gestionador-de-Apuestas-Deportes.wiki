# CU01 - Registro de Usuarios

**Prioridad:** Alta

## 1. Descripción
Permite a los nuevos usuarios registrarse en la plataforma proporcionando información personal y credenciales.

## 2. Objetivos de Prueba
- Verificar que los usuarios puedan registrarse exitosamente.
- Validar la correcta validación de datos ingresados.
- Asegurar la seguridad de las contraseñas.

## 3. Casos de Prueba

| ID      | Descripción                                 | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                  |
|---------|---------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| CU01-1  | Registro exitoso con datos válidos          | El usuario no está registrado | 1. Navegar a la página de registro.<br>2. Ingresar nombre, email y contraseña válidos.<br>3. Confirmar contraseña.<br>4. Enviar formulario. | Registro exitoso y redirección al panel de usuario. |
| CU01-2  | Registro fallido con email ya registrado    | El email ya está en uso   | 1. Navegar a la página de registro.<br>2. Ingresar datos con un email existente.<br>3. Enviar formulario. | Mensaje de error indicando que el email ya está registrado. |
| CU01-3  | Registro fallido con campos obligatorios vacíos | Ninguna                   | 1. Navegar a la página de registro.<br>2. Dejar campos obligatorios vacíos.<br>3. Enviar formulario. | Mensajes de error indicando campos requeridos.       |
| CU01-4  | Registro fallido con formato de email inválido | Ninguna                   | 1. Navegar a la página de registro.<br>2. Ingresar un email con formato incorrecto.<br>3. Enviar formulario. | Mensaje de error indicando formato de email inválido. |
| CU01-5  | Registro fallido con contraseña débil       | Ninguna                   | 1. Navegar a la página de registro.<br>2. Ingresar una contraseña que no cumpla con los requisitos.<br>3. Enviar formulario. | Mensaje de error indicando los requisitos de la contraseña. |