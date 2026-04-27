# Security Assessment Report
Proyecto analizado: spring-petclinic-rest (org.springframework.samples)

Table of Contents

- [1. Security Overview](#1-security-overview)
- [2. Security Architecture and Configuration](#2-security-architecture-and-configuration)
- [3. Authentication Mechanisms](#3-authentication-mechanisms)
- [4. Authorization Model and Access Matrix](#4-authorization-model-and-access-matrix)
- [5. Security Filters and Request Processing](#5-security-filters-and-request-processing)
- [6. CORS, CSRF and Session Management](#6-cors-csrf-and-session-management)
- [7. Security Error Handling](#7-security-error-handling)
- [8. Sensitive Data and Credential Handling](#8-sensitive-data-and-credential-handling)
- [9. Logging, Monitoring and Auditability](#9-logging-monitoring-and-auditability)
- [10. Security Testing Evidence](#10-security-testing-evidence)
- [11. Security Recommendations](#11-security-recommendations)

Security Summary

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Aspect</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Evidence</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Authentication</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Dependencia de Spring Security en pom.xml; propiedad de configuración petclinic.security.enable en src/main/resources/application.properties; en src/test/resources/application.properties aparecen petclinic.security.enable=true y basic.authentication.enabled=true; descripción de OpenAPI que indica "If authentication is enabled, use admin/admin".</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Authorization</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Uso de anotaciones method-level @PreAuthorize(...) en múltiples controladores REST (por ejemplo OwnerRestController, PetRestController, PetTypeRestController) con expresiones basadas en roles (hasRole / hasAnyRole).</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">CORS</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Anotación @CrossOrigin(exposedHeaders = "errors, content-type") en controladores REST (OwnerRestController, PetRestController, PetTypeRestController).</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Security Filters</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">No se encontraron filtros de seguridad explícitos en el código analizado (evidencia: búsqueda de filtros no devolvió archivos de filtros personalizados).</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Error Handling</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Clase org.springframework.samples.petclinic.rest.advice.ExceptionControllerAdvice con manejadores para Exception, DataIntegrityViolationException y MethodArgumentNotValidException que retornan ProblemDetail con estados 500, 404 y 400 respectivamente.</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Testing</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Presencia de directorio de pruebas src/test/java con ~20 pruebas; dependencias spring-boot-starter-test y spring-boot-starter-security-test (alcance test); uso de MockMvc y Mockito en pruebas.</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Monitoring</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Dependencia org.springframework.boot:spring-boot-starter-actuator en pom.xml; propiedades de logging en src/main/resources/application.properties; CI ejecuta Sonar en workflow.</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">API Documentation</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Clase SwaggerConfig que publica un bean OpenAPI con metadata y texto instructivo hacia consumidores (incluye nota sobre credenciales admin/admin cuando la autenticación está habilitada).</td></tr></tbody></table>
## 1. Security Overview

- Alcance: el análisis se limitó al código fuente y ficheros de configuración provistos (pom.xml, clases Java, application.properties, archivos CI, docker-compose.yml, tests y configuración OpenAPI).
- Controles de seguridad implementados (evidencia explícita):
  - Control de acceso a nivel de método mediante @PreAuthorize en controladores REST.
  - Manejo centralizado de excepciones REST mediante ExceptionControllerAdvice que devuelve ProblemDetail con estado HTTP.
  - Exposición de cabeceras CORS mediante @CrossOrigin en controladores REST.
  - Dependencias y artefactos para monitorización (Actuator) y documentación (springdoc OpenAPI).
- Controles solicitados por el código pero sin evidencia clara de implementación completa:
  - Presencia de Spring Security en dependencias y propiedades que habilitan autenticación en pruebas; falta de una clase de configuración de seguridad explícita encontrada en el árbol analizado.
- Limitación importante: no se encontró una configuración central de seguridad (WebSecurityConfigurerAdapter / SecurityFilterChain o filtros personalizados) en los ficheros examinados que permita afirmar cómo se aplica la seguridad a nivel de filtro o cadena de filtros.

## 2. Security Architecture and Configuration

- Dependencias relevantes:
  - spring-boot-starter-security está declarado en pom.xml (evidencia de uso de Spring Security).
  - spring-boot-starter-actuator y springdoc-openapi-starter-webmvc-ui también están presentes.
- Clase principal:
  - org.springframework.samples.petclinic.PetClinicApplication con @SpringBootApplication (arranque estándar).
- Configuration properties:
  - src/main/resources/application.properties contiene:
    ~~~
    spring.profiles.active=h2,spring-data-jpa
    server.port=9966
    server.servlet.context-path=/petclinic/
    spring.sql.init.mode=always
    petclinic.security.enable=false
    logging.level.org.springframework=INFO
    ~~~
    - Comentario en el fichero indica que por defecto la autenticación está deshabilitada (petclinic.security.enable=false).
  - src/test/resources/application.properties contiene:
    ~~~
    basic.authentication.enabled=true
    petclinic.security.enable=true
    ~~~
    - Esto evidencia que en el entorno de pruebas se activa algún mecanismo de autenticación básica mediante propiedades de prueba.
- OpenAPI/Swagger configuration:
  - org.springframework.samples.petclinic.config.SwaggerConfig define un bean OpenAPI con metadata y texto de ayuda (incluye la instrucción sobre credenciales admin/admin cuando la autenticación está habilitada).
- Observaciones:
  - No se detectó una clase de configuración de seguridad explícita (por ejemplo un bean SecurityFilterChain o extender WebSecurityConfigurerAdapter) en los archivos analizados.
  - No se encontró una definición explícita del bean referenciado como @roles en las expresiones @PreAuthorize (las anotaciones usan hasRole(@roles.X) pero no se ha localizado la definición de ese bean).

## 3. Authentication Mechanisms

Evidencia encontrada:
- Dependencia Spring Security en pom.xml.
- Propiedad petclinic.security.enable en application.properties (false por defecto).
- En pruebas (src/test/resources/application.properties) aparece basic.authentication.enabled=true y petclinic.security.enable=true.
- OpenAPI describe "If authentication is enabled, use admin/admin when calling the APIs" (texto en SwaggerConfig).

Limitaciones / Ausencia de evidencia:
- No se encontró una implementación explícita de un mecanismo de autenticación (por ejemplo: configuración de BasicAuthenticationFilter, JwtAuthenticationFilter, OAuth2 Resource Server, AuthenticationManager beans, UserDetailsService, JwtDecoder, PasswordEncoder, ni providers de autenticación) en los ficheros analizados.
- No hay evidencia de cómo se validan las credenciales en tiempo de ejecución fuera de las propiedades de prueba y del texto de OpenAPI.

Conclusión técnica:
- Existe evidencia de que Spring Security puede ser utilizado (dependencia) y que en pruebas se habilita "basic.authentication.enabled", además la documentación OpenAPI sugiere credenciales por defecto. Sin embargo, no se encontró código que muestre la implementación concreta del flujo de autenticación (filtros, proveedores, gestión de usuarios) en la muestra analizada.

## 4. Authorization Model and Access Matrix

Evidencia de control de acceso:
- Uso de anotaciones method-level @PreAuthorize en controladores REST con expresiones rol-based:
  - OwnerRestController: múltiples métodos anotados con @PreAuthorize("hasRole(@roles.OWNER_ADMIN)")
  - PetRestController: métodos anotados con @PreAuthorize("hasRole(@roles.OWNER_ADMIN)")
  - PetTypeRestController: al menos un método anotado con @PreAuthorize("hasAnyRole(@roles.OWNER_ADMIN, @roles.VET_ADMIN)")
- Los controladores tienen RequestMapping a nivel de clase:
  - OwnerRestController: @RequestMapping("/api")
  - PetRestController: @RequestMapping("api")
  - PetTypeRestController: @RequestMapping("api")
- No se encontró la definición del bean @roles referenciado en las expresiones SpEL.

Limitaciones:
- Las interfaces de API implementadas por los controladores (OwnersApi, PetsApi, PettypesApi) no fueron incluidas en el extracto analizado en forma completa; por tanto, no se puede garantizar la lista completa de rutas HTTP ni los verbos asociados.
- En ausencia de la configuración global de seguridad (SecurityFilterChain), no es posible afirmar cómo se combinan estos controles a nivel de filtro con los controles @PreAuthorize.

Acceso (matriz de alto nivel)

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Controlador</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:right;white-space:pre-wrap;word-break:break-word">Interfaz implementada</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Base RequestMapping</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Autorización declarada (métodos)</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">OwnerRestController</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:right;white-space:pre-wrap;word-break:break-word">OwnersApi</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">/api</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">@PreAuthorize("hasRole(@roles.OWNER_ADMIN)") en métodos públicos (listOwners, getOwner, addOwner, updateOwner, deleteOwner, addPetToOwner, updateOwnersPet, addVisitToOwner, getOwnersPet)</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">PetRestController</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:right;white-space:pre-wrap;word-break:break-word">PetsApi</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">api</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">@PreAuthorize("hasRole(@roles.OWNER_ADMIN)") en métodos públicos (getPet, listPets, updatePet, deletePet)</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">PetTypeRestController</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:right;white-space:pre-wrap;word-break:break-word">PettypesApi</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">api</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">@PreAuthorize("hasAnyRole(@roles.OWNER_ADMIN, @roles.VET_ADMIN)") en al menos listPetTypes (resto de métodos no analizados en su totalidad en el extracto)</td></tr></tbody></table>
Observaciones:
- La matriz anterior es de alto nivel: se muestra el controlador, la interfaz implementada y la expresión @PreAuthorize visible en código fuente. No se incluyen URIs y verbos detallados porque las anotaciones de método/endpoint completas no estaban disponibles en los ficheros parciales analizados.
- No se infieren roles de negocio adicionales ni permisos distintos a los expresados textualmente en las anotaciones.

## 5. Security Filters and Request Processing

Evidencia:
- No se encontraron filtros de seguridad personalizados en el árbol de fuentes analizado (evidencia explícita: "No explicit security filters were found.").
- Controladores REST incluyen @CrossOrigin(exposedHeaders = "errors, content-type") lo que afecta el procesamiento de cabeceras CORS a nivel de controlador.
- Existen anotaciones @PreAuthorize en métodos, lo que implica uso de autorización a nivel de método si dicha funcionalidad está habilitada por la configuración de Spring Security (no se encontró la clase que habilite explícitamente method security).

Componentes de request processing detectados:
- ExceptionControllerAdvice (ControllerAdvice global) maneja excepciones y construye ProblemDetail para respuestas de error.
- Mappers y servicios inyectados en controladores (ClinicService, *Mapper) participan en la lógica de negocio, pero no son componentes de seguridad (según evidencia disponible).

Ausencia de evidencia:
- No se detectó una clase que defina la cadena de filtros (SecurityFilterChain) ni filtros personalizados (por ejemplo, autenticación por token, filtros de auditoría, etc.).
- No se encontró una clase que habilite explícitamente la seguridad basada en anotaciones (@EnableGlobalMethodSecurity u otra configuración equivalente) en los ficheros provistos.

## 6. CORS, CSRF and Session Management

CORS
- Evidencia: controladores REST están anotados con @CrossOrigin(exposedHeaders = "errors, content-type").
- Efecto observable: se exponen las cabeceras "errors" y "content-type" en respuestas CORS para los endpoints de esos controladores.
- No se encontró evidencia adicional sobre políticas de orígenes permitidos, métodos o encabezados permitidos a nivel global.

CSRF
- No se encontró evidencia explícita sobre configuración o deshabilitación de CSRF en los ficheros analizados (no hay clases de configuración que explícitamente configuren CSRF).
- Conclusión: No explicit evidence of CSRF configuration was found in the source code analyzed.

Session Management
- No se encontró evidencia explícita de estrategia de sesión (stateless/stateful), configuración de timeouts de sesión, uso de cookies de sesión, o políticas relacionadas en los ficheros analizados.
- Conclusión: No explicit evidence of session management strategy was found in the source code analyzed.

## 7. Security Error Handling

Evidencia concreta: org.springframework.samples.petclinic.rest.advice.ExceptionControllerAdvice

- Implementa manejadores globales con los siguientes comportamientos explícitos:
  - Exception.class
    - Estado retornado: 500 Internal Server Error.
    - Construcción de ProblemDetail con: type = URI request URL, title = nombre simple de la clase de excepción, detail = ex.getLocalizedMessage(), property "timestamp" con Instant.now().
  - DataIntegrityViolationException
    - Estado retornado: 404 Not Found.
    - Construcción de ProblemDetail igual al anterior.
  - MethodArgumentNotValidException
    - Estado retornado: 400 Bad Request cuando hay errores de binding.
    - Construcción de BindingErrorsResponse agregando errores del BindingResult; retorna ProblemDetail con detalle de la excepción y timestamp cuando hay errores; si no hay errores en BindingResult retorna 400 sin cuerpo.

Observaciones:
- El manejo de errores devuelve ProblemDetail (RFC 7807 style) y añade marca temporal en la propiedad "timestamp".
- No se encontró evidencia de que el ExceptionControllerAdvice registre eventos en un sistema de auditoría o logging específico para seguridad (salvo que el flujo estándar de logging del framework esté activo).

## 8. Sensitive Data and Credential Handling

Evidencia detallada:
- docker-compose.yml (servicio mysql/postgres) contiene variables de entorno y contraseñas en texto claro:
  - Para MySQL:
    ~~~
    environment:
      - MYSQL_ROOT_PASSWORD=
      - MYSQL_ALLOW_EMPTY_PASSWORD=true
      - MYSQL_USER=petclinic
      - MYSQL_PASSWORD=petclinic
      - MYSQL_DATABASE=petclinic
    ~~~
    - Evidencia explícita de contraseña en texto plano ("MYSQL_PASSWORD=petclinic") y de permitir contraseña vacía para root (MYSQL_ALLOW_EMPTY_PASSWORD=true).
  - Para Postgres:
    ~~~
    environment:
      - POSTGRES_PASSWORD=petclinic
      - POSTGRES_USER=petclinic
      - POSTGRES_DB=petclinic
    ~~~
    - Evidencia explícita de credenciales en texto plano ("POSTGRES_PASSWORD=petclinic").
- OpenAPI description (SwaggerConfig) incluye texto instructivo:
  - "If authentication is enabled, use admin/admin when calling the APIs" — esto documenta credenciales por defecto en la documentación pública de la API.
- CI/CD workflows:
  - .github/workflows/docker-build.yml usa secrets: ${{ secrets.DOCKERHUB_USERNAME }} y ${{ secrets.DOCKERHUB_TOKEN }} en la acción docker/login-action.
  - .github/workflows/maven-build-master.yml usa SONAR_TOKEN y GITHUB_TOKEN en el entorno.
  - Evidencia: el pipeline utiliza secretos de GitHub Actions; no hay evidencia del mecanismo de rotación ni de la política de acceso a esos secretos en el repositorio analizado.
- application.properties:
  - petclinic.security.enable=false en configuración por defecto; en pruebas petclinic.security.enable=true. No hay evidencia de almacenamiento seguro de credenciales para autenticación de usuarios.

Observaciones y riesgos detectados:
- Presencia de credenciales en texto plano en docker-compose.yml (tanto MySQL como Postgres) es evidencia explícita y representa un riesgo de exposición si el fichero se publica o comparte.
- Documentar credenciales por defecto en la descripción de OpenAPI (admin/admin) puede inducir a su uso en ambientes donde la autenticación esté activada, lo que debilita la seguridad si no se cambian las credenciales.
- Uso de secretos en GitHub Actions está presente, pero no hay evidencia en el código de prácticas concretas de gestión de secretos (almacenamiento, acceso, rotación).

## 9. Logging, Monitoring and Auditability

Evidencia:
- Dependencia org.springframework.boot:spring-boot-starter-actuator en pom.xml (actuator presente).
- Propiedades de logging en src/main/resources/application.properties:
  ~~~
  logging.level.org.springframework=INFO
  #logging.level.org.springframework=DEBUG
  ~~~
- CI/CD:
  - .github/workflows/maven-build-master.yml ejecuta SonarQube scanner (evidencia de análisis de calidad).
  - .github/workflows/newman-pipeline.yml arranca la aplicación en background y hace curl a http://localhost:9966/petclinic para comprobar disponibilidad antes de ejecutar pruebas Newman (evidencia de verificación de disponibilidad en pipeline).
- Tests:
  - Uso de spring-boot-starter-test y spring-boot-starter-security-test en scope test, con MockMvc (soporte para pruebas automatizadas de endpoints).

Ausencias:
- No se encontró evidencia de componentes de auditoría específicos (por ejemplo, audit logs centralizados, appenders para enviar logs a SIEM, o interceptores que generen eventos de auditoría).
- No hay evidencias explícitas de métricas personalizadas o configuración detallada de endpoints de Actuator (listado/seguridad/exposición de endpoints).

## 10. Security Testing Evidence

Evidencia encontrada:
- Directorio de pruebas: src/test/java con aproximadamente 20 clases de pruebas unitarias/integración.
- Pruebas identificadas relacionadas con controladores REST:
  - OwnerRestControllerTests.java
  - PetRestControllerTests.java
  - PetTypeRestControllerTests.java
  - SpecialtyRestControllerTests.java
  - UserRestControllerTests.java
  - VetRestControllerTests.java
  - VisitRestControllerTests.java
- Dependencias de prueba:
  - spring-boot-starter-test (test scope).
  - spring-boot-starter-security-test (test scope) — evidencia de que existen utilidades para probar seguridad en tests.
  - mockito-core (test scope).
- Uso de MockMvc documentado en el resumen de pruebas.
- Pipeline de CI (.github/workflows/newman-pipeline.yml) ejecuta Newman (Postman) smoke tests contra la API levantada en el propio job:
  - Arranque de la aplicación: nohup mvn spring-boot:run &
  - Health check: curl http://localhost:9966/petclinic
  - Ejecución de postman-tests.sh y subida de reportes a artifacts.

Limitaciones:
- No se muestran en los extractos ejemplos concretos de pruebas que verifiquen escenarios de autenticación/autorization (aunque la dependencia spring-boot-starter-security-test sugiere soporte).
- No se revisaron los contenidos de los ficheros de pruebas para evaluar cobertura de casos de seguridad específicos (inyección, control de acceso negativo, manipulación de sesión, etc.) más allá del inventario de archivos.

## 11. Security Recommendations

Las siguientes recomendaciones están formuladas sobre la base de las evidencias analizadas y están claramente separadas de las implementaciones actuales (son acciones sugeridas, no controles encontrados).

Prioridad ALTA
- Eliminar credenciales en texto plano de docker-compose.yml y moverlas a un mecanismo de secretos gestionado (por ejemplo: variables de entorno gestionadas por la plataforma, secretos de CI, o un gestor de secretos). Evitar MYSQL_ALLOW_EMPTY_PASSWORD=true en ficheros versionados.
- Remover o reemplazar la documentación pública que exponga credenciales por defecto (texto en SwaggerConfig que indica "admin/admin"). Documentar en su lugar procedimientos seguros para gestión de credenciales en ambientes de prueba versus producción.
- Introducir una configuración de seguridad central y explícita:
  - Añadir una clase de configuración de seguridad (por ejemplo SecurityFilterChain bean) que documente claramente el mecanismo de autenticación y autorización aplicado en tiempo de ejecución.
  - Documentar y definir cómo se habilita/deshabilita petclinic.security.enable y su efecto sobre la seguridad de la aplicación.

Prioridad MEDIA
- Verificar y habilitar explícitamente el soporte de method security si se pretende usar @PreAuthorize (por ejemplo, registrar la configuración que habilite @EnableMethodSecurity o su alternativa en la versión de Spring Boot usada). Documentar la fuente del bean @roles referenciado en las expresiones SpEL o reemplazar las referencias por nombres de Rol literales si procede.
- Reemplazar credenciales de ejemplo en pruebas por fixtures gestionadas o usuarios temporales creados y eliminados por las pruebas. Evitar hardcodear credenciales en ficheros de configuración de test que puedan filtrarse.
- Revisar la exposición CORS:
  - Definir una política CORS más restrictiva a nivel global o por controlador (orígenes, métodos, encabezados) en lugar de confiar sólo en exposedHeaders. Documentar los orígenes permitidos para APIs públicas.

Prioridad BAJA
- Añadir manejo y políticas para CSRF (si la aplicación va a usar sesiones y cookies) o documentar explícitamente la estrategia para APIs REST (por ejemplo, uso de tokens y marcación de endpoints que deben ser inmunes a CSRF) — esto requiere una decisión arquitectural y configuración explícita.
- Implementar auditoría de seguridad y trazabilidad:
  - Registrar eventos de autenticación, intentos fallidos, cambios de privilegios y acciones críticas en un canal de auditoría (logs estructurados o transporte seguro a SIEM).
  - Configurar endpoints de Actuator con controles de acceso y exponer métricas relevantes para seguridad.
- Gestionar y documentar el uso de secretos en CI:
  - Revisar el acceso a secrets en GitHub Actions (DOCKERHUB_TOKEN, SONAR_TOKEN) y aplicar rotación y principios de menor privilegio.
  - Evitar imprimir secrets en logs del pipeline.

Recomendaciones operativas y de gobernanza
- Mantener un inventario de configuración de seguridad que documente propiedades relacionadas con seguridad (por ejemplo petclinic.security.enable, basic.authentication.enabled) y su significado en distintos perfiles (dev/test/prod).
- Añadir pruebas automáticas que validen controles de seguridad críticos: pruebas de control de acceso negativas/positivas, pruebas de configuración CORS, pruebas de exposición de información sensible en respuestas de error y pruebas de endpoints de Actuator protegidos.
- Auditar y eliminar cualquier credencial de ejemplo en el repositorio público y sustituirlas por patrones seguros (ej.: ejemplo en documentation-only, sin valores reales).

~~~ 
Fin del informe. 
~~~


