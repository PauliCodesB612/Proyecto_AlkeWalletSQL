# 💳 Proyecto AlkeWallet - SQL

![SQL](https://img.shields.io/badge/SQL-Database-blue?style=flat-square&logo=mysql)
![Status](https://img.shields.io/badge/Estado-Completado-green?style=flat-square)

## 📋 Descripción

**AlkeWallet** es un proyecto de base de datos relacional diseñado como parte del Módulo 5 del programa Alke. El objetivo es modelar una billetera digital (wallet), diseñando su modelo conceptual, definiendo las relaciones entre entidades y creando la base de datos necesaria para almacenar y gestionar la información del sistema.

---

## 🎯 Objetivos del Proyecto

- Diseñar el **modelo conceptual** de una wallet digital.
- Definir las **relaciones entre entidades** (usuarios, cuentas, transacciones, etc.).
- Crear la **base de datos** con sus tablas, restricciones e integridad referencial.
- Implementar **consultas SQL** para operar sobre los datos.

---

## 🗂️ Estructura del Repositorio

```
Proyecto_AlkeWalletSQL/
│
├── AlkeWallet_DB.txt                         # Script SQL con la definición de la base de datos
├── Proyecto Módulo 5 - SQL ALKE WALLET.docx  # Documentación del proyecto
└── README.md                                 # Este archivo
```

---

## 🗃️ Modelo de Base de Datos

La base de datos modela las entidades principales de una wallet digital:

| Entidad | Descripción |
|---|---|
| **Usuarios** | Personas registradas en la plataforma |
| **Cuentas** | Cuentas asociadas a cada usuario |
| **Transacciones** | Movimientos de dinero entre cuentas |
| **Monedas / Divisas** | Tipos de moneda soportados |

Las relaciones entre entidades garantizan la integridad referencial del sistema, permitiendo rastrear cada operación financiera de forma confiable.

---

## 🚀 Cómo usar

### Prerrequisitos

- MySQL, PostgreSQL u otro gestor de base de datos relacional compatible.
- Cliente SQL (MySQL Workbench, DBeaver, pgAdmin, etc.).

### Pasos

1. Clona el repositorio:
   ```bash
   git clone https://github.com/PauliCodesB612/Proyecto_AlkeWalletSQL.git
   ```

2. Abre el archivo `AlkeWallet_DB.txt` con tu cliente SQL preferido.

3. Ejecuta el script para crear la base de datos y sus tablas:
   ```sql
   SOURCE AlkeWallet_DB.txt;
   ```

4. ¡Listo! La base de datos estará lista para usarse.

---

## 🛠️ Tecnologías Utilizadas

- **SQL** — Lenguaje de consulta estructurado
- **MySQL / RDBMS** — Sistema de gestión de base de datos relacional

---

## 👩‍💻 Autora

**Paulina Villegas** — [@PauliCodesB612](https://github.com/PauliCodesB612)

Proyecto desarrollado como parte del programa **FullStack JavaScript Trainee**, Módulo 5 - Fundamentos de Bases de Datos Relacioanales.

---

## 📄 Licencia

Este proyecto es de uso educativo. Libre para consultar y aprender.
