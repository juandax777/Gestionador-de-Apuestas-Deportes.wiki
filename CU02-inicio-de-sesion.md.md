**Prioridad:** Alta

## 1. Descripción
Permite a los usuarios registrados acceder a su cuenta utilizando sus credenciales.

## 2. Objetivos de Prueba
- Verificar que los usuarios puedan iniciar sesión con credenciales válidas.
- Validar el manejo de intentos de inicio de sesión fallidos.
- Asegurar la seguridad de la sesión.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU02-1  | Inicio de sesión exitoso                     | Usuario registrado        | 1. Navegar a la página de inicio de sesión.<br>2. Ingresar email y contraseña válidos.<br>3. Enviar formulario. | Acceso exitoso y redirección al panel de usuario.       |
| CU02-2  | Inicio de sesión fallido con contraseña incorrecta | Usuario registrado        | 1. Navegar a la página de inicio de sesión.<br>2. Ingresar email válido y contraseña incorrecta.<br>3. Enviar formulario. | Mensaje de error indicando credenciales inválidas.      |
| CU02-3  | Inicio de sesión fallido con email no registrado | Ninguna                   | 1. Navegar a la página de inicio de sesión.<br>2. Ingresar un email no registrado.<br>3. Enviar formulario. | Mensaje de error indicando que el usuario no existe.    |
| CU02-4  | Inicio de sesión con campos vacíos           | Ninguna                   | 1. Navegar a la página de inicio de sesión.<br>2. Dejar campos obligatorios vacíos.<br>3. Enviar formulario. | Mensajes de error indicando campos requeridos.          |
| CU02-5  | Recordar sesión activa                       | Usuario previamente autenticado | 1. Iniciar sesión con éxito.<br>2. Cerrar y reabrir el navegador.<br>3. Verificar sesión activa. | El usuario permanece autenticado si seleccionó "Recordar". |