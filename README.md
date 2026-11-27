# Módulo: Acceso a Datos (DAM 2)

Repositorio de prácticas y actividades desarrolladas durante el curso para el módulo de Acceso a Datos.

---

## 📌 Práctica 1: Gestión de Inventario y Pedidos con JDBC, Maven y Lombok

Aplicación de consola en Java que gestiona las operaciones de inventario y pedidos conectándose a una base de datos relacional MySQL / MariaDB mediante JDBC, aplicando el patrón DAO y asegurando la integridad transaccional.

---

## 🔗 Enlaces de Entrega

* **Repositorio de la práctica:** [Repositorio-Entrega](https://github.com/emidres135/taller-reparacion-spring-boot.git)
* **Vídeo demostrativo (YouTube):** [EnlaceDriveVider](https://drive.google.com/file/d/1xFn24tM3eSKHkEZaEsQFkjieiSIZkgTq/view?usp=sharing)

---

## 🛠️ Tecnologías y Herramientas Utilizadas

* **Lenguaje:** Java 21 (JDK 21)
* **Gestor de dependencias:** Maven
* **Librerías:** 
  * `mysql-connector-j` (Driver oficial JDBC Tipo 4)
  * `Project Lombok` (Reducción de boilerplate en POJOs)
* **Base de Datos:** MySQL / MariaDB (XAMPP)
* **Gestor visual de BD:** DBeaver Community
* **IDE:** IntelliJ IDEA

---

## 🗄️ Modelo de Base de Datos (`tiendaDB`)

La base de datos se compone de dos tablas con relación de clave foránea (1:N):

1. **`productos`**: Almacena el catálogo y stock actual.
   * `id_producto` (INT, PK, Auto-increment)
   * `nombre` (VARCHAR 150)
   * `precio` (DECIMAL 10,2)
   * `stock` (INT)

2. **`pedidos`**: Registra los pedidos realizados vinculados a un producto.
   * `id_pedido` (INT, PK, Auto-increment)
   * `fecha_pedido` (DATE)
   * `cantidad` (INT)
   * `id_producto` (INT, FK -> `productos.id_producto`)

---

## 📂 Arquitectura del Proyecto

El código fuente sigue el patrón de diseño DAO (Data Access Object) y se organiza en los siguientes paquetes:

```text
src/main/java/com/tienda/
├── app/
│   └── Main.java              # Interfaz de consola y menú interactivo
├── conexion/
│   └── ConexionDB.java        # Centralización de la conexión segura JDBC
├── dao/
│   ├── ProductoDAO.java       # Operaciones sobre productos (Insertar, Consultar ID, Modificar Stock)
│   └── PedidoDAO.java         # Operaciones sobre pedidos (Transacción ACID y Consulta con JOIN)
└── model/
    ├── Producto.java          # POJO para Producto anotado con Lombok
    └── Pedido.java            # POJO para Pedido anotado con Lombok
```
## 📌 Práctica 2: API REST de Taller de Reparación con Spring Boot, JPA y MySQL

Aplicación backend desarrollada con **Java 21**, **Spring Boot**, **Spring Data JPA / Hibernate** y **MySQL** para gestionar vehículos y averías mediante una API REST, aplicando persistencia ORM, auditoría automática de fechas y reglas de integridad de negocio.

---

## 🔗 Enlaces de Entrega

* **Repositorio de la práctica:** [https://github.com/emidres135/taller-reparacion-spring-boot](https://github.com/emidres135/taller-reparacion-spring-boot)
* **Vídeo demostrativo (YouTube):** [ENLACE-AL-VIDEO](https://youtu.be/G6J4CnBcOKU)

---

## 🛠️ Tecnologías y Herramientas Utilizadas

* **Lenguaje:** Java 21 (JDK 21)
* **Framework:** Spring Boot + Spring Data JPA + Hibernate
* **Gestor de dependencias:** Maven
* **Base de Datos:** MySQL (`taller_reparacion`)
* **Gestor visual de BD:** DBeaver Community
* **IDE y pruebas:** IntelliJ IDEA + `curl` / clientes HTTP

---

## 🗄️ Modelo de Base de Datos (`taller_reparacion`)

Hibernate sincroniza el esquema a partir de las entidades JPA (`spring.jpa.hibernate.ddl-auto=update`) con dos tablas relacionadas mediante clave foránea (`vehiculo_id`):

1. **`vehiculos`**: Registra los vehículos del taller.
   * `id` (BIGINT, PK, Auto-increment)
   * `matricula` (VARCHAR 20, única, no nula)
   * `modelo` (VARCHAR 100, no nulo)
   * `fecha_matriculacion` (DATE, no nulo)

2. **`averias`**: Registra las reparaciones asociadas a un vehículo.
   * `id` (BIGINT, PK, Auto-increment)
   * `descripcion` (VARCHAR, no nula)
   * `estado` (ENUM / VARCHAR: `PENDIENTE`, `EN_REPARACION`, `TERMINADO`)
   * `fecha_creacion` (rellenada automáticamente en `@PrePersist`)
   * `fecha_ultima_actualizacion` (rellenada en `@PrePersist` y actualizada en `@PreUpdate`)
   * `vehiculo_id` (BIGINT, FK -> `vehiculos.id`)

---

## 📂 Arquitectura del Proyecto

```text
src/main/java/com/taller/taller_reparacion/
├── controller/
│   ├── VehiculoController.java    # Endpoints REST para /api/vehiculos
│   └── AveriaController.java      # Endpoints REST para /api/averias
├── model/
│   ├── EstadoReparacion.java      # Enum con estados PENDIENTE, EN_REPARACION y TERMINADO
│   ├── Vehiculo.java            # Entidad JPA Vehiculo y relación con Averia
│   └── Averia.java              # Entidad JPA Averia con @PrePersist y @PreUpdate
├── repository/
│   ├── VehiculoRepository.java    # Repositorio JPA para Vehiculo
│   └── AveriaRepository.java      # Repositorio JPA y consultas derivadas de estado
└── TallerReparacionApplication.java
```
