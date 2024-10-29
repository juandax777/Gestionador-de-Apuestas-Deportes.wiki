.| **Código** | **Descripción** | **Rol** | **Usuario Funcional** |
|------------|-----------------|---------|-----------------------|
| **RQ-01**  | El sistema debe permitir a los usuarios registrarse proporcionando nombre, correo electrónico y contraseña, garantizando que el correo electrónico sea único por usuario. | @Administrador | Usuario |
| **RQ-02**  | Los usuarios registrados deben poder iniciar sesión en la plataforma utilizando su correo electrónico y contraseña, con autenticación segura y cifrado de contraseñas. | @Administrador | Usuario |
| **RQ-03**  | El sistema debe permitir a los usuarios recuperar su contraseña en caso de olvido, utilizando su correo electrónico o autenticación de dos factores. | @Administrador | Usuario |
| **RQ-04**  | Los usuarios deben poder ingresar saldo seleccionando un banco de una lista disponible e introduciendo el monto deseado. | @Usuario | Usuario |
| **RQ-05**  | Después de ingresar el monto, el sistema debe confirmar la transacción y actualizar el saldo en la cuenta del usuario. | @Usuario | Usuario |
| **RQ-06**  | Los usuarios deben tener acceso a un historial detallado de todas las transacciones de saldo realizadas. | @Usuario | Usuario |
| **RQ-07**  | El sistema debe mostrar una lista de eventos deportivos, permitiendo a los usuarios navegar y seleccionar eventos por equipos, ligas y horarios. | @Usuario | Usuario |
| **RQ-08**  | Los usuarios deben poder configurar sus apuestas seleccionando el tipo de apuesta (ganador del partido, número de goles, etc.) y el monto a apostar. | @Usuario | Usuario |
| **RQ-09**  | El sistema debe solicitar confirmación de la apuesta antes de registrarla en el perfil del usuario. | @Usuario | Usuario |
| **RQ-10**  | Las apuestas confirmadas deben quedar registradas en el perfil del usuario, permitiendo el seguimiento de su progreso. | @Usuario | Usuario |
| **RQ-11**  | La plataforma debe estar integrada con APIs de resultados deportivos para actualizar en tiempo real los eventos y las apuestas. | @Administrador | Sistema |
| **RQ-12**  | El sistema debe calcular automáticamente las ganancias o pérdidas de las apuestas basadas en las cuotas y resultados, y reflejar estos cambios en el saldo del usuario. | @Sistema | Usuario |
| **RQ-13**  | Las cuotas de los eventos deportivos deben actualizarse en tiempo real según las probabilidades y factores externos. | @Administrador | Sistema |
| **RQ-14**  | Los usuarios deben poder visualizar un historial detallado de todas sus apuestas pasadas, incluyendo eventos, montos, cuotas y resultados. | @Usuario | Usuario |
| **RQ-15**  | La plataforma debe ofrecer estadísticas sobre equipos y eventos para ayudar a los usuarios a tomar decisiones informadas en sus futuras apuestas. | @Usuario | Usuario |
| **RQ-16**  | Todos los datos personales y financieros de los usuarios deben estar encriptados, tanto en tránsito como en reposo. | @Administrador | Sistema |
| **RQ-17**  | Implementar autenticación de dos factores (2FA) opcional para mejorar la seguridad de las cuentas de los usuarios. | @Administrador | Usuario |
| **RQ-18**  | El sistema debe contar con mecanismos para monitorear actividades sospechosas y notificar al usuario de cualquier acceso inusual. | @Administrador | Sistema |
