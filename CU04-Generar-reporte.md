## Generar reporte
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Eliana A - 27/04/2021|
|Nombre|Generar reporte de las visitas generadas|
|Descripción| Seleccionar la opción Generar reporte en la vista 3. Generar un reporte que contenga la información correspondiente a los datos del técnico como sus nombres, apellidos e identificación, datos del cliente como sus nombres, apellidos, teléfono, dirección y tipo de vivienda y datos de la visita generada como el identificador de la visita, el inconveniente el y día y la hora y si la visita fue realizada o no, opcionalmente puede tener comentarios o novedades de la misma. |
|Datos entrada|Datos del técnico (nombres, apellidos e identificación), datos del cliente (nombres, apellidos, teléfono, dirección y tipo de vivienda) y datos de la visita (identificador de la visita, el inconveniente el y día y la hora y si la visita fue realizada o no, opcionalmente puede tener comentarios o novedades de la misma)|
|Datos salida|Reporte generado|
|Requerimiento base|RF_004|
|Precondiciones|Tener una visita agendada previamente para realizar el respectivo reporte|
|PostCondiciones|N/A|
|Mockup|Para llegar a esta ventana deberá seleccionar el botón generar reporte del menú 3![CU4](https://user-images.githubusercontent.com/79289654/116302764-335af080-a767-11eb-87cc-e54d02698504.png) ![mockap2 png ](https://user-images.githubusercontent.com/79289654/118173010-acf30f80-b3f2-11eb-936f-9564d6d57b9c.png)
|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Digitar el Id de la visita, seleccionar si fue realizada o no y sus respectivos comentarios|   |
|2. Seleccionar el botón de generar reporte|3. Mostrar en pantalla la información relacionada al reporte generado de la visita|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|3. El Id de visita debe existir| 3.1 El Id de visita no es correcto|
|| 3.2 Mensaje en pantalla "Ingresar un Id de visita válido"|
||3.3 Devolver a la pantalla para llenar correctamente el Id de visita|