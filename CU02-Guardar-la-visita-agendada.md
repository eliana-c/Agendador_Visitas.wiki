## Guardar la visita agendada
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Eliana A - 27/04/2021|
|Nombre|Guardar la visita agendada|
|Descripción| Persistir la información de los datos del técnico, la descripción del inconveniente técnico, los datos del cliente, el dia y la hora de la visita. Los técnicos serán mostrados previamente en una lista desplegable y serán fijos. Al guardar la visita  se debe mostrar el mensaje de "Visita generada".|
|Datos entrada|  Descripción del inconveniente, datos del técnico, datos del cliente, día y hora de la visita|
|Datos salida|N/A|
|Requerimiento base|RF_002|
|Precondiciones|Cargar previamente la lista de los técnicos disponibles, los días y horas disponibles para agendar las visitas|
|PostCondiciones| Tener almacenada previamente una visita|
|Mockup|![CU2](https://user-images.githubusercontent.com/79289654/116297233-ac0a7e80-a760-11eb-9014-455ac6272d5b.png)
|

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
