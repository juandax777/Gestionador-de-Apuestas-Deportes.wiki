**Prioridad:** Media

## 1. Descripción
Permite a los usuarios visualizar una lista de todas las apuestas que han confirmado previamente.

## 2. Objetivos de Prueba
- Verificar que se muestren todas las apuestas confirmadas del usuario.
- Validar la precisión de la información de cada apuesta.
- Asegurar la correcta filtración y ordenamiento de las apuestas.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU09-1  | Visualización de todas las apuestas confirmadas | Usuario autenticado con apuestas | 1. Iniciar sesión.<br>2. Navegar a la sección de apuestas confirmadas.<br>3. Revisar la lista de apuestas. | Se muestran todas las apuestas confirmadas con detalles como fecha, evento, monto, estado. |
| CU09-2  | Filtrado de apuestas por estado              | Usuario con múltiples apuestas | 1. Iniciar sesión.<br>2. Navegar a la sección de apuestas confirmadas.<br>3. Seleccionar un estado específico (e.g., ganada, perdida).<br>4. Aplicar el filtro. | Solo se muestran apuestas que coinciden con el estado seleccionado. |
| CU09-3  | Ordenar apuestas por fecha                   | Usuario con múltiples apuestas | 1. Iniciar sesión.<br>2. Navegar a la sección de apuestas confirmadas.<br>3. Seleccionar opción de ordenamiento por fecha.<br>4. Aplicar el ordenamiento. | Las apuestas se ordenan correctamente por fecha.        |
| CU09-4  | Visualización de detalles de una apuesta confirmada | Usuario con apuestas confirmadas | 1. Iniciar sesión.<br>2. Navegar a la sección de apuestas confirmadas.<br>3. Seleccionar una apuesta específica.<br>4. Revisar los detalles de la apuesta. | Se muestran todos los detalles de la apuesta seleccionada, incluyendo resultados y ganancias si aplica. |
| CU09-5  | Visualización de apuestas en dispositivos móviles | Usuario con apuestas confirmadas | 1. Iniciar sesión desde un dispositivo móvil.<br>2. Navegar a la sección de apuestas confirmadas.<br>3. Revisar la visualización. | La lista de apuestas se muestra correctamente y es fácil de navegar en dispositivos móviles. |