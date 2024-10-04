**Prioridad:** Alta

## 1. Descripción
Calcula las posibles ganancias de una apuesta basada en el monto apostado y las probabilidades del evento.

## 2. Objetivos de Prueba
- Verificar que el cálculo de ganancias sea preciso.
- Validar la correcta aplicación de las probabilidades.
- Asegurar que el sistema actualice correctamente las ganancias en caso de apuestas ganadas.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU11-1  | Cálculo de ganancias con probabilidades estándar | Usuario configuró una apuesta | 1. Configurar una apuesta con monto específico y probabilidades definidas.<br>2. Confirmar la apuesta.<br>3. Finalizar el evento con resultado favorable.<br>4. Ejecutar el cálculo de ganancias. | Las ganancias se calculan correctamente (monto x probabilidad) y se acreditan al saldo del usuario. |
| CU11-2  | Cálculo de ganancias con probabilidades decimales | Usuario configuró una apuesta | 1. Configurar una apuesta con monto específico y probabilidades decimales.<br>2. Confirmar la apuesta.<br>3. Finalizar el evento con resultado favorable.<br>4. Ejecutar el cálculo de ganancias. | Las ganancias se calculan correctamente con probabilidades decimales y se acreditan al saldo del usuario. |
| CU11-3  | Cálculo de ganancias con apuestas múltiples  | Usuario configuró múltiples apuestas | 1. Configurar varias apuestas.<br>2. Confirmar todas las apuestas.<br>3. Finalizar los eventos.<br>4. Ejecutar el cálculo de ganancias. | Cada apuesta gana sus respectivas ganancias correctamente calculadas y se acreditan al saldo del usuario. |
| CU11-4  | Cálculo de ganancias fallido por datos erróneos | Apuesta con datos erróneos | 1. Configurar una apuesta con probabilidades inválidas.<br>2. Confirmar la apuesta.<br>3. Finalizar el evento.<br>4. Intentar calcular las ganancias. | El sistema detecta los datos erróneos y muestra un mensaje de error sin acreditar ganancias. |
| CU11-5  | Cálculo de ganancias en dispositivos móviles | Usuario con apuestas ganadas | 1. Iniciar sesión desde un dispositivo móvil.<br>2. Finalizar un evento.<br>3. Ejecutar el cálculo de ganancias.<br>4. Verificar el saldo. | Las ganancias se calculan y acreditan correctamente en dispositivos móviles, y el saldo se actualiza adecuadamente. |