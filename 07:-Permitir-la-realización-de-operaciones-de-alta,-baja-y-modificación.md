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
Hotel creado correctamente

![image](https://github.com/user-attachments/assets/ddcb28f9-a4c5-42c3-84b4-c7a54ca52065)


Si el hotel ya existe. 409 Conflict

![image](https://github.com/user-attachments/assets/5827f2b6-edaa-463e-8643-aad009ed2ac0)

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

Se ha usado el borrado lógico, en caso de borrado el campo active pasa a false

En caso de no estar autenticado

![image](https://github.com/user-attachments/assets/4fd25337-cd66-4d28-a0f4-d9d42dad6208)

Si se introduce un id que no existe en la base de datos

![image](https://github.com/user-attachments/assets/63a02002-4bac-4533-b427-3026b1d5abfb)

![image](https://github.com/user-attachments/assets/4cd85990-46c2-44cf-992b-b10e1fa2026b)

Si el id que se quiere borrar tiene reservas activas salta la excepción

![image](https://github.com/user-attachments/assets/58a958c8-7799-4e1a-8f71-ca80753e5996)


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

  * **POST: createFlight
 ```bash
http://localhost:8080/agency/flights/new
 ```
```json
{
  "flightNumber": "BAMI-9999",
  "origin": "Ciudad Real",
  "destination": "Miami",
  "seatType": "Economy",
  "ratePerPerson": 950.00,
  "departureDate": "2024-02-10",
  "returnDate": "2024-02-15"
}
```

Vuelo creado correctamente

![image](https://github.com/user-attachments/assets/2465adde-1595-4b15-9535-d12ab31ea485)


En caso de no estar autenticado

![image](https://github.com/user-attachments/assets/4fd25337-cd66-4d28-a0f4-d9d42dad6208)

Si el vuelo ya existe. 409 Conflict

![image](https://github.com/user-attachments/assets/63087873-0d41-492c-a5c8-d897fe873924)


  * PUT: updateFlight
 ```bash
http://localhost:8080/agency/flights/edit/{id}
 ```
```json
{
  "flightNumber": "BAMI-9999",
  "origin": "Ciudad Real",
  "destination": "Madrid",
  "seatType": "Business",
  "ratePerPerson": 700.00,
  "departureDate": "2024-02-11",
  "returnDate": "2024-02-16"
}
``` 

En caso de no estar autenticado

![image](https://github.com/user-attachments/assets/4fd25337-cd66-4d28-a0f4-d9d42dad6208)

Si el id no existe

![image](https://github.com/user-attachments/assets/edb25527-9ebd-47e5-80b7-05d7f0d354d7)


  * DELETE: 
 ```bash
http://localhost:8080/agency/flights/delete/{id}
 ```

Se ha usado el borrado lógico, en caso de borrado el campo active pasa a false


En caso de no estar autenticado

![image](https://github.com/user-attachments/assets/4fd25337-cd66-4d28-a0f4-d9d42dad6208)

Si el id a borrar no existe

![image](https://github.com/user-attachments/assets/c0615770-ad98-4c71-95c9-1d50fdb914f4)

Si el id que se quiere borrar tiene reservas activas salta la excepción

![image](https://github.com/user-attachments/assets/4cf5c3a0-cdcf-40f1-8023-d407ddb537b9)


  * GET: findFlightById
 ```bash
http://localhost:8080/agency/flights/{id}
 ```

Si lo encuentra status 200 OK

![image](https://github.com/user-attachments/assets/d33052b0-41f9-458c-9226-63d6fcee214e)

Si no encuentra el id 

![image](https://github.com/user-attachments/assets/3c87bbfc-b918-4618-ae8a-350c5c2c0b37)

  * GET: 
 ```bash
http://localhost:8080/agency/flights
 ```

Devuelve la lista de los vuelos

![image](https://github.com/user-attachments/assets/e75b1dc0-f60f-42f6-9ff7-7c24852f2b4c)

