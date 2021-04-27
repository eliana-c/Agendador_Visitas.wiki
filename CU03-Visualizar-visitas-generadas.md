## Visualizar visitas generadas
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Eliana A - 27/04/2021|
|Nombre|Visualizar visitas generadas|
|Descripción| Visualizar mediante una tabla, las visitas que se han generado, éstas tendrán un identificador de visita el cual será utilizado para eliminar y modificar visitas. Y si el usuario lo desea generar un reporte|
|Datos entrada|N/A|
|Datos salida|Identificador de visita|
|Requerimiento base|RF_003|
|Precondiciones|Tener visitas generadas previamente para ser modificadas o eliminadas|
|PostCondiciones| Datos de visita modificados o en su defecto visita eliminada|
|Mockup|![CU3](https://user-images.githubusercontent.com/79289654/116299860-d14cbc00-a763-11eb-8702-0b1a67c3c7f8.png))|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Seleccionar la visita a eliminar o modificar|   |
|2. Seleccionar la acción que desea realizar|3. Validar que el Id de visita exista|
|4. Al seleccionar modificar|4. Persistir la información almacenada y mostrarla en pantalla|
|5.Modificar los campos necesarios de la visita |6. Persistir la información y almacenarla nuevamente|
|6.Al seleccionar eliminar|6. Persistir la información y borrarla de la base de datos en la que se encuentra almacenada|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|3. El Id de visita debe existir| 3.1 El Id de visita no es correcto|
|| 3.2 Mensaje en pantalla "Ingresar un Id de visita válido"|
||3.3 Devolver a la pantalla para llenar correctamente el Id de visita|