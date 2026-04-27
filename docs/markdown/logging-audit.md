# Documento de Logging y Auditoría del Sistema Backend

## Resumen de Prácticas de Logging Implementadas

El sistema backend desarrollado en Java Spring Boot ha implementado diversas prácticas de logging que permiten un monitoreo efectivo y una gestión adecuada de los eventos generados por la aplicación. A continuación, se describen los elementos clave de estas prácticas:

### Frameworks Utilizados
- **SLF4J**: Se utiliza como una fachada para el logging, permitiendo la integración con diferentes implementaciones de logging.
- **Logback**: Implementación de logging utilizada como backend para SLF4J, configurada para ofrecer un rendimiento óptimo y flexibilidad.

### Niveles de Log
Los niveles de log configurados son los siguientes:
- **TRACE**: Información detallada para la depuración.
- **DEBUG**: Información útil para el desarrollo y diagnóstico.
- **INFO**: Mensajes informativos sobre el flujo de la aplicación.
- **WARN**: Advertencias sobre situaciones que no son errores, pero que podrían requerir atención.
- **ERROR**: Errores que ocurren durante la ejecución de la aplicación.

### Formatos de Log
Los logs se generan en formato JSON, lo que facilita su análisis y procesamiento por herramientas de monitoreo y análisis de logs. Un ejemplo de formato de log es el siguiente:




```json
{
  "timestamp": "2023-10-01T12:00:00Z",
  "level": "INFO",
  "message": "Inicio de la aplicación",
  "thread": "main"
}
```


## Descripción de los Mecanismos de Auditoría

Para garantizar la seguridad y la trazabilidad de las acciones realizadas en el sistema, se han implementado mecanismos de auditoría que registran eventos críticos tanto de seguridad como de negocio. Estos mecanismos incluyen:

- **Auditoría de Acceso**: Registro de intentos de acceso exitosos y fallidos, incluyendo información sobre el usuario, la IP de origen y la hora del intento.
- **Auditoría de Cambios**: Registro de modificaciones en datos sensibles, como actualizaciones de perfil de usuario o cambios en configuraciones críticas.

### Ejemplo de Código de Auditoría

A continuación, se presenta un ejemplo de cómo se implementa la auditoría en el sistema:




```java
@Aspect
@Component
public class AuditAspect {

    @Before("execution(* com.ejemplo.servicio.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        // Registro de auditoría
        String methodName = joinPoint.getSignature().getName();
        String user = SecurityContextHolder.getContext().getAuthentication().getName();
        log.info("Usuario: {} ha invocado el método: {}", user, methodName);
    }
}
```


## Recomendaciones para Mejorar la Seguridad y el Monitoreo

1. **Centralización de Logs**: Implementar una solución de gestión de logs centralizada (como ELK Stack o Splunk) para facilitar el análisis y la correlación de eventos.
2. **Monitoreo en Tiempo Real**: Configurar alertas para eventos críticos, como múltiples intentos de acceso fallidos o cambios no autorizados en datos sensibles.
3. **Cifrado de Logs Sensibles**: Asegurarse de que cualquier información sensible registrada en los logs esté cifrada para protegerla de accesos no autorizados.
4. **Revisión Periódica de Logs**: Establecer un proceso de revisión periódica de logs para identificar patrones inusuales o comportamientos sospechosos.

## Políticas de Retención de Logs y Cumplimiento Normativo

La política de retención de logs establece que todos los logs generados deben ser almacenados durante un período mínimo de 12 meses. Esta política asegura el cumplimiento de normativas como GDPR y la Ley de Protección de Datos, que requieren la disponibilidad de registros para auditorías y análisis forenses.

### Tabla de Retención de Logs

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Tipo de Log</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Período de Retención</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Logs de Acceso</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">12 meses</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Logs de Auditoría</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">12 meses</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Logs de Errores</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">6 meses</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Logs de Depuración</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">3 meses</td></tr></tbody></table>
## Conclusión

La implementación de prácticas robustas de logging y auditoría es fundamental para garantizar la seguridad y la trazabilidad en el sistema backend. A través de la adopción de las recomendaciones propuestas, se puede mejorar significativamente la capacidad de monitoreo y respuesta ante incidentes, asegurando así la integridad y la confidencialidad de los datos manejados por la aplicación.


