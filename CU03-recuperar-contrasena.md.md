**Prioridad:** Media

## 1. Descripción
Permite a los usuarios recuperar o restablecer su contraseña en caso de olvido.

## 2. Objetivos de Prueba
- Verificar el proceso de recuperación de contraseña.
- Validar la seguridad del enlace de restablecimiento.
- Asegurar la notificación al usuario.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU03-1  | Solicitud de recuperación de contraseña exitosa | Usuario registrado        | 1. Navegar a la página de inicio de sesión.<br>2. Hacer clic en "Olvidé mi contraseña".<br>3. Ingresar el email registrado.<br>4. Enviar solicitud. | Recibo de email con enlace para restablecer la contraseña. |
| CU03-2  | Solicitud de recuperación con email no registrado | Ninguna                   | 1. Navegar a la página de recuperación de contraseña.<br>2. Ingresar un email no registrado.<br>3. Enviar solicitud. | Mensaje indicando que el email no está registrado.      |
| CU03-3  | Restablecimiento de contraseña con enlace válido | Usuario ha solicitado recuperación | 1. Recibir el email de recuperación.<br>2. Hacer clic en el enlace.<br>3. Ingresar una nueva contraseña válida.<br>4. Confirmar la contraseña.<br>5. Enviar formulario. | Contraseña actualizada exitosamente y redirección al inicio de sesión. |
| CU03-4  | Restablecimiento de contraseña con enlace expirado | Enlace de recuperación expirado | 1. Intentar restablecer la contraseña usando un enlace expirado.<br>2. Ingresar una nueva contraseña.<br>3. Enviar formulario. | Mensaje indicando que el enlace ha expirado y opción de solicitar uno nuevo. |
| CU03-5  | Restablecimiento de contraseña con contraseñas que no coinciden | Usuario ha solicitado recuperación | 1. Acceder al enlace de restablecimiento.<br>2. Ingresar nueva contraseña.<br>3. Ingresar una contraseña de confirmación diferente.<br>4. Enviar formulario. | Mensaje de error indicando que las contraseñas no coinciden. |