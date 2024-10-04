**Prioridad:** Alta

## 1. Descripción
Permite al sistema actualizar el estado de las apuestas (e.g., ganada, perdida) una vez finalizado el evento deportivo.

## 2. Objetivos de Prueba
- Verificar que el estado de las apuestas se actualice correctamente según el resultado del evento.
- Validar que las ganancias se calculen y acrediten adecuadamente.
- Asegurar la notificación al usuario sobre el cambio de estado.

## 3. Casos de Prueba

| ID      | Descripción                                  | Precondiciones           | Pasos                                                                                          | Resultado Esperado                                     |
|---------|----------------------------------------------|--------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| CU10-1  | Actualización automática de apuesta ganada   | Evento deportivo finalizado y apuesta ganada | 1. Finalizar el evento deportivo.<br>2. Ejecutar el proceso de actualización de apuestas.<br>3. Verificar el estado de la apuesta. | La apuesta se marca como ganada y las ganancias se acreditan al saldo del usuario. |
| CU10-2  | Actualización automática de apuesta perdida  | Evento deportivo finalizado y apuesta perdida | 1. Finalizar el evento deportivo.<br>2. Ejecutar el proceso de actualización de apuestas.<br>3. Verificar el estado de la apuesta. | La apuesta se marca como perdida y no se acreditan ganancias. |
| CU10-3  | Actualización manual de estado de apuesta    | Administrador autorizado  | 1. Iniciar sesión como administrador.<br>2. Navegar a la sección de gestión de apuestas.<br>3. Seleccionar una apuesta.<br>4. Cambiar su estado.<br>5. Guardar cambios. | El estado de la apuesta se actualiza correctamente y el usuario es notificado. |
| CU10-4  | Verificación de no actualización de apuestas abiertas | Evento deportivo en curso | 1. Finalizar un evento deportivo sin cerrar.<br>2. Ejecutar el proceso de actualización de apuestas.<br>3. Verificar las apuestas relacionadas. | Las apuestas de eventos en curso no se actualizan hasta que el evento finalice. |
| CU10-5  | Notificación al usuario sobre el cambio de estado | Apuesta actualizada       | 1. Actualizar el estado de una apuesta.<br>2. Verificar la notificación enviada al usuario. | El usuario recibe una notificación informando el cambio de estado de su apuesta. |