# Requisitos - CarManager Pro

## Introducción

Este documento define los requisitos funcionales y no funcionales de la primera versión de CarManager Pro.

El objetivo es proporcionar una plataforma que permita gestionar vehículos, mantenimientos y gastos asociados desde una única aplicación.

---

# Actores del sistema

## Usuario

Persona registrada que utiliza la aplicación para gestionar sus vehículos.

---

# Requisitos funcionales

## RF-001 Registro de usuario

El sistema debe permitir que un usuario cree una cuenta mediante:

- Nombre
- Correo electrónico
- Contraseña

---

## RF-002 Inicio de sesión

El sistema debe permitir la autenticación mediante:

- Correo electrónico
- Contraseña

---

## RF-003 Gestión de perfil

El usuario podrá:

- Consultar sus datos
- Modificar su nombre
- Modificar su contraseña

---

## RF-004 Crear vehículo

El usuario podrá registrar un vehículo indicando:

- Marca
- Modelo
- Año
- Matrícula
- Kilometraje actual

---

## RF-005 Consultar vehículos

El usuario podrá visualizar todos sus vehículos registrados.

---

## RF-006 Consultar detalle de vehículo
---

## RF-007 Editar vehículo

---

## RF-008 Eliminar vehículo

---

## RF-009 Registrar mantenimiento

---

## RF-010 Consultar historial de mantenimientos

---

## RF-011 Editar mantenimiento

---

## RF-012 Eliminar mantenimiento

---

## RF-013 Registrar ITV

- Fecha de inspección
- Fecha de vencimiento
- Resultado

---

## RF-014 Consultar ITV

---

## RF-015 Dashboard

El sistema mostrará:

- Total de vehículos
- Total gastado
- Próxima ITV
- Último mantenimiento realizado

---

# Requisitos no funcionales

## RNF-001 Seguridad

Las contraseñas deberán almacenarse cifradas.

---

## RNF-002 Rendimiento

Las consultas principales deberán responder en menos de 2 segundos.

---

## RNF-003 Usabilidad

La aplicación deberá ser accesible desde dispositivos móviles y navegador web.

---

## RNF-004 Disponibilidad

El sistema deberá estar disponible mientras el servidor esté operativo.

---

## RNF-005 Escalabilidad

La arquitectura facilitará futuras ampliaciones del sistema.

---

# Restricciones tecnológicas

## Frontend

- Flutter
- Dart

## Backend

- Java 21
- Spring Boot

## Base de datos

- PostgreSQL

## Seguridad

- JWT

## Contenedores

- Docker
