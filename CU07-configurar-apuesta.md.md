**Prioridad:** Alta

## 1. Descripción
Permite a los usuarios configurar los detalles de una apuesta, incluyendo la selección de eventos y montos.

## 2. Objetivos de Prueba
- Verificar que los usuarios puedan seleccionar eventos y configurar apuestas correctamente.
- Validar la precisión en el cálculo de posibles ganancias.
- Asegurar que se respeten los límites de apuesta establecidos.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU07-1  | Configurar apuesta exitosa                   | Usuario autenticado con saldo suficiente | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Elegir una opción de apuesta.<br>5. Ingresar el monto de la apuesta.<br>6. Confirmar la configuración de la apuesta. | La apuesta se configura correctamente y se muestra un resumen de la apuesta. |
| CU07-2  | Configurar apuesta fallida por saldo insuficiente | Usuario autenticado con saldo insuficiente | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Elegir una opción de apuesta.<br>5. Ingresar un monto superior al saldo disponible.<br>6. Intentar confirmar la apuesta. | Mensaje de error indicando saldo insuficiente para realizar la apuesta. |
| CU07-3  | Configurar apuesta con monto mínimo no cumplido | Usuario autenticado       | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Elegir una opción de apuesta.<br>5. Ingresar un monto por debajo del mínimo permitido.<br>6. Intentar confirmar la apuesta. | Mensaje de error indicando el monto mínimo requerido para apostar. |
| CU07-4  | Configurar apuesta con selección múltiple    | Usuario autenticado       | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar múltiples eventos u opciones.<br>4. Ingresar el monto total de la apuesta.<br>5. Confirmar la configuración. | La apuesta múltiple se configura correctamente con la suma de los montos distribuidos según las selecciones. |
| CU07-5  | Configurar apuesta con método de apuesta específico | Usuario autenticado       | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Elegir un método de apuesta (e.g., apuesta en vivo).<br>5. Ingresar el monto.<br>6. Confirmar la apuesta. | La apuesta se configura correctamente según el método seleccionado. |