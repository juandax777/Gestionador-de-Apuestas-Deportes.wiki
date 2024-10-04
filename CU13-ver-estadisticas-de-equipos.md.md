**Prioridad:** Baja

## 1. Descripción
Permite a los usuarios consultar estadísticas detalladas de los equipos participantes en los eventos deportivos.

## 2. Objetivos de Prueba
- Verificar que se muestren estadísticas precisas y actualizadas de los equipos.
- Validar la correcta presentación de datos estadísticos.
- Asegurar que las estadísticas sean accesibles y comprensibles para los usuarios.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU13-1  | Visualización de estadísticas básicas de un equipo | Equipos con estadísticas disponibles | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Ver detalles del equipo.<br>5. Revisar las estadísticas básicas. | Se muestran estadísticas básicas como victorias, derrotas, empates, puntos, etc. |
| CU13-2  | Visualización de estadísticas avanzadas de un equipo | Equipos con estadísticas avanzadas | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Ver detalles del equipo.<br>5. Revisar las estadísticas avanzadas (e.g., rendimiento por temporada, jugadores destacados). | Se muestran estadísticas avanzadas con gráficos y tablas descriptivas. |
| CU13-3  | Comparación de estadísticas entre dos equipos | Dos equipos con estadísticas disponibles | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Seleccionar dos equipos.<br>5. Comparar sus estadísticas. | Se muestran las estadísticas de ambos equipos lado a lado para facilitar la comparación. |
| CU13-4  | Actualización de estadísticas en tiempo real | Equipos con eventos en curso | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento en curso.<br>4. Revisar las estadísticas actualizadas en tiempo real. | Las estadísticas se actualizan en tiempo real conforme avanza el evento. |
| CU13-5  | Visualización de estadísticas en dispositivos móviles | Equipos con estadísticas disponibles | 1. Iniciar sesión desde un dispositivo móvil.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento.<br>4. Ver detalles y estadísticas del equipo. | Las estadísticas se muestran correctamente y son fáciles de interpretar en dispositivos móviles. |