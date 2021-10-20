## Visualizar visitas generadas
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Eliana A - 27/04/2021|
|Nombre|Visualizar visitas generadas|
|Descripción| Seleccionar la opción Visualizar Visitas en la vista 1. Visualizar mediante una tabla, las visitas que se han generado, éstas tendrán un identificador de visita el cual será utilizado para eliminar y modificar visitas. Se debe poder filtrar de manera general, por dia, hora, cliente, o técnico asignado. La tabla muestra los datos de Id visita, inconveniente, Id Técnico (Contiene su identificación, nombres y apellidos), día, hora, cliente(contiene sus nombres y apellidos), teléfono, dirección y vivienda. Y permite generar un reporte si el usuario lo desea|
|Datos entrada|Datos persistentes en la tabla citas de la base de datos|
|Datos salida|N/A|
|Requerimiento base|RF_003|
|Precondiciones|Tener visitas generadas previamente para ser modificadas o eliminadas|
|PostCondiciones| Datos de visita modificados o en su defecto visita eliminada|
|Mockup|Para llegar a esta ventana deberá seleccionar el botón Visualizar visitas del menú principal![CU3](https://user-images.githubusercontent.com/79289654/116299860-d14cbc00-a763-11eb-8702-0b1a67c3c7f8.png))|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Seleccionar la visita a eliminar o modificar|   |
|2. Seleccionar la acción que desea realizar|3. Validar que el Id de visita exista|
|4. Al seleccionar modificar|5. volver a la interfaz de agendar visita|
||6. Persistir la información almacenada y mostrarla en pantalla|
|7.Modificar los campos necesarios de la visita |8. Persistir la información y almacenarla nuevamente|
|9.Al seleccionar eliminar|10. Persistir la información y mostrar un mensaje de confirmación "Desea eliminar la visita"|
|11.Confirmar la acción|12. Eliminar los datos de la visita de la base de datos en donde estaban almacenados|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|3. El Id de visita debe existir| 3.1 El Id de visita no es correcto|
|| 3.2 Mensaje en pantalla "Ingresar un Id de visita válido"|
||3.3 Devolver a la pantalla para llenar correctamente el Id de visita|