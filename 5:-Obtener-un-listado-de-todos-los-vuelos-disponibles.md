- **Obtener un listado de todos los vuelos disponibles para una fecha de ida y su correspondiente fecha de vuelta, según el destino y el origen seleccionados**

Método **GET**

```
http://localhost:8080/agency/flights/available?dateFrom=10/02/2024&dateTo=20/02/2024&origin=Miami&destination=Madrid
```

Si encuentra alguno devuelve estatus 200 OK y muestra la lista

![image](https://github.com/user-attachments/assets/8bf48f34-77ad-4c60-9fb6-3ce6d07a2f54)

En caso de no encontrar ningún vuelo con esos parámetros devuelve un 404 Not found

![image](https://github.com/user-attachments/assets/e3ab9191-6cc7-404b-a67b-8daf9e2e1f2e)
