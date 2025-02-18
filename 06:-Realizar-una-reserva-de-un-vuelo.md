- **Realizar una reserva de un vuelo, indicando cantidad de personas, origen, destino y fecha de ida. Obtener como **respuesta** **el monto total de la reserva realizada.***

Método **POST**

 ```bash
http://localhost:8080/agency/flight-booking/new
 ```

Se necesita estar autenticado, en caso de no estarlo. 401 No autorizado

![image](https://github.com/user-attachments/assets/ec7ffe6c-c115-4d2d-b93e-b61828de26a8)


- **Json de prueba:**

```json
 {
  "flight": {
    "flightNumber": "BAMI-1235"
  },
  "passengers": [
    {
      "dni": "12345678A",
      "name": "John",
      "surname": "Doe",
      "phone": "123456789"
    },
    {
      "dni": "87654321B",
      "name": "Alice",
      "surname": "Smith",
      "phone": "987654321"
    }
  ]
}

  ```
Resultado al añadir una reserva correctamente y nos muestra el precio total de la reserva.

![image](https://github.com/user-attachments/assets/05ff857f-724f-44ce-a3e1-a2906a5fed38)


En caso de que la reserva ya exista, para evitar duplicidad, devuelve un 409 Conflict y lo notifica

![image](https://github.com/user-attachments/assets/98d865bd-70eb-488f-ad1e-6f8a343876d2)

Si se intenta hacer una reserva del Hotel y el código del vuelo no existe devuelve un 404 y no notifica

![image](https://github.com/user-attachments/assets/05820c44-b9a0-4b52-bd33-73b3725827a1)

![image](https://github.com/user-attachments/assets/28d4ab0c-9a76-4476-981b-9e5ed6bf9eea)


Al poner los datos de los usuarios, los busca en la tabla de usuarios, y si no existen los crea


