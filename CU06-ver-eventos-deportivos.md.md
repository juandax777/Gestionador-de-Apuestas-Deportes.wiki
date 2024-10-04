**Prioridad:** Alta

## 1. Descripción
Permite a los usuarios visualizar una lista de eventos deportivos disponibles para apostar.

## 2. Objetivos de Prueba
- Verificar que se muestren todos los eventos deportivos disponibles.
- Validar la precisión de la información de cada evento.
- Asegurar la correcta categorización y filtrado de eventos.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU06-1  | Visualización de la lista completa de eventos | Eventos deportivos disponibles | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Revisar la lista de eventos. | Se muestran todos los eventos deportivos con detalles como fecha, hora, equipos participantes. |
| CU06-2  | Filtrado de eventos por deporte              | Eventos deportivos disponibles | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un deporte específico (e.g., fútbol).<br>4. Aplicar el filtro. | Solo se muestran eventos del deporte seleccionado.      |
| CU06-3  | Ordenar eventos por fecha                    | Eventos deportivos disponibles | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar opción de ordenamiento por fecha.<br>4. Aplicar el ordenamiento. | Los eventos se ordenan correctamente por fecha.         |
| CU06-4  | Visualización de detalles de un evento específico | Evento deportivo disponible | 1. Iniciar sesión.<br>2. Navegar a la sección de eventos deportivos.<br>3. Seleccionar un evento específico.<br>4. Revisar los detalles del evento. | Se muestran todos los detalles del evento seleccionado (equipos, estadísticas, etc.). |
| CU06-5  | Visualización de eventos en dispositivos móviles | Eventos deportivos disponibles | 1. Iniciar sesión desde un dispositivo móvil.<br>2. Navegar a la sección de eventos deportivos.<br>3. Revisar la visualización. | La lista de eventos se muestra correctamente y es fácil de navegar en dispositivos móviles. |