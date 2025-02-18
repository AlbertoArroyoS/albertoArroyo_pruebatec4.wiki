- **Realizar una reserva de un habitación, indicando cantidad de personas, fecha de entrada, fecha de salida y tipo de habitación. Obtener como **respuesta** **el monto total de la reserva realizada****

Método **POST**

 ```bash
http://localhost:8080/agency/room-booking/new
 ```

Se necesita estar autenticado, en caso de no estarlo. 401 No autorizado

![image](https://github.com/user-attachments/assets/ec201808-a251-4322-b2fd-863fe2a2648e)


- **Json de prueba:**

```json
 {
  "hotel": {
    "hotelCode": "AR-0002",
    "name": "Atlantis Resort",
    "city": "Miami",
    "roomType": "DOBLE",
    "ratePerNight": 630,
    "dateFrom": "2024-02-10",
    "dateTo": "2024-03-20"
  },
  "hosts": [
    {
      "name": "Alberto",
      "surname": "Arroyo",
      "phone": "123456789",
      "dni": "12345678B"
    },
    {
      "name": "Ana",
      "surname": "Pérez",
      "phone": "987654321",
      "dni": "87654321Z"
    },
    {
      "name": "Luis",
      "surname": "Martinez",
      "phone": "555666777",
      "dni": "23456789C"
    }
  ]
}

  ```
Resultado al añadir una reserva correctamente.

![image](https://github.com/user-attachments/assets/4ac9aa33-e7ea-4894-b644-be193b2df69e)


En caso de que la reserva ya exista, para evitar duplicidad, devuelve un 409 Conflict y lo notifica

![image](https://github.com/user-attachments/assets/e4e90422-fac3-4714-bf5f-0363565162e4)

Si se intenta hacer una reserva del Hotel y el código del hotel no existe devuelve un 404 y no notifica

![image](https://github.com/user-attachments/assets/22bc09dd-6bba-47a7-b80d-9a4e51f341b4)

![image](https://github.com/user-attachments/assets/93a689fe-05ba-4478-a288-8e90507a5c15)


Al poner los datos de los usuarios, los busca en la tabla de usuarios, y si no existen los crea

