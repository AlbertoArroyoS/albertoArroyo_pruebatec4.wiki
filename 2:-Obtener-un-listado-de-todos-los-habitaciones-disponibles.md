- **Obtener un listado de todos los habitaciones disponibles en un determinado rango de fechas y según el destino seleccionado**

Método **GET**

```
http://localhost:8080/agency/hotels/rooms?dateFrom=20/02/2024&dateTo=25/02/2024&destination=Barcelona
```
Si encuentra alguno devuelve estatus 200 OK y muestra la lista

![image](https://github.com/user-attachments/assets/d3fe0c33-195a-430f-ad14-39d677369a0e)

En caso de no encontrar ningún hotel con esos parámetros devuelve un 404 Not found

![image](https://github.com/user-attachments/assets/57ab0038-8eb8-4656-a7f2-b2881c1ffbf1)

