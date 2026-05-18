# 🌿 EcoMarket — API REST de Mercado Ecológico

Backend de un mercado ecológico desarrollado con **Spring Boot**, que expone una API REST para la gestión de productos, usuarios y pedidos. Arquitectura en capas siguiendo buenas prácticas de desarrollo Java.

---

## 🚀 Tecnologías utilizadas

| Capa | Tecnología |
|------|-----------|
| Backend | Java + Spring Boot |
| Persistencia | Spring Data JPA + Hibernate |
| Base de datos | MySQL |
| API | REST con JSON |
| Build | Maven |

---

## ✨ Endpoints disponibles

### 📦 Productos — `/api/productos`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/productos` | Listar todos los productos |
| GET | `/api/productos/{id}` | Obtener producto por ID |
| POST | `/api/productos` | Crear nuevo producto |
| PUT | `/api/productos/{id}` | Actualizar producto |
| DELETE | `/api/productos/{id}` | Eliminar producto |

### 👤 Usuarios — `/api/usuarios`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/usuarios` | Listar todos los usuarios |
| GET | `/api/usuarios/{id}` | Obtener usuario por ID |
| POST | `/api/usuarios` | Crear nuevo usuario |
| PUT | `/api/usuarios/{id}` | Actualizar usuario |
| DELETE | `/api/usuarios/{id}` | Eliminar usuario |

### 🛒 Pedidos — `/api/pedidos`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/pedidos` | Listar todos los pedidos |
| GET | `/api/pedidos/{id}` | Obtener pedido por ID |
| POST | `/api/pedidos` | Crear nuevo pedido |
| DELETE | `/api/pedidos/{id}` | Eliminar pedido |

---

## 🏗️ Arquitectura

El proyecto sigue una arquitectura en 3 capas:

```
Controller (REST)  →  Service (lógica de negocio)  →  Repository (acceso a datos)
```

```
src/
└── main/java/com/grupo3/EcoMarket/
    ├── controller/       # Controladores REST
    │   ├── ProductoController.java
    │   ├── UsuarioController.java
    │   └── PedidoController.java
    ├── service/          # Lógica de negocio
    │   ├── ProductoService.java
    │   ├── UsuarioService.java
    │   └── Pedidoservice.java
    ├── repository/       # Acceso a datos (Spring Data JPA)
    │   ├── ProductoRepository.java
    │   ├── UsuarioRepository.java
    │   └── PedidoRepository.java
    └── model/            # Entidades JPA
        ├── Producto.java
        ├── Usuario.java
        └── pedido.java
```

---

## ⚙️ Instalación y ejecución

### Requisitos previos

- Java 17+
- Maven
- MySQL

### Configuración de base de datos

Crea una base de datos en MySQL y configura el archivo `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecomarket
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
```

### Pasos para ejecutar

```bash
# 1. Clonar el repositorio
git clone https://github.com/j4vierlb/EcoMarket.git
cd EcoMarket

# 2. Compilar y ejecutar
mvn spring-boot:run
```

La API estará disponible en `http://localhost:8080`

---

## 📝 Ejemplo de uso

### Crear un producto

```bash
POST /api/productos
Content-Type: application/json

{
  "nombre": "Manzanas orgánicas",
  "descripcion": "Manzanas cultivadas sin pesticidas",
  "stock": 100,
  "precio": 1500
}
```

### Crear un usuario

```bash
POST /api/usuarios
Content-Type: application/json

{
  "nombre": "Juan Pérez",
  "correo": "juan@email.com",
  "contrasena": "segura123"
}
```

---

## 👨‍💻 Autor

**Javier Lara Bustos**  
[GitHub](https://github.com/j4vierlb)
