- **Permitir la realización de operaciones de alta, baja y modificación sobre una base de datos tanto para la gestión de vuelos como para la gestión de hoteles a los empleados de la agencia que se encuentren **AUTENTICADOS**. Las operaciones de lectura deben estar disponibles tanto para empleados autenticados como para público en general (usuarios)***

* Métodos **GET, POST, PUT y DELETE**

* **Paths Hoteles:**

  * **POST: createHotel
 ```bash
http://localhost:8080/agency/hotels/new
 ```

```json
{
  "hotelCode": "AR-0002",
  "name": "Atlantis Resort",
  "city": "Miami",
  "roomType": "DOBLE",
  "ratePerNight": 630,
  "dateFrom": "2024-02-10",
  "dateTo": "2024-03-20"
}
```
En caso de no estar autenticado

![image](https://github.com/user-attachments/assets/4fd25337-cd66-4d28-a0f4-d9d42dad6208)


  * PUT:
 ```bash
http://localhost:8080/agency/hotels/edit/{id}
 ```
```json
{
  "hotelCode": "HTL-54321",
  "name": "Hotel Sunrise",
  "city": "Barcelona",
  "roomType": "SUITE",
  "ratePerNight": 200.00,
  "dateFrom": "2024-07-01",
  "dateTo": "2024-07-20"
}

```
En caso de no estar autenticado

![image](https://github.com/user-attachments/assets/4fd25337-cd66-4d28-a0f4-d9d42dad6208)

Si se intenta modificar un id que no existe 

![image](https://github.com/user-attachments/assets/0ad839fa-eb46-4c24-88c1-42de690447c6)



  * DELETE:
 ```bash
http://localhost:8080/agency/hotels/delete/{id}
 ```
En caso de no estar autenticado

![image](https://github.com/user-attachments/assets/4fd25337-cd66-4d28-a0f4-d9d42dad6208)

Si se introduce un id que no existe en la base de datos

![image](https://github.com/user-attachments/assets/63a02002-4bac-4533-b427-3026b1d5abfb)

![image](https://github.com/user-attachments/assets/4cd85990-46c2-44cf-992b-b10e1fa2026b)

  * GET: findHotelById
 ```bash
http://localhost:8080/agency/hotels/{id}
 ```
Si lo encuentra lo devuelve con un status 200 OK

![image](https://github.com/user-attachments/assets/0303d672-376c-4ade-8987-f16b5d756dda)

Si no lo encuentra

![image](https://github.com/user-attachments/assets/47cb9b6f-0c7c-48f2-98ef-435f7eb2b348)

  * GET: 1.getAllHotels
 ```bash
http://localhost:8080/agency/hotels
 ```
Devuelve la lista de los hoteles

![image](https://github.com/user-attachments/assets/a6d3c02a-b297-46cf-b618-f8d3361273d7)


* **Paths Vuelos:**
  * **POST: /agency**/flights/new
  * PUT: /agency/**flights**/edit/{id}
  * DELETE: /agency/**flights**/delete/{id}
  * GET: /agency/**flights**/{id} → Vuelo en particular
  * GET: /agency/**flights →** Todos los vuelos