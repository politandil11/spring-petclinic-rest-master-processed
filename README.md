# spring-petclinic-rest-master

Table of Contents

- [Overview](#overview)
- [Purpose](#purpose)
- [Technical Summary](#technical-summary)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation and Execution Instructions](#installation-and-execution-instructions)
- [Technical Summary of Classes and Layer Relationships](#technical-summary-of-classes-and-layer-relationships)
- [License](#license)
- [Contact Information](#contact-information)

## Overview

spring-petclinic-rest-master es la implementación REST del ejemplo Spring Petclinic. El proyecto está organizado como una aplicación Spring Boot con controladores REST, capas de servicio y múltiples alternativas de repositorios (JPA, JDBC y Spring Data JPA) detectadas en el código fuente.

## Purpose

Este repositorio provee una API backend REST para la muestra Petclinic con configuración de documentación OpenAPI, soporte para múltiples implementaciones de repositorios, y opciones de seguridad configurables. La configuración por defecto activa perfiles que usan H2 y Spring Data JPA, y el contexto del servidor está configurado en /petclinic/.

## Technical Summary

Aspect | Value
--- | ---
Lenguaje | Java
Framework | Spring Boot (parent en pom.xml: 4.0.2)
Sistema de build | Maven (pom.xml)
Bases de datos soportadas (dependencias y perfiles) | H2, HSQLDB, MySQL, PostgreSQL
Seguridad | Spring Security (configuraciones en paquete security; uso de @PreAuthorize en controladores)
Documentación API | springdoc-openapi (dependencia: springdoc-openapi-starter-webmvc-ui 3.0.1) y clase SwaggerConfig
Containerización | docker-compose.yml (servicios mysql y postgres) y plugin jib-maven en pom.xml
CI/CD | GitHub Actions workflows (.github/workflows/*.yml) con pasos de build y publicación
Pruebas | JUnit y Mockito (test packages en src/test/java)

## Technologies Used

- Java (código fuente Java presente en src/main/java)
- Spring Boot (evidencia en pom.xml y clase PetClinicApplication.java)
- Spring MVC / Web (spring-boot-starter-webmvc en pom.xml)
- Spring Security (spring-boot-starter-security en pom.xml; configuraciones en paquete security)
- Spring Data JPA (spring-boot-starter-data-jpa en pom.xml)
- Spring JDBC (spring-boot-starter-jdbc en pom.xml)
- springdoc-openapi (springdoc-openapi-starter-webmvc-ui, versión 3.0.1 en pom.xml)
- Spring Boot Actuator (spring-boot-starter-actuator en pom.xml)
- Maven (pom.xml; uso de ./mvnw en workflows)
- Bases de datos con soporte en dependencias: H2, HSQLDB, MySQL, PostgreSQL
- Docker Compose (archivo docker-compose.yml con servicios mysql y postgres)
- Jib Maven Plugin (maven plugin indicado en pom.xml para construcción de imagen)
- GitHub Actions (workflows en .github/workflows)
- JUnit y Mockito (dependencias y tests en src/test/java)
- AspectJ (spring-boot-starter-aspectj en pom.xml)

## Project Structure

~~~ 
└── java/
    └── org/
        └── springframework/
            └── samples/
                └── petclinic/
                    ├── PetClinicApplication.java
                    ├── config/
                    │   └── SwaggerConfig.java
                    ├── mapper/
                    │   ├── OwnerMapper.java
                    │   ├── PetMapper.java
                    │   ├── PetTypeMapper.java
                    │   ├── SpecialtyMapper.java
                    │   ├── UserMapper.java
                    │   ├── VetMapper.java
                    │   └── VisitMapper.java
                    ├── model/
                    │   ├── BaseEntity.java
                    │   ├── NamedEntity.java
                    │   ├── Owner.java
                    │   ├── Person.java
                    │   ├── Pet.java
                    │   ├── PetType.java
                    │   ├── Role.java
                    │   ├── Specialty.java
                    │   ├── User.java
                    │   ├── Vet.java
                    │   ├── Visit.java
                    │   └── package-info.java
                    ├── repository/
                    │   ├── OwnerRepository.java
                    │   ├── PetRepository.java
                    │   ├── PetTypeRepository.java
                    │   ├── SpecialtyRepository.java
                    │   ├── UserRepository.java
                    │   ├── VetRepository.java
                    │   ├── VisitRepository.java
                    │   ├── jdbc/
                    │   │   ├── JdbcOwnerRepositoryImpl.java
                    │   │   ├── JdbcPet.java
                    │   │   ├── JdbcPetRepositoryImpl.java
                    │   │   ├── JdbcPetRowMapper.java
                    │   │   ├── JdbcPetTypeRepositoryImpl.java
                    │   │   ├── JdbcPetVisitExtractor.java
                    │   │   ├── JdbcSpecialtyRepositoryImpl.java
                    │   │   ├── JdbcUserRepositoryImpl.java
                    │   │   ├── JdbcVetRepositoryImpl.java
                    │   │   ├── JdbcVisitRepositoryImpl.java
                    │   │   ├── JdbcVisitRowMapper.java
                    │   │   └── package-info.java
                    │   ├── jpa/
                    │   │   ├── JpaOwnerRepositoryImpl.java
                    │   │   ├── JpaPetRepositoryImpl.java
                    │   │   ├── JpaPetTypeRepositoryImpl.java
                    │   │   ├── JpaSpecialtyRepositoryImpl.java
                    │   │   ├── JpaUserRepositoryImpl.java
                    │   │   ├── JpaVetRepositoryImpl.java
                    │   │   ├── JpaVisitRepositoryImpl.java
                    │   │   └── package-info.java
                    │   └── springdatajpa/
                    │       ├── PetRepositoryOverride.java
                    │       ├── PetTypeRepositoryOverride.java
                    │       ├── SpecialtyRepositoryOverride.java
                    │       ├── SpringDataOwnerRepository.java
                    │       ├── SpringDataPetRepository.java
                    │       ├── SpringDataPetRepositoryImpl.java
                    │       ├── SpringDataPetTypeRepository.java
                    │       ├── SpringDataPetTypeRepositoryImpl.java
                    │       ├── SpringDataSpecialtyRepository.java
                    │       ├── SpringDataSpecialtyRepositoryImpl.java
                    │       ├── SpringDataUserRepository.java
                    │       ├── SpringDataVetRepository.java
                    │       ├── SpringDataVisitRepository.java
                    │       ├── SpringDataVisitRepositoryImpl.java
                    │       └── VisitRepositoryOverride.java
                    ├── rest/
                    │   ├── advice/
                    │   │   └── ExceptionControllerAdvice.java
                    │   ├── controller/
                    │   │   ├── BindingErrorsResponse.java
                    │   │   ├── OwnerRestController.java
                    │   │   ├── PetRestController.java
                    │   │   ├── PetTypeRestController.java
                    │   │   ├── RootRestController.java
                    │   │   ├── SpecialtyRestController.java
                    │   │   ├── UserRestController.java
                    │   │   ├── VetRestController.java
                    │   │   └── VisitRestController.java
                    │   └── package-info.java
                    ├── security/
                    │   ├── BasicAuthenticationConfig.java
                    │   ├── DisableSecurityConfig.java
                    │   └── Roles.java
                    ├── service/
                    │   ├── ClinicService.java
                    │   ├── ClinicServiceImpl.java
                    │   ├── UserService.java
                    │   └── UserServiceImpl.java
                    └── util/
                        ├── CallMonitoringAspect.java
                        └── EntityUtils.java
~~~

## Installation and Execution Instructions

Requisitos previos (según evidencia del repositorio)
- Maven (o usar el wrapper Maven si está presente: ./mvnw)
- Docker y docker-compose si se desea iniciar servicios de base de datos definidos en docker-compose.yml
- Java: los workflows de CI usan JDK 17; el proyecto puede construirse con esa versión según los workflows de GitHub Actions

Construcción del proyecto
- Ejecutar el build y pruebas con Maven (usar ./mvnw si está disponible, o mvn):
~~~
./mvnw -B verify
~~~
o
~~~
mvn -B verify
~~~

Ejecución local
- Ejecutar la aplicación con Spring Boot:
~~~
mvn spring-boot:run
~~~
o usando el wrapper:
~~~
./mvnw spring-boot:run
~~~

- Valores de configuración relevantes (archivo src/main/resources/application.properties):
  - Puerto del servidor: 9966
  - Context path: /petclinic/
  - Perfiles activos por defecto en application.properties: h2, spring-data-jpa
- URL base de la aplicación (ejemplo local con valores por defecto):
  - http://localhost:9966/petclinic/

Construir imagen/container
- El pom.xml incluye configuración del plugin jib; un paso equivalente en CI ejecuta:
~~~
mvn compile jib:build -X -DjibSerialize=true
~~~
(El comando concreto se encuentra en .github/workflows/docker-build.yml)

Servicios de bases de datos con Docker Compose
- docker-compose.yml define servicios mysql y postgres con perfiles 'mysql' y 'postgres'.
- Iniciar un servicio específico usando perfiles de docker-compose:
~~~
docker-compose up --profile mysql
~~~
o
~~~
docker-compose up --profile postgres
~~~
(Adaptar según la versión de docker-compose/compose instalada y necesidades locales)

Notas sobre documentación API y seguridad
- La configuración OpenAPI se encuentra en org.springframework.samples.petclinic.config.SwaggerConfig (crea un bean OpenAPI).
- La seguridad de los endpoints está soportada por Spring Security; en los controladores se usan anotaciones como @PreAuthorize. La propiedad petclinic.security.enable en application.properties controla una bandera utilizada por la aplicación; revisar la configuración en el paquete security para más detalles.

## Technical Summary of Classes and Layer Relationships

- Clase de arranque:
  - org.springframework.samples.petclinic.PetClinicApplication: clase principal anotada con @SpringBootApplication que arranca el contexto Spring.

- Configuración:
  - org.springframework.samples.petclinic.config.SwaggerConfig: define un bean OpenAPI para documentación API (incluye información de contacto y licencia).

- Modelo:
  - Paquete model contiene entidades y clases base como BaseEntity, NamedEntity, Owner, Pet, Visit, Vet, Specialty, User, Role y Person.

- Mappers:
  - Paquete mapper contiene mappers (OwnerMapper, PetMapper, VisitMapper, etc.) para convertir entre entidades y DTOs usados por la capa REST.

- Repositorios:
  - Interfaces de repositorio en repository (OwnerRepository, PetRepository, etc.).
  - Implementaciones alternativas detectadas:
    - repository.jpa: implementaciones JPA (JpaOwnerRepositoryImpl, JpaPetRepositoryImpl, etc.).
    - repository.jdbc: implementaciones JDBC y mappers de filas (JdbcOwnerRepositoryImpl, JdbcPetRepositoryImpl, JdbcPetRowMapper, JdbcVisitRowMapper, etc.).
    - repository.springdatajpa: interfaces y clases de soporte para Spring Data JPA (SpringDataOwnerRepository, SpringDataPetRepository, implementaciones auxiliares y overrides).
  - La configuración de perfiles y application.properties indica que la capa de repositorio seleccionable se activa por perfil (por ejemplo spring-data-jpa).

- Servicios:
  - service.ClinicService y su implementación ClinicServiceImpl orientan operaciones de negocio sobre entidades (métodos llamados desde controladores REST).
  - service.UserService y UserServiceImpl gestionan la lógica relacionada con usuarios.

- REST:
  - rest.controller contiene controladores REST anotados con @RestController y con RequestMapping a nivel base "/api" (por ejemplo OwnerRestController, PetRestController, VisitRestController, VetRestController, SpecialtyRestController, UserRestController, RootRestController).
  - rest.advice.ExceptionControllerAdvice gestiona excepciones a nivel de controlador.
  - Los controladores usan mappers para transformar entre DTOs y entidades y delegan operaciones a ClinicService y UserService.
  - Se observan anotaciones de seguridad a nivel de método (@PreAuthorize) dentro de controladores, lo que indica control de acceso por roles.

- Seguridad:
  - Paquete security contiene BasicAuthenticationConfig y DisableSecurityConfig además de una clase Roles. Estas clases son la evidencia de alternativas de configuración de seguridad incluidas en el proyecto.

- Utilidades y aspectos:
  - util.CallMonitoringAspect: aspecto para monitoreo de llamadas (evidencia en código).
  - util.EntityUtils: utilidades generales para entidades.

- Tests:
  - Existe una suite de pruebas en src/test/java que cubre modelos, controladores REST y servicios. Hay pruebas específicas para diferentes implementaciones de repositorios (JPA, JDBC, Spring Data JPA), y se detectan dependencias y uso de JUnit y Mockito.

Relación general observada: los controladores REST exponen la API y delegan a servicios (ClinicService/UserService); los servicios usan repositorios cuya implementación se elige por perfil (jpa, jdbc, spring-data-jpa). Mappers transforman entre DTOs y modelos de dominio. La documentación OpenAPI y la configuración de seguridad están implementadas mediante clases de configuración en paquetes dedicados.

## License

Este repositorio incluye un archivo LICENSE.txt que contiene la Apache License, Version 2.0. La licencia aplicada al código fuente es Apache License 2.0 (según el contenido de LICENSE.txt).

## Contact Information

- Contacto en la configuración OpenAPI:
  - Nombre: Vitaliy Fedoriv
  - Email: vitaliy.fedoriv@gmail.com
  - URL: https://github.com/spring-petclinic/spring-petclinic-rest

- Project Maintainer: Not specified in repository metadata.