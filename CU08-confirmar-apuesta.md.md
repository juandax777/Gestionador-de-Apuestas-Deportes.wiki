**Prioridad:** Alta

## 1. Descripción
Permite a los usuarios confirmar y finalizar la apuesta configurada previamente.

## 2. Objetivos de Prueba
- Verificar que las apuestas configuradas puedan ser confirmadas correctamente.
- Validar la actualización del saldo tras la confirmación.
- Asegurar la generación correcta de identificadores de apuesta.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU08-1  | Confirmar apuesta configurada exitosamente   | Apuesta configurada       | 1. Revisar la apuesta configurada.<br>2. Confirmar la apuesta.<br>3. Verificar el saldo. | La apuesta se confirma, el saldo se actualiza correctamente y se genera un identificador único para la apuesta. |
| CU08-2  | Confirmar apuesta fallida por evento cerrado | Apuesta configurada para un evento cerrado | 1. Configurar una apuesta para un evento que ya ha finalizado.<br>2. Intentar confirmar la apuesta. | Mensaje de error indicando que el evento ya está cerrado y la apuesta no puede ser confirmada. |
| CU08-3  | Confirmar apuesta con información inconsistente | Apuesta configurada con datos erróneos | 1. Configurar una apuesta.<br>2. Modificar manualmente datos inconsistentes (e.g., monto negativo).<br>3. Intentar confirmar la apuesta. | Mensaje de error indicando datos inválidos para la apuesta. |
| CU08-4  | Confirmar apuesta en dispositivos móviles    | Apuesta configurada       | 1. Configurar una apuesta desde un dispositivo móvil.<br>2. Confirmar la apuesta.<br>3. Verificar el saldo y detalles de la apuesta. | La apuesta se confirma correctamente y la interfaz móvil refleja los cambios de manera adecuada. |
| CU08-5  | Confirmar apuesta con método de pago alternativo | Apuesta configurada       | 1. Configurar una apuesta.<br>2. Seleccionar un método de pago alternativo (e.g., PayPal).<br>3. Confirmar la apuesta.<br>4. Verificar la transacción. | La apuesta se confirma utilizando el método de pago alternativo y se actualiza el saldo correctamente. |