**Prioridad:** Media

## 1. Descripción
Permite a los usuarios revisar el historial completo de todas sus apuestas realizadas, incluyendo detalles y estados.

## 2. Objetivos de Prueba
- Verificar que se muestre el historial completo de apuestas.
- Validar la precisión de la información de cada apuesta en el historial.
- Asegurar que el historial esté correctamente filtrado y ordenado.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU12-1  | Visualización del historial completo de apuestas | Usuario autenticado con apuestas | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de apuestas.<br>3. Revisar la lista completa. | Se muestran todas las apuestas realizadas con detalles completos (fecha, evento, monto, estado). |
| CU12-2  | Filtrado de historial por rango de fechas    | Usuario con múltiples apuestas | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de apuestas.<br>3. Aplicar filtro por rango de fechas.<br>4. Aplicar el filtro. | Solo se muestran las apuestas dentro del rango de fechas especificado. |
| CU12-3  | Filtrado de historial por tipo de apuesta    | Usuario con diferentes tipos de apuestas | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de apuestas.<br>3. Seleccionar tipo de apuesta.<br>4. Aplicar el filtro. | Solo se muestran las apuestas del tipo seleccionado.    |
| CU12-4  | Ordenar historial de apuestas por monto      | Usuario con múltiples apuestas | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de apuestas.<br>3. Seleccionar opción de ordenamiento por monto.<br>4. Aplicar el ordenamiento. | Las apuestas se ordenan correctamente por monto, ya sea ascendente o descendente. |
| CU12-5  | Visualización del historial en dispositivos móviles | Usuario con apuestas realizadas | 1. Iniciar sesión desde un dispositivo móvil.<br>2. Navegar a la sección de historial de apuestas.<br>3. Revisar la visualización. | El historial de apuestas se muestra correctamente y es fácil de navegar en dispositivos móviles. |