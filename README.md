# API Automation - GoRest

Este proyecto contiene la automatización de pruebas de las APIs públicas de [GoRest](https://gorest.co.in/) utilizando **Postman** y ejecutadas con **Newman**.

## 📌 Requisitos previos

- [Postman](https://www.postman.com/downloads/) instalado para importar y ejecutar la colección manualmente.  
- [Node.js](https://nodejs.org/en/download/) instalado (v14 o superior recomendado).  
- [Newman](https://www.npmjs.com/package/newman) instalado de forma global:

```bash
npm install -g newman
Archivos necesarios incluidos en este proyecto:

API_Automation.postman_collection.json → Colección con los endpoints.
API_Env.postman_environment.json → Archivo de environment con variables como el baseUrl y token.

Ejecución de pruebas
1. Desde Postman

Importa la colección (API_Automation.postman_collection.json) en Postman.
Importa el archivo de entorno (API_Env.postman_environment.json).
Asegúrate de que el Bearer Token en el environment esté actualizado.
Ejecuta los requests o el runner para correr todos los escenarios.

2. Desde la terminal con Newman

Ejecutar la colección con el environment:
newman run API_Automation.postman_collection.json -e API_Env.postman_environment.json


Escenarios Automatizados

El proyecto incluye los siguientes escenarios de prueba sobre la entidad Users:

List Users
Verifica que el endpoint de listado responda con código 200.

Create User
Crea un usuario con datos dinámicos (nombre, email, género y estado).
Valida que el status code sea 201.

Update User
Actualiza un usuario existente utilizando su ID.
Verifica que el status code sea 200.

Delete User
Elimina un usuario existente utilizando su ID.
Valida que el status code sea 204.

Notas importantes

Los emails de prueba deben ser únicos para evitar errores 422 (Unprocessable Entity).
El token usado expira o puede quedar inválido; en ese caso, reemplazarlo en el environment.
Se recomienda usar variables de entorno (userId, token, etc.) para encadenar pruebas entre sí.


