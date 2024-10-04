**Prioridad:** Media

## 1. Descripción
Permite a los usuarios visualizar el historial completo de sus transacciones financieras dentro de la plataforma.

## 2. Objetivos de Prueba
- Verificar que el historial de transacciones se muestre correctamente.
- Validar la precisión de la información mostrada.
- Asegurar que solo el usuario autenticado pueda ver su propio historial.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU05-1  | Visualización del historial completo         | Usuario autenticado con transacciones | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de transacciones.<br>3. Revisar la lista de transacciones. | Se muestran todas las transacciones con detalles correctos (fecha, monto, tipo). |
| CU05-2  | Filtrado de transacciones por fecha          | Usuario autenticado con transacciones | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de transacciones.<br>3. Aplicar filtro por rango de fechas.<br>4. Aplicar el filtro. | Solo se muestran transacciones dentro del rango de fechas especificado. |
| CU05-3  | Filtrado de transacciones por tipo           | Usuario autenticado con transacciones | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de transacciones.<br>3. Seleccionar tipo de transacción (e.g., ingreso, apuesta).<br>4. Aplicar el filtro. | Solo se muestran transacciones del tipo seleccionado.   |
| CU05-4  | Paginación en el historial de transacciones  | Usuario con muchas transacciones | 1. Iniciar sesión.<br>2. Navegar a la sección de historial de transacciones.<br>3. Navegar a través de las diferentes páginas. | La paginación funciona correctamente, mostrando las transacciones divididas en páginas. |
| CU05-5  | Visualización del historial en dispositivos móviles | Usuario autenticado con transacciones | 1. Iniciar sesión desde un dispositivo móvil.<br>2. Navegar a la sección de historial de transacciones.<br>3. Revisar la visualización. | El historial se muestra correctamente y es fácil de navegar en dispositivos móviles. |