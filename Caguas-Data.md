__Routes List__

* TRANSCRIOLLO Caguas - Aguas Buenas  
* TRANSCRIOLLO Caguas - Bo. Beatriz
* TRANSCRIOLLO Caguas - Bo. Borinquen  
* TRANSCRIOLLO Caguas - Bo. Cañaboncito  
* TRANSCRIOLLO Caguas - Bo. Guavate  
* TRANSCRIOLLO Caguas - Bo. La Mesa, Bo. La Barra
* TRANSCRIOLLO Caguas - Bo. Navarro  
* TRANSCRIOLLO Caguas - Bo. Tomas de Castro I  
* TRANSCRIOLLO Caguas - Bo. Tomas de Castro II  
* TRANSCRIOLLO Caguas - Bo.Hormigas
* TRANSCRIOLLO Caguas - Centro Medico  
* TRANSCRIOLLO Caguas - Cidra  
* TRANSCRIOLLO Caguas - Gurabo  
* TRANSCRIOLLO Caguas - Hospital Regional  
* TRANSCRIOLLO Caguas - Juncos  
* TRANSCRIOLLO Caguas - Parcelas Las Carolinas  
* TRANSCRIOLLO Caguas - Res. Bairoa  
* TRANSCRIOLLO Caguas - Res. Catellón Delgado  
* TRANSCRIOLLO Caguas - San Lorenzo  
* TRANSCRIOLLO Caguas - Turabo Arriba  
* TRANSCRIOLLO Caguas - Urb. Bonneville  
* TRANSCRIOLLO Caguas - Urb. Caguas Norte, Plaza Centro  
* TRANSCRIOLLO Caguas - Urb. Caguax  
* TRANSCRIOLLO Caguas - Urb. Mariolga, HIMA  
* TRANSCRIOLLO Caguas - Urb. Turabo Gardens  
* TRANSCRIOLLO Caguas - Urb. Valle Tolima, Las Catalinas Mall  
* TRANSCRIOLLO Caguas - Urb. Villa Blanca, Urb. Santa Juana  
* TRANSCRIOLLO Caguas - Villa Esperanza
* TRANSCRIOLLO Caguas - Villas del Rey  
* TRANSCRIOLLO Caguas a Villas de Castro  
* TRANSCRIOLLO Caguas-Bo. San Salvador

```
El programa se llama Transcriollo. Las paradas no son especificas, ellos
paran donde los clientes le indiquen. Las salidas del terminal son de cada
15 minutos algunas rutas y otras 30 minutos.

```
___
####Vehicle List

356612021292984 Corporacion- Ruta Aguas Buenas-12522-01839-TC-Torres Alamo,
Pedro
356612021334935 Asociacion-RUTA DE GURABO-10-0001-00316-TC-Ortíz Rivera,
Jose
356612021342417 Asociacion- Ruta Centro Medico-13319-00325-TC-Martinez
Arroyo, Juan





___
###Data layout definition

`REV011847280999+1827473-0659651101731632;ID=356612021334935`

__<small>
REV`01` `1847` `2` `80999` `+1827473` `-065965110` `173` `163` `2` ;`ID=356612021334935`
</small>__

```
01: Event index. Range 0-99.
1847: Number of weeks since 00:00 AM January 6, 1980.
2: Day of week. From 0 to 6 where 0 is Sunday.
80999: Time of the generated report. Seconds since 00:00 of the current date.
1827473: WGS-84 Latitude. It does include the sign: Positive for north. EEE represents a value in degrees and FFFFF parts of a degree in decimals.
065965110: WGS-84 Longitude. It does include the sign: Positive for east. GGGG represents a value in degrees and HHHHHparts of a degree in decimals.
173: Vehicle velocity in mph.
163: Vehicle heading, in degrees from North increasing eastwardly.
2: Position fix mode:
0: 2D GPS
1: 3D GPS
2: 2D DGPS
3: 3D DGPS
9: Unknown
L: Age of data used for the report:
0: Not available
1: Older than 10 seconds
2: Fresh, less than 10 seconds
9: GPS Failure
ID=356612021334935: Vehicle ID

```


####Event index codes description

* 00 - Posición vehículo detenido
* 01 - Posición vehículo en movimiento
* 02 - Encendido del vehículo
* 03 - Apagado del vehículo
* 04 - No se estará utilizando
* 05 - No se estará utilizando
* 06 - No se estará utilizando
* 07 - No se estará utilizando
* 08 - Perdida de corriente del GPS
* 09 - No se estará utilizando
* 10 - Re-conexión de batería del GPS
* 11 - Detenido con el motor encendido por 10 minutos.

Sample data

```
>REV011847280999+1827473-0659651101731632;ID=356612021334935<
>REV011847281004+1827487-0659653201226632;ID=356612021334935<
>REV011847281012+1827479-0659657101228832;ID=356612021334935<
>REV011847281032+1827577-0659665201527432;ID=356612021334935<
>REV011847281043+1827547-0659671301328532;ID=356612021334935<
>REV011847281053+1827580-0659675501227132;ID=356612021334935<
>REV011847281067+1827597-0659686401829832;ID=356612021334935<
>REV011847281092+1827708-0659701001534732;ID=356612021334935<
>REV011847281114+1827845-0659698701531932;ID=356612021334935<
>REV011847281126+1827887-0659705601633732;ID=356612021334935<
>REV011847281135+1827939-0659704001605332;ID=356612021334935<
>REV011847281144+1827970-0659700200801232;ID=356612021334935<
>REV011847281156+1828013-0659704901733532;ID=356612021334935<
>REV011847281166+1828069-0659705301203732;ID=356612021334935<
>REV011847281174+1828095-0659701701302832;ID=356612021334935<
>REV011847281183+1828130-0659705201527932;ID=356612021334935<
>REV011847281213+1828049-0659722501528432;ID=356612021334935<
>REV011847281218+1828073-0659724001502532;ID=356612021334935<
>REV011847281234+1828167-0659714201901132;ID=356612021334935<
 
```
