# 🐾 Sistema de Gestión para Clínica Veterinaria

<p align="center">
  <img src="https://img.shields.io/badge/Estado-Activo-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Licencia-MIT-yellow?style=for-the-badge">
</p>

---

## 🛠️ 💻 Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/Java-Language-007396?style=for-the-badge&logo=java&logoColor=white">
  <img src="https://img.shields.io/badge/Postman-API%20Testing-FF6C37?style=for-the-badge&logo=postman&logoColor=white">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/IntelliJ%20IDEA-IDE-000000?style=for-the-badge&logo=intellijidea&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white">
  <img src="https://img.shields.io/badge/Trello-Project%20Management-0052CC?style=for-the-badge&logo=trello&logoColor=white">
  <img src="https://img.shields.io/badge/Lucidchart-Diagrams-F47B20?style=for-the-badge">
</p>

---

## 🐶 Descripción

Sistema backend para la **gestión de una clínica veterinaria**, desarrollado con **Spring Boot y Java**, enfocado en la administración de mascotas, clientes, citas médicas y procesos clínicos mediante una API REST.

El sistema permite integrar servicios externos y consumir endpoints para gestionar la información de manera eficiente.

---

## 🚀 Características

- 🐾 Registro de mascotas  
- 👤 Gestión de propietarios  
- 📅 Administración de citas  
- 🩺 Historial clínico  
- 💊 Control de tratamientos  
- 🔐 Autenticación de usuarios  
- 🌐 API REST para integración con frontend  
- 📊 Gestión de datos estructurada  

---

## 🧩 Módulos del Sistema

- 🐶 **Mascotas**  
- 👤 **Clientes**  
- 📅 **Citas**  
- 🩺 **Historial Clínico**  
- 🔐 **Usuarios / Seguridad**  

---

## 🔗 API REST

El sistema expone endpoints REST para:

- 📥 Crear registros  
- 📤 Consultar información  
- ✏️ Actualizar datos  
- ❌ Eliminar registros  

Ejemplo:

```http id="7o8n7v"
GET /api/mascotas
POST /api/clientes
PUT /api/citas/{id}
DELETE /api/mascotas/{id}
