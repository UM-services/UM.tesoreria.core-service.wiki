# Issues Activos

## #130: Limpieza de Código y Mejoras en Gestión de Domicilios
**Creado:** 2025-05-29T23:29:30+00:00

**Milestone:** Chequeras

**Labels:** bug

# Limpieza de Código y Mejoras en Gestión de Domicilios

## Descripción
Se ha realizado una limpieza significativa del código base, eliminando archivos obsoletos y mejorando la gestión de domicilios. Los cambios incluyen la eliminación de configuraciones redundantes, modelos no utilizados y la optimización del servicio de domicilios.

## Cambios Realizados

### Eliminación de Archivos Obsoletos
#### Configuraciones
- Eliminado `TransactionConfig.java` - Configuración de transacciones redundante
- Eliminado `RabbitMQConfig.java` - Configuración de RabbitMQ no utilizada
- Eliminado `JpaConfig.java` - Configuración JPA redundante

#### Modelos y DTOs
- Eliminado `ChequeraMessageDto.kt` - DTO de mensajes obsoleto
- Eliminado `CuotaPeriodo.java` - Modelo de cuotas no utilizado
- Eliminado `ChequeraCuotaDto.java` - DTO de cuotas obsoleto

#### Repositorios
- Eliminado `IChequeraPagoRepository.java` - Repositorio no utilizado

### Mejoras en Servicios
#### SpoterService
- Optimizada la creación de domicilios
- Mejorado el manejo de parámetros en el constructor de Domicilio
- Corregido el manejo de strings vacíos

### Refactorización
- Migración de `@Autowired` a inyección por constructor en:
  - `DocumentoController`
  - `DomicilioController`
  - `DocumentoService`
  - `DomicilioService`
- Renombrado de repositorios siguiendo convenciones Spring:
  - `IDocumentoRepository` -> `DocumentoRepository`
  - `IDomicilioRepository` -> `DomicilioRepository`

## Archivos Eliminados
1. `src/main/java/um/tesoreria/core/repository/IChequeraPagoRepository.java`
2. `src/main/java/um/tesoreria/core/config/TransactionConfig.java`
3. `src/main/java/um/tesoreria/core/configuration/RabbitMQConfig.java`
4. `src/main/java/um/tesoreria/core/configuration/JpaConfig.java`
5. `src/main/java/um/tesoreria/core/kotlin/model/dto/message/ChequeraMessageDto.kt`
6. `src/main/java/um/tesoreria/core/model/internal/CuotaPeriodo.java`
7. `src/main/java/um/tesoreria/core/model/dto/ChequeraCuotaDto.java`

## Archivos Modificados
1. `src/main/java/um/tesoreria/core/service/transactional/spoter/SpoterService.java`
2. `src/main/java/um/tesoreria/core/controller/DocumentoController.java`
3. `src/main/java/um/tesoreria/core/controller/DomicilioController.java`
4. `src/main/java/um/tesoreria/core/service/DocumentoService.java`
5. `src/main/java/um/tesoreria/core/service/DomicilioService.java`

## Testing
- [ ] Verificar que la eliminación de configuraciones no afecte el funcionamiento del sistema
- [ ] Verificar que el servicio Spoter mantenga su funcionalidad
- [ ] Verificar que la inyección por constructor funcione correctamente
- [ ] Verificar que no haya dependencias rotas por la eliminación de archivos

## Documentación
- [x] Actualizado README.md
- [x] Actualizado CHANGELOG.md
- [x] Documentada la eliminación de archivos obsoletos

## Notas Adicionales
- Esta limpieza reduce la complejidad del código base
- Se mantiene la compatibilidad con el sistema existente
- Se mejora la mantenibilidad al eliminar código no utilizado
- Se optimiza el manejo de dependencias

## Impacto
- Reducción del tamaño del código base
- Mejora en la claridad del proyecto
- Optimización de la gestión de dependencias
- Mejor mantenibilidad

## Relacionado
- Closes #127

---

