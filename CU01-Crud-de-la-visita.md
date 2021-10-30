## Crud Visitas
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Eliana A - 27/04/2021|
|Nombre|Crear, Modificar y Eliminar Visitas|
|Descripción| Seleccionar la opción Agendar visita en la vista 1. Para almacenar la información  de la visita es necesario tener los datos del técnico como sus nombres, apellidos e identificación, la descripción del inconveniente técnico, los datos del cliente como sus nombres, apellidos, teléfono, dirección y tipo de vivienda, el dia y la hora de la visita. Los  datos de los técnicos serán mostrados previamente en una lista desplegable y serán fijos. Al guardar la visita  se debe mostrar el mensaje de "Visita generada", al modificarla se debe mostrar el mensaje de "Visita Modificada" o al ser eliminada se debe mostrar el mensaje de "Visita Eliminada"|
|Datos entrada|  Descripción del inconveniente, datos del técnico (nombres, apellidos e identificación), datos del cliente ( nombres, apellidos, teléfono, dirección y tipo de vivienda), día y hora de la visita, id de la visita en caso de que exista|
|Datos salida|La visita generada, modificada o eliminada|
|Requerimiento base|RF_002|
|Precondiciones|Cargar previamente la lista de los técnicos disponibles, los días y horas disponibles para agendar las visitas|
|PostCondiciones| Visita almacenada, modificada o eliminada de la base de datos|
|Mockup|Para llegar a esta ventana deberá seleccionar el botón agendar visita  del menú principal![CU2](https://user-images.githubusercontent.com/79289654/116297233-ac0a7e80-a760-11eb-9014-455ac6272d5b.png)|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Registrar los datos de entrada|   |
|2. Hacer click en el botón guardar visita|3. Validar que ningún campo este vacío|
||4. Persistir la información y devolver el mensaje de éxito|
||5. Mostrar en pantalla el mensaje de visita agendada|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|3. Los campos no están vacios| 3.1 No se diligenciaron los campos correctamente|
|| 3.2 Mensaje en pantalla "Todos los campos deben estar llenos"|
||3.3 Devolver a la pantalla para llenar correctamente los campos|
