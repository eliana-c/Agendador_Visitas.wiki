## Generar reporte
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Eliana A - 27/04/2021|
|Nombre|Generar reporte de las visitas generadas|
|Descripción| Generar un reporte que contenga la información correspondiente a los datos del técnico, el cliente y la visita generada, opcionalmente puede tener comentarios o novedades de la misma. |
|Datos entrada|Id de visita al que se le desea generar el reporte|
|Datos salida|N/A|
|Requerimiento base|RF_004|
|Precondiciones|Id visita, se realizo o no la visita y opcionalmente observaciones|
|PostCondiciones|N/A|
|Mockup|![CU4](https://user-images.githubusercontent.com/79289654/116302764-335af080-a767-11eb-87cc-e54d02698504.png)|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Seleccionar la opción generar reporte|   |
||2.Digirir a la interfaz para generar el reporte|
|3. Ingresar el Id de la visita, si se realizo o no la visita y opcionalmente observaciones|4. Persistir la información |
||5. Mostrar un mensaje de confirmación en pantalla|
| |6. Generar y almacenar el reporte en una ruta especifica|



### Excepciones
|Paso|Solución|
|--------|------------------------|
|3. El Id de visita debe existir| 3.1 El Id de visita no es correcto|
|| 3.2 Mensaje en pantalla "Ingresar un Id de visita válido"|
||3.3 Devolver a la pantalla para llenar correctamente el Id de visita|