# Issues Activos

## #109: Refactorización y Optimización del Servicio Core de Tesorería
**Creado:** 2025-04-12T18:43:08+00:00

**Labels:** enhancement

# Issue: Refactorización y Optimización del Servicio Core de Tesorería

## Descripción
Se requiere realizar una refactorización y optimización del servicio core de tesorería para mejorar su mantenibilidad, rendimiento y robustez. Los cambios incluyen la eliminación de componentes no utilizados, mejora en el manejo de correos electrónicos, y optimización del código.

## Objetivos
1. Eliminar componentes no utilizados y simplificar la arquitectura
2. Implementar un modo de prueba para el envío de correos electrónicos
3. Mejorar el manejo de excepciones y logging
4. Optimizar el código y actualizar dependencias

## Cambios Técnicos

### 1. Eliminación de Componentes
- Eliminación de RabbitMQ y sus componentes relacionados:
  - Eliminado `RabbitMQConfig.java`
  - Eliminado `ChequeraQueueService.java`
  - Eliminado `ChequeraMessageDto.kt`
  - Eliminada configuración de RabbitMQ en `bootstrap.yml`
- Eliminación de configuración JPA redundante:
  - Eliminado `JpaConfig.java`
- Eliminación de dependencias no utilizadas:
  - disruptor
  - spring-boot-starter-amqp
  - spring-tx

### 2. Modo de Prueba para Correos
- Implementación de modo de prueba en `bootstrap.yml`:
```yaml
app:
  testing: false  # Cambiar a true para pruebas de correo
```
- Modificación de servicios de correo para soportar modo de prueba:
  - `MailChequeraService.java`
  - `NotificacionService.java`

### 3. Mejoras en el Código
- Optimización de inyección de dependencias:
  - Reemplazo de `@Autowired` por inyección por constructor
  - Mejora en la inicialización de variables
- Mejora en el manejo de excepciones:
  - Reemplazo de `e.printStackTrace()` por logging apropiado
  - Mejor manejo de errores en envío de correos
- Optimización de código:
  - Mejora en el manejo de arrays
  - Mejora en las comprobaciones de cadenas vacías

### 4. Actualización de Dependencias
- Guava 33.4.6-jre → 33.4.7-jre
- Apache POI 5.4.0 → 5.4.1

## Criterios de Aceptación
1. [ ] El servicio debe funcionar correctamente sin RabbitMQ
2. [ ] El modo de prueba de correos debe funcionar correctamente
3. [ ] No deben existir warnings de deprecación
4. [ ] El logging debe ser consistente y apropiado
5. [ ] Las pruebas unitarias deben pasar
6. [ ] La documentación debe estar actualizada

## Impacto
- Mejora en la mantenibilidad del código
- Reducción de dependencias externas
- Mejor manejo de errores y logging
- Facilidad para pruebas de correos electrónicos

## Labels
- refactor
- optimization
- cleanup
- email

## Assignees
- [Asignar desarrollador responsable]

## Milestone
- Sprint [X]

## Notas Adicionales
- Se recomienda revisar la documentación actualizada en el README.md
- Se debe actualizar el CHANGELOG.md con los cambios realizados
- Se recomienda realizar pruebas de integración después de los cambios

---

