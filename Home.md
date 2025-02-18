# Agencia de Turismo - API REST

## ¡Bienvenido al wiki de la Agencia de Turismo!

Este proyecto es una API REST diseñada para gestionar reservas de hoteles y vuelos, brindando a los clientes la posibilidad de consultar y reservar alojamientos y viajes de manera eficiente y segura.

---

## 📌 Descripción General

La API permite a los usuarios buscar y reservar hoteles y vuelos, así como gestionar la información de estos servicios. Se han aplicado buenas prácticas de desarrollo para garantizar una experiencia fluida y segura tanto para los administradores como para los clientes.

Cada reserva incluye información clave como el código del hotel o vuelo, las fechas de disponibilidad, el precio, los datos de los pasajeros o huéspedes, y el estado de la reserva.

---

## 🎯 Objetivos

✅ **Gestión eficiente de reservas**: Permitir la consulta y gestión de reservas de vuelos y hoteles.
✅ **Operaciones CRUD**: Agregar, listar, modificar y eliminar información de hoteles, vuelos y reservas mediante JPA + Hibernate.
✅ **Seguridad con autenticación**: Implementar Spring Security con JWT para proteger las operaciones críticas de la API.
✅ **Documentación clara**: Proveer documentación Swagger para facilitar el uso y prueba de la API.
✅ **Interfaz clara y accesible**: Aunque la API no cuenta con un frontend integrado, su estructura facilita la integración con cualquier aplicación cliente.

---

## 🚀 Funcionalidades Principales

### ✈️ Gestión de Vuelos
- Consultar vuelos disponibles según origen, destino y fechas.
- Realizar reservas de vuelos.
- Gestión de vuelos para empleados autenticados (CRUD completo).

### 🏨 Gestión de Hoteles
- Consultar disponibilidad de hoteles según destino y fechas.
- Reservar habitaciones en hoteles específicos.
- Administración de hoteles para empleados autenticados (CRUD completo).

### 🔐 Seguridad y Autenticación
- Acceso seguro con Spring Security y JWT.
- Distinción entre usuarios públicos y empleados autenticados.

---

📌 Para más detalles sobre el uso de la API, consulta la [[documentación de los endpoints](https://chatgpt.com/g/g-p-67b0b15a748c819184db296cca303271-prueba-t/c/endpoints)](./endpoints).
