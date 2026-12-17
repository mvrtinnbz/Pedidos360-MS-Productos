# Pedidos360-MS-Productos — Catálogo de productos e inventario

> **FullSport360 / Pedidos360** · Microservicio backend · Puerto predeterminado: **8081**

## Descripción

Gestiona el catálogo, los detalles de los productos y su inventario. Publica eventos de visualización en Kafka y consume eventos de órdenes mediante RabbitMQ para actualizar stock.

Este repositorio forma parte de una arquitectura de microservicios de comercio electrónico. Documentación elaborada a partir del código incluido en la entrega del proyecto; no implica por sí sola que una instancia AWS esté actualmente desplegada.

## Tecnologías

- **Java 21** y **Spring Boot 4.1.1**.
- Spring Web y Spring Data JPA.
- MySQL.
- Microsoft Entra ID / JWT.
- RabbitMQ.
- Apache Kafka.

- **Maven** para construcción y **Dockerfile** para contenerización.

## Funcionalidades principales

Gestiona el catálogo, los detalles de los productos y su inventario. Publica eventos de visualización en Kafka y consume eventos de órdenes mediante RabbitMQ para actualizar stock.

## API

Ruta base y contratos identificados en los controladores del repositorio:

| Método | Endpoint | Responsabilidad |
|---|---|---|
| `GET` | `/api/productos` | Listar el catálogo |
| `GET` | `/api/productos/{id}` | Consultar un producto |
| `POST` | `/api/productos/{id}/vista` | Registrar vista e interacción |
| `POST` | `/api/productos` | Crear producto |
| `PUT` | `/api/productos/{id}` | Actualizar producto |
| `DELETE` | `/api/productos/{id}` | Eliminar producto |

> Para verificar formatos exactos de solicitud, respuesta y códigos HTTP, consultar los DTO y controladores correspondientes en `src/main/java/`. Las rutas pueden requerir autorización.

## Datos y persistencia

Entidad `Producto`, persistida mediante `ProductoRepository` en MySQL.

## Comunicación con otros servicios

Publica `PRODUCTO_VISTO` en Kafka (`tienda.eventos`). Consume `orden.creada` desde la cola `productos.stock.queue` de RabbitMQ para la actualización de existencias.

## Seguridad

La configuración combina rutas públicas y protegidas mediante JWT. La autorización precisa para cada operación debe consultarse en `SecurityConfig.java`.

## Arquitectura del código

```text
src/main/
├── java/          # Controladores, servicios, configuración e integraciones
└── resources/
    └── application.properties
pom.xml           # Dependencias y construcción Maven
Dockerfile        # Imagen de contenedor
```

Los paquetes específicos disponibles varían según el servicio; el repositorio contiene las implementaciones de negocio y comunicación mencionadas anteriormente.

## Configuración para despliegue en AWS

El proyecto incluye un `Dockerfile` y configuraciones en `application.properties` que pueden adaptarse a la infraestructura oficial. Para el despliegue es necesario proporcionar las direcciones de otros servicios, credenciales y conexiones externas según el entorno.

**Propiedades relevantes observadas en el proyecto:** `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password`, `spring.rabbitmq.host`, `spring.rabbitmq.port`, `spring.rabbitmq.username`, `spring.rabbitmq.password`, `spring.kafka.bootstrap-servers`.

- Gestionar contraseñas, tokens y secretos fuera del repositorio (por ejemplo, variables de entorno o un gestor de secretos).
- Utilizar direcciones accesibles desde la red de los microservicios para MySQL, RabbitMQ, Kafka u otros servicios que correspondan.
- Configurar correctamente IAM, permisos y conectividad para recursos de AWS cuando apliquen.
- Confirmar el despliegue en EC2 u otros servicios con evidencia operativa; el `Dockerfile` no demuestra por sí mismo que un servicio esté publicado.

**Nota:** no se incluyen valores de contraseñas, claves ni URLs privadas en este documento.

## Mantenimiento

Mantener este README actualizado cuando cambien los endpoints, reglas de negocio, dependencias o arquitectura desplegada. Las pruebas de integración y la configuración operativa de AWS deben verificarse en cada entorno.
