**Prioridad:** Alta

## 1. Descripción
Permite a los usuarios agregar saldo a su cuenta para realizar apuestas o transacciones.

## 2. Objetivos de Prueba
- Verificar la funcionalidad de agregar saldo.
- Validar la integración con métodos de pago.
- Asegurar la actualización correcta del saldo del usuario.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU04-1  | Ingreso de saldo exitoso con tarjeta válida  | Usuario autenticado       | 1. Navegar a la sección de ingreso de saldo.<br>2. Seleccionar método de pago (tarjeta).<br>3. Ingresar detalles de la tarjeta válidos.<br>4. Ingresar monto.<br>5. Confirmar la transacción. | Saldo actualizado correctamente y mensaje de confirmación. |
| CU04-2  | Ingreso de saldo fallido por fondos insuficientes | Usuario autenticado       | 1. Navegar a la sección de ingreso de saldo.<br>2. Seleccionar método de pago.<br>3. Ingresar detalles de la tarjeta con fondos insuficientes.<br>4. Ingresar monto.<br>5. Intentar confirmar la transacción. | Mensaje de error indicando fondos insuficientes.        |
| CU04-3  | Ingreso de saldo fallido con tarjeta inválida | Usuario autenticado       | 1. Navegar a la sección de ingreso de saldo.<br>2. Seleccionar método de pago.<br>3. Ingresar detalles de una tarjeta inválida.<br>4. Ingresar monto.<br>5. Intentar confirmar la transacción. | Mensaje de error indicando datos de tarjeta inválidos.  |
| CU04-4  | Ingreso de saldo con monto mínimo no cumplido | Usuario autenticado       | 1. Navegar a la sección de ingreso de saldo.<br>2. Seleccionar método de pago.<br>3. Ingresar detalles de la tarjeta.<br>4. Ingresar un monto por debajo del mínimo permitido.<br>5. Intentar confirmar la transacción. | Mensaje de error indicando el monto mínimo requerido.   |
| CU04-5  | Ingreso de saldo con método de pago alternativo | Usuario autenticado       | 1. Navegar a la sección de ingreso de saldo.<br>2. Seleccionar un método de pago alternativo (e.g., PayPal).<br>3. Completar la información requerida.<br>4. Ingresar monto.<br>5. Confirmar la transacción. | Saldo actualizado correctamente y mensaje de confirmación. |