# Architecture Document
Proyecto analizado: spring-petclinic-rest

## Table of Contents
- [1. Architecture Overview](#1-architecture-overview)
- [2. Technical Summary](#2-technical-summary)
- [3. Functional Scope](#3-functional-scope)
- [4. Application Structure and Layer Responsibilities](#4-application-structure-and-layer-responsibilities)
- [5. API and Entry Points](#5-api-and-entry-points)
- [6. Domain and Data Model](#6-domain-and-data-model)
- [7. Persistence and Data Access](#7-persistence-and-data-access)
- [8. Security Architecture](#8-security-architecture)
- [9. External Integrations and Communication Points](#9-external-integrations-and-communication-points)
- [10. Configuration and Runtime Considerations](#10-configuration-and-runtime-considerations)
- [11. Observability, Testing and Delivery Evidence](#11-observability-testing-and-delivery-evidence)
- [12. Architectural Patterns and Implementation Characteristics](#12-architectural-patterns-and-implementation-characteristics)
- [13. Risks, Constraints and Technical Notes](#13-risks-constraints-and-technical-notes)
- [14. Recommendations](#14-recommendations)
- [15. Conclusion](#15-conclusion)

## 1. Architecture Overview

El código analizado corresponde a una aplicación backend construida con Spring Boot que expone una API REST relacionada con el dominio "Petclinic". La estructura del proyecto muestra capas separadas claramente: controladores REST, servicios (facade), repositorios (implementaciones JDBC y referencias a repositorios JPA/Spring Data), modelos de dominio JPA y mappers/DTOs para transporte.

La aplicación contiene configuración para documentación OpenAPI (springdoc), soporte para Actuator, y opciones de seguridad habilitables mediante configuración. El arranque se realiza por la clase Spring Boot principal PetClinicApplication.

## 2. Technical Summary

Aspect | Details
---|---
Language | Java (evidencia: clases fuente con package org.springframework.samples.petclinic)
Framework | Spring Boot (evidencia: spring-boot-starter-parent en pom.xml y clase con @SpringBootApplication)
Build System | Maven (evidencia: pom.xml)
Packaging | No se detectó packaging explícito en los ficheros analizados (evidencia: BUILD SUMMARY: packaging: Not detected)
Database | Soporte para H2, HSQLDB, MySQL y PostgreSQL (dependencias runtime en pom.xml y perfiles en application.properties)
Security | Spring Security; configuración condicional: BasicAuthenticationConfig (HTTP Basic, JDBC auth) y DisableSecurityConfig (desactiva seguridad). Uso de @PreAuthorize en controladores.
API Documentation | springdoc-openapi / Swagger (dependencia en pom.xml y SwaggerConfig.java)
Persistence | Spring Data JPA evidencia (dependencia) y repositorios JDBC implementados (ej. JdbcOwnerRepositoryImpl). JPA entity annotations presentes.
Testing | JUnit (tests en src/test/java), Mockito (dependencia y tests), Spring Boot test utilities y MockMvc (evidencia de tests)
Containerization | Docker images via jib (pom properties, GitHub Action usa jib:build); docker-compose.yml con servicios mysql/postgres (perfiles)
CI/CD | GitHub Actions workflows para build, sonar, Docker Hub publish, y ejecución de pruebas Newman (archivos en .github/workflows)
Observability | Spring Boot Actuator (dependencia en pom.xml)
Validation | Bean Validation (javax/jakarta validation anotaciones presentes y dependencia spring-boot-starter-validation)

## 3. Functional Scope

- Endpoints y controladores REST para CRUD y operaciones relacionadas con propietarios (Owner), mascotas (Pet), visitas (Visit), veterinarios (Vet) y tipos/especialidades, según las clases y métodos presentes en los controladores y en el servicio fachada.
- El servicio ClinicService actúa como fachada para operaciones del dominio (búsqueda, guardado, borrado de Owner, Pet, Visit, Vet, PetType, Specialty, etc.).
- Transformación entre entidades y DTOs mediante mappers (evidencia: OwnerMapper, PetMapper, VisitMapper y paquetes rest.dto).
- Manejo global de excepciones para controladores REST (ExceptionControllerAdvice) que retorna ProblemDetail con códigos HTTP adecuados para distintas excepciones (500, 404, 400).

(Descripción basada únicamente en controladores, DTOs y servicios observados en el código fuente proporcionado.)

## 4. Application Structure and Layer Responsibilities

Estructura observada (paquetes y responsabilidades):

- org.springframework.samples.petclinic (arranque)
  - PetClinicApplication.java — clase principal con @SpringBootApplication.

- org.springframework.samples.petclinic.rest.controller
  - Contiene controladores REST (por ejemplo OwnerRestController, PetRestController).
  - Responsabilidad: exponer la API REST, validar entradas y delegar a ClinicService, usar mappers para DTOs.

- org.springframework.samples.petclinic.service
  - ClinicService (interfaz) y ClinicServiceImpl.
  - Responsabilidad: lógica de aplicación/fachada; transacciones (@Transactional) y coordinación entre repositorios.

- org.springframework.samples.petclinic.repository (y subpaquetes jdbc)
  - Implementaciones JDBC concretas como JdbcOwnerRepositoryImpl, JdbcPetRepositoryImpl.
  - Responsabilidad: acceso a persistencia, consultas JDBC manuales y mapeo a entidades.

- org.springframework.samples.petclinic.model
  - Entidades JPA y clases de dominio (Owner, Pet, PetType, Visit, BaseEntity, NamedEntity, Person).
  - Responsabilidad: modelo de datos, validaciones por anotaciones de Bean Validation y relaciones JPA.

- org.springframework.samples.petclinic.mapper
  - Mappers para conversión entidad <-> DTO (evidencia: OwnerMapper, PetMapper, VisitMapper).

- org.springframework.samples.petclinic.config & security
  - Configuración de Swagger/OpenAPI y seguridad (BasicAuthenticationConfig, DisableSecurityConfig).

Tabla resumida de componentes clave:

Componente | Responsabilidad principal
---|---
PetClinicApplication | Arranque de la aplicación Spring Boot
OwnerRestController, PetRestController | Exposición de API REST, uso de DTOs y autorización @PreAuthorize
ClinicService / ClinicServiceImpl | Fachada de negocio, transaccionalidad, orquestación de repositorios
JdbcOwnerRepositoryImpl, JdbcPetRepositoryImpl | Implementaciones JDBC de acceso a datos
Model (Owner, Pet, PetType, Visit...) | Entidades JPA y reglas de validación
SwaggerConfig | Configuración de OpenAPI
BasicAuthenticationConfig / DisableSecurityConfig | Configuración condicional de seguridad

## 5. API and Entry Points

- Clase principal: PetClinicApplication (arranque de Spring Boot).

- Controladores REST observados:
  - OwnerRestController
    - Anotada con @RestController, @RequestMapping("/api") y @CrossOrigin.
    - Implementa OwnersApi (interfaz de contrato).
    - Métodos con @PreAuthorize("hasRole(@roles.OWNER_ADMIN)") para operaciones: listOwners, getOwner, addOwner, updateOwner, deleteOwner, addPetToOwner, updateOwnersPet, addVisitToOwner, getOwnersPet. Uso de UriComponentsBuilder para locations (ej. "/api/owners/{id}", "/api/pets/{id}", "/api/visits/{id}").
  - PetRestController
    - Anotada con @RestController, @RequestMapping("api") y @CrossOrigin.
    - Implementa PetsApi (interfaz de contrato).
    - Métodos expuestos delegan a ClinicService y usan PetMapper.
  - ExceptionControllerAdvice
    - @ControllerAdvice global que maneja Exception, DataIntegrityViolationException y MethodArgumentNotValidException.
    - Retorna ProblemDetail con status HTTP apropiados y añade timestamp.

- Observaciones:
  - Las clases de controlador implementan interfaces de API (OwnersApi, PetsApi) — la definición exacta de rutas HTTP en las interfaces no está incluida en los fragmentos mostrados, pero el controlador posee @RequestMapping("/api") y usa URIs en la construcción de Location.
  - No se incluyeron listados automáticos de rutas en los extractos; la documentación OpenAPI está configurada por SwaggerConfig.

## 6. Domain and Data Model

Entidades y modelos detectados (ejemplos con relaciones y atributos relevantes):

- BaseEntity (@MappedSuperclass)
  - id (Integer, @Id, @GeneratedValue)

- NamedEntity (extends BaseEntity)
  - name (String, @NotEmpty)

- Person (extends BaseEntity)
  - firstName, lastName (@NotEmpty)

- Owner (Entity, table = owners) extends Person
  - address (String, @NotEmpty)
  - city (String, @NotEmpty)
  - telephone (String, @NotEmpty, @Digits, @Pattern)
  - pets (OneToMany, mappedBy = "owner", fetch = EAGER, cascade = ALL)

- Pet (Entity, table = pets) extends NamedEntity
  - birthDate (LocalDate)
  - type (ManyToOne cascade ALL, JoinColumn type_id)
  - owner (ManyToOne, JoinColumn owner_id)
  - visits (OneToMany mappedBy = "pet", fetch = EAGER)

- PetType, Visit, Vet, Specialty, User, Role
  - Referenciados en el código y en los repositorios/servicios; su definición está presente en el proyecto (se usan en servicios y repositorios), aunque sus fragmentos completos no aparecen en todos los extractos.

Validaciones:
- Uso de anotaciones de Bean Validation en entidades (ej. @NotEmpty, @Digits, @Pattern en Owner y @NotEmpty en NamedEntity).

Relaciones JPA:
- OneToMany, ManyToOne, JoinColumn y estrategias de cascade/ fetch visibles en las entidades presentadas.

## 7. Persistence and Data Access

Evidencia observada:

- Dependencias: spring-boot-starter-data-jpa y spring-data-jdbc-core en pom.xml.
- Implementaciones JDBC concretas:
  - JdbcOwnerRepositoryImpl (paquete repository.jdbc)
    - Usa NamedParameterJdbcTemplate, SimpleJdbcInsert y consultas SQL manuales.
    - Métodos: findByLastName, findById, findAll, save, delete; carga explícita de mascotas y visitas mediante consultas JOIN.
  - JdbcPetRepositoryImpl y clases auxiliares (JdbcPet, JdbcPetVisitExtractor) presentes (fragmentos mostrados/nombrados).

- Repositorios referenciados desde ClinicServiceImpl:
  - PetRepository, VetRepository, OwnerRepository, VisitRepository, SpecialtyRepository, PetTypeRepository (interfaces utilizadas por la capa de servicio).

- Inicialización de datos:
  - application.properties incluye:
    - spring.sql.init.platform=h2 (valor por defecto)
    - spring.sql.init.mode=always
    - spring.sql.init.schema-locations=classpath*:db/${spring.sql.init.platform}/schema.sql
    - spring.sql.init.data-locations=classpath*:db/${spring.sql.init.platform}/data.sql
  - Esto indica ejecución de scripts SQL al inicio según el perfil y plataforma.

- Observaciones:
  - Existen tanto implementaciones JDBC como soporte para JPA/Spring Data (dependencias y anotaciones JPA en entidades). La selección entre implementaciones se gestiona por perfiles (application.properties y comentarios del archivo indican perfiles para jpa/jdbc/spring-data-jpa).

## 8. Security Architecture

Evidencia concreta:

- Dependencia: spring-boot-starter-security (pom.xml).
- Configuración condicional:
  - BasicAuthenticationConfig (annotated @Configuration, @EnableMethodSecurity, @ConditionalOnProperty name = "petclinic.security.enable", havingValue = "true")
    - Define PasswordEncoder bean (BCryptPasswordEncoder).
    - Define SecurityFilterChain: CSRF deshabilitado, .authorizeHttpRequests().anyRequest().authenticated(), uso de HTTP Basic (httpBasic).
    - Configura JDBC authentication con queries:
      - usersByUsernameQuery: "select username,password,enabled from users where username=?"
      - authoritiesByUsernameQuery: "select username,role from roles where username=?"
  - DisableSecurityConfig (@ConditionalOnProperty name = "petclinic.security.enable", havingValue = "false")
    - Define SecurityFilterChain que permite todas las peticiones (permitAll) y ajusta headers.frameOptions sameOrigin.

- Uso de autorización a nivel de método:
  - @EnableMethodSecurity(prePostEnabled = true) habilita @PreAuthorize.
  - Controladores (por ejemplo OwnerRestController) usan @PreAuthorize("hasRole(@roles.OWNER_ADMIN)") en métodos CRUD.

- Configuraciones y propiedades:
  - application.properties contiene petclinic.security.enable=false (por defecto en el archivo analizado), y en tests se establece petclinic.security.enable=true en src/test/resources/application.properties.

- Observaciones:
  - Autenticación JDBC y consultas SQL concretas para usuarios/roles.
  - Cuando petclinic.security.enable=false el sistema permite todas las peticiones; cuando true, se activa HTTP Basic con usuarios almacenados en BD.

## 9. External Integrations and Communication Points

- No se detectaron componentes de integración externa (clients HTTP, OpenFeign, mensajería, llamadas a APIs externas) en los fragmentos proporcionados.
- docker-compose.yml define servicios de base de datos (mysql, postgres) como servicios auxiliares para ejecución local/entorno de desarrollo; no hay pruebas de integración con otros servicios externos.

Nota: "No explicit external integration components were detected" (evidencia provista).

## 10. Configuration and Runtime Considerations

Evidencia de configuración:

- application.properties (src/main/resources):
  - spring.profiles.active=h2,spring-data-jpa
  - server.port=9966
  - server.servlet.context-path=/petclinic/
  - spring.sql.init.* para schema y datos (inicialización automática)
  - spring.jpa.open-in-view=false
  - petclinic.security.enable=false (seguridad desactivada por defecto en este archivo)
  - Comentarios que describen perfiles disponibles (hsqldb, mysql, postgres, h2) y capas de repositorio (jpa, jdbc, spring-data-jpa).

- Perfiles de test (src/test/resources/application.properties) activan hsqldb,spring-data-jpa y petclinic.security.enable=true para pruebas.

- docker-compose.yml:
  - Define servicios mysql y postgres con variables de entorno para crearlos localmente. Ambos marcados con perfiles (mysql, postgres).

- Contenerización y despliegue:
  - Pom incluye propiedades para jib (docker.jib-maven-plugin.version) y docker.image.prefix.
  - GitHub Actions workflow (.github/workflows/docker-build.yml) ejecuta mvn compile jib:build para publicar imagen (usa secretos DOCKERHUB_*).

- Observaciones:
  - El proyecto está pensado para ejecución con perfiles seleccionables que determinan la plataforma de BD y la capa de repositorio.
  - spring.sql.init.mode=always lleva a recargar schema y datos en cada inicio según defaults indicados.

## 11. Observability, Testing and Delivery Evidence

Observability:
- Spring Boot Actuator incluido como dependencia (spring-boot-starter-actuator).
- OpenAPI/Swagger configurado (SwaggerConfig y dependencia springdoc-openapi-starter-webmvc-ui).

Testing:
- Directorio de pruebas: src/test/java con ~20 tests detectados.
- Tecnologías de pruebas en evidencia:
  - JUnit (tests presentes)
  - Mockito (dependencia y tests)
  - Spring Boot test utilities y MockMvc (evidencia en tests)
- Test files incluyen pruebas unitarias e integración para controladores REST y servicios (nombres de tests listados en el análisis).

CI / CD y entrega:
- GitHub Actions workflows:
  - maven-build-master.yml: build + SonarQube analysis (./mvnw verify sonar plugin).
  - maven-build-pull-request.yml: build para pull requests.
  - docker-build.yml: usa jib para construir y publicar imagen a Docker Hub (JDK 17 en runner).
  - newman-pipeline.yml: arranca la API localmente con mvn spring-boot:run, espera disponibilidad y ejecuta Newman/Postman tests (postman-tests.sh), y publica reportes.
- Uso de JDK 17 en CI (evidencia en workflows).

## 12. Architectural Patterns and Implementation Characteristics

Patrones y características observadas (evidencia en código):

- Arquitectura en capas (layered architecture):
  - Capa de presentación: controladores REST.
  - Capa de servicio: ClinicService como fachada con transacciones.
  - Capa de persistencia: repositorios JDBC y referencias a repositorios JPA/Spring Data.

- Repository pattern:
  - Interfaces de repositorio utilizadas por ClinicService; existen implementaciones JDBC concretas (JdbcOwnerRepositoryImpl, JdbcPetRepositoryImpl).

- DTO separation y mappers:
  - Uso de DTOs en paquete rest.dto y mappers (OwnerMapper, PetMapper, VisitMapper) para conversión entidad <-> DTO.

- Global exception handling:
  - ExceptionControllerAdvice maneja excepciones y construye ProblemDetail.

- Security:
  - Autenticación JDBC y autorización a nivel de método con @PreAuthorize.

- API documentation:
  - OpenAPI configurado con SpringDoc (SwaggerConfig).

- Transaccionalidad:
  - ClinicServiceImpl usa @Transactional en métodos y readOnly cuando procede.

## 13. Risks, Constraints and Technical Notes

Basado en evidencia encontrada:

- Seguridad desactivada por defecto:
  - application.properties establece petclinic.security.enable=false. Esto deja la aplicación sin restricción de acceso a menos que la propiedad se habilite. Riesgo operativo si el archivo se usa tal cual en entornos no seguros.

- Inicialización automática de esquema/datos en arranques:
  - spring.sql.init.mode=always y rutas a schema/data provocan recarga de esquema y datos en cada inicio (indicada en comentarios como conveniente para desarrollo). Riesgo de sobrescritura en entornos no controlados si no se cambia la configuración.

- Variantes de persistencia:
  - El proyecto incluye tanto implementaciones JDBC como dependencias para JPA/Spring Data. La selección se gestiona por perfiles; esto requiere coordinación clara de perfiles en despliegue. No hay evidencia de documentación adicional sobre cómo seleccionar persistencia en producción más allá de los comentarios en application.properties.

- Packaging no detectado:
  - En los artefactos analizados no se identificó explícitamente el tipo de empaquetado (jar/war) en el build. El pom.xml es padre de spring-boot-starter-parent, pero BUILD SUMMARY indica "packaging: Not detected". Esto puede requerir verificación adicional para procesos de empaquetado y despliegue.

- Dependencias de bases de datos en docker-compose:
  - docker-compose.yml define servicios mysql:8.4 y postgres:16.3 con perfiles; no hay orquestación adicional ni manifiestos de despliegue en la evidencia provista.

- Integraciones externas:
  - No hay evidencia de clientes externos (HTTP clients, colas, etc.). Si la aplicación requiere integraciones, no se detectó código asociado.

## 14. Recommendations

(Separadas del estado actual implementado. Basadas en prácticas generalmente aplicables y en los riesgos observados.)

- Seguridad
  - Revisar la propiedad petclinic.security.enable antes de desplegar a entornos públicos y documentar la configuración de usuarios/roles. Considerar protección del endpoint de Actuator si se habilita Actuator en producción.
  - Evaluar uso de HTTPS y mecanismos de autenticación más robustos si la aplicación va a exponerse en producción (actualmente la configuración visible usa HTTP Basic para el modo activo).

- Persistencia y despliegue
  - Evitar spring.sql.init.mode=always en entornos de staging/producción para prevenir re-inicializaciones accidentales de esquema/datos. Usar perfiles separados y scripts de migración apropiados (p.ej. Flyway/Liquibase) si se requiere control de cambios de esquema.
  - Documentar claramente cómo seleccionar el perfil de repositorio (jpa, jdbc, spring-data-jpa) y la plataforma de BD durante despliegue.

- Build / Packaging
  - Confirmar el tipo de empaquetado final (jar/war) y añadirlo explícitamente al pom.xml si es necesario para procesos de CI/CD o despliegue.
  - Considerar exponer y versionar la imagen construida por jib en el pipeline con tags claros (por ejemplo tag por commit/semver).

- Observabilidad y seguridad de Actuator/OpenAPI
  - Asegurar control de acceso a endpoints Actuator en entornos no confiables.
  - Publicar y mantener la documentación OpenAPI y controlar su acceso según políticas de seguridad.

- Pruebas y CI
  - Extender los pipelines actuales para incluir validaciones de seguridad básicas (scans de dependencias, análisis estático) y políticas de calidad (ya hay integración Sonar en workflows).
  - En el workflow de Newman, asegurar que la ejecución de mvn spring-boot:run termine correctamente antes de ejecutar tests (actual workflow ya tiene espera con curl; validar robustez).

## 15. Conclusion

El proyecto analizado es una aplicación backend Spring Boot con arquitectura en capas (controladores REST, servicio fachada, repositorios) y un modelo de dominio JPA bien definido (Owner, Pet, PetType, Visit, etc.). Soporta múltiples alternativas de persistencia (JDBC y JPA/Spring Data) seleccionables por perfiles, cuenta con documentación OpenAPI y con hooks de CI/CD para compilación, análisis estático y publicación de imágenes (GitHub Actions + jib). La seguridad está implementada de forma condicional: existe una configuración de autenticación JDBC con HTTP Basic y autorización por roles a nivel de método, pero en la configuración por defecto encontrada la seguridad está desactivada. La inicialización automática de esquema/datos y la ausencia explícita del tipo de empaquetado son aspectos que requieren atención al preparar entornos de staging/producción.

(Documento elaborado exclusivamente a partir de la evidencia proporcionada en los ficheros analizados.)


