# Documento de Onboarding para Nuevos Desarrolladores

## Tabla de Contenido
1. [Introducción general al proyecto](#introducción-general-al-proyecto)
2. [Requisitos para el entorno de desarrollo local](#requisitos-para-el-entorno-de-desarrollo-local)
3. [Instrucciones paso a paso para clonar, compilar y ejecutar el proyecto localmente](#instrucciones-paso-a-paso-para-clonar-compilar-y-ejecutar-el-proyecto-localmente)
4. [Descripción detallada de la estructura del proyecto](#descripción-detallada-de-la-estructura-del-proyecto)
5. [Convenciones de código, estilo y uso de Git](#convenciones-de-código-estilo-y-uso-de-git)
6. [Ejecución de pruebas unitarias y de integración](#ejecución-de-pruebas-unitarias-y-de-integración)
7. [Acceso a documentación API](#acceso-a-documentación-api)
8. [Glosario](#glosario)
9. [Canales de comunicación y contactos útiles](#canales-de-comunicación-y-contactos-útiles)

## Introducción general al proyecto
El proyecto es una aplicación de gestión de clínicas veterinarias que permite a los usuarios gestionar información sobre dueños de mascotas, mascotas, veterinarios, visitas y especialidades. Su propósito es facilitar la administración de datos y mejorar la experiencia del usuario en la gestión de servicios veterinarios. Los beneficios incluyen una interfaz intuitiva, acceso a información en tiempo real y una arquitectura escalable.

## Requisitos para el entorno de desarrollo local
Para configurar tu entorno de desarrollo local, asegúrate de tener instalados los siguientes componentes:

- **Java**: JDK 11 o superior.
- **Maven**: Versión 3.6.0 o superior.
- **Docker**: Para la gestión de contenedores.
- **Postman**: Para pruebas de API.
- **IDE recomendado**: IntelliJ IDEA o Eclipse.

## Instrucciones paso a paso para clonar, compilar y ejecutar el proyecto localmente
1. Clona el repositorio del proyecto:
   ```bash
   git clone https://github.com/tu_usuario/nombre_del_repositorio.git
   ```
2. Navega al directorio del proyecto:
   ```bash
   cd nombre_del_repositorio
   ```
3. Compila el proyecto usando Maven:
   ```bash
   mvn clean install
   ```
4. Ejecuta la aplicación:
   ```bash
   mvn spring-boot:run
   ```

## Descripción detallada de la estructura del proyecto
- **Controladores**: Manejan las solicitudes HTTP y responden con datos. Ejemplos:
  - `OwnerRestController.java`: Gestión de dueños.
  - `PetRestController.java`: Gestión de mascotas.

- **Servicios**: Contienen la lógica de negocio. Ejemplos:
  - `ClinicService.java`: Servicios relacionados con la clínica.
  - `UserService.java`: Servicios relacionados con los usuarios.

- **Repositorios**: Acceso a datos y persistencia. Ejemplos:
  - `JdbcOwnerRepositoryImpl.java`: Implementación JDBC para dueños.
  - `JpaPetRepositoryImpl.java`: Implementación JPA para mascotas.

- **Entidades**: Modelo de dominio que representa los datos. Ejemplos:
  - `Owner.java`: Clase que representa a un dueño.
  - `Pet.java`: Clase que representa a una mascota.

- **DTOs**: Estructuras de datos para transferencias. Se utilizan para enviar y recibir datos entre el cliente y el servidor.

- **Mappers**: Transforman entre entidades y DTOs. Ejemplos:
  - `OwnerMapper.java`: Mapea entre `Owner` y `OwnerDTO`.

- **Configuración**: Maneja la configuración de seguridad, CORS, Swagger, perfiles, etc. Ejemplos:
  - `SwaggerConfig.java`: Configuración de Swagger para la documentación de la API.

## Convenciones de código, estilo y uso de Git
- **Estilo de código**: Sigue las convenciones de Java y utiliza espacios en lugar de tabulaciones.
- **Formato**: Usa un formato consistente, incluyendo nombres de clases en PascalCase y métodos en camelCase.
- **Uso de Git**:
  - Ramas principales: `main` (producción), `develop` (desarrollo).
  - Ramas de características: `feature/*` para nuevas funcionalidades.
  - Ramas de corrección: `bugfix/*` para arreglos de errores.

## Ejecución de pruebas unitarias y de integración
Para ejecutar pruebas unitarias y de integración, utiliza el siguiente comando:



```bash
mvn test
```

Las pruebas están escritas utilizando JUnit y Mockito.

## Acceso a documentación API
La documentación de la API está disponible a través de Swagger. Puedes acceder a ella en:



```
http://localhost:8080/swagger-ui.html
```

Los endpoints principales están documentados y puedes probarlos directamente desde Postman.

## Glosario
- **DTO**: Data Transfer Object, objeto utilizado para transferir datos.
- **JPA**: Java Persistence API, especificación para la gestión de datos en aplicaciones Java.
- **REST**: Representational State Transfer, estilo arquitectónico para servicios web.

## Canales de comunicación y contactos útiles
- **Slack**: Canal del equipo de desarrollo.
- **Correo**: tu_email@ejemplo.com
- **Líder técnico**: Nombre del líder técnico.
- **QA**: Nombre del responsable de calidad.

Este documento debe servir como guía para facilitar tu integración al equipo y al proyecto. ¡Bienvenido a bordo!


