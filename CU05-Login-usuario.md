## Login Usuario
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Eliana A - 27/04/2021|
|Nombre|Obtener estadísticas de las visitas agendadas|
|Descripción|Obtener estadísticas de las visitas agendadas, en el se debe mostrar que porcentaje se ha marcado como realizado y que porcentaje como no realizado|
|Datos entrada|Visitas realizadas y visitas no realizadas|
|Datos salida|Las estadísticas de las visitas realizadas|
|Requerimiento base|RF_005|
|Precondiciones|Cargar las visitas que se han realizado y las que no|
|PostCondiciones|N/A|
|Mockup|![CU5](![CU05](https://user-images.githubusercontent.com/79289654/138201886-a95022a2-a6ae-4c4f-856d-ec2df00f3e74.png)
)|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Seleccionar la opción generar estadísticas|2.Mostrar el grafico estadístico generado|
| |3.Almacenarla estadística generada en una ruta especifica|



### Excepciones
|Paso|Solución|
|--------|------------------------|
|2. Mostrar el grafico estadístico generado| 2.1 Debe existir la información de loas visitas que se han realizado o no|
|| Mostrar el mensaje en pantalla "No hay datos para generar las estadísticas"|
