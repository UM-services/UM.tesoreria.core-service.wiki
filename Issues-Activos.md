# Issues Activos

## #128: Refactorización y Mejoras en Gestión de Domicilios y Documentos
**Creado:** 2025-05-29T23:14:34+00:00

**Milestone:** Chequeras

**Labels:** documentation, enhancement

# Refactorización y Mejoras en Gestión de Domicilios y Documentos

## Descripción
Se ha realizado una refactorización significativa en los módulos de domicilios y documentos, incluyendo mejoras en la inyección de dependencias, optimización de código y nuevos endpoints. También se han eliminado archivos obsoletos y mejorado la documentación.

## Cambios Realizados

### Nuevos Endpoints
- `GET /domicilio/pagador/{facultadId}/{personaId}/{documentoId}/{lectivoId}`: Obtiene domicilio con información del pagador
- Mantenidos endpoints existentes de domicilio y documento con mejoras

### Mejoras en Modelos
- Agregado campo `emailPagador` en `Domicilio`
- Optimizada estructura de `Documento`
- Mejorado manejo de strings vacíos usando `isEmpty()`

### Refactorización
- Migración de `@Autowired` a inyección por constructor en:
  - `DocumentoController`
  - `DomicilioController`
  - `DocumentoService`
  - `DomicilioService`
- Renombrado de repositorios siguiendo convenciones Spring:
  - `IDocumentoRepository` -> `DocumentoRepository`
  - `IDomicilioRepository` -> `DomicilioRepository`

### Limpieza de Código
- Eliminados archivos de configuración obsoletos:
  - `TransactionConfig.java`
  - `RabbitMQConfig.java`
  - `JpaConfig.java`
- Eliminados modelos obsoletos:
  - `ChequeraMessageDto.kt`
  - `CuotaPeriodo.java`
  - `ChequeraCuotaDto.java`
- Eliminado repositorio obsoleto:
  - `IChequeraPagoRepository.java`

### Documentación
- Actualizado README.md con:
  - Nueva sección de endpoints de domicilios
  - Nueva sección de endpoints de documentos
  - Documentación de modelos actualizada
- Actualizado CHANGELOG.md con todos los cambios

## Archivos Modificados
1. `src/main/java/um/tesoreria/core/controller/DocumentoController.java`
2. `src/main/java/um/tesoreria/core/controller/DomicilioController.java`
3. `src/main/java/um/tesoreria/core/kotlin/model/Documento.kt`
4. `src/main/java/um/tesoreria/core/kotlin/model/Domicilio.kt`
5. `src/main/java/um/tesoreria/core/repository/DocumentoRepository.java` (renombrado)
6. `src/main/java/um/tesoreria/core/repository/DomicilioRepository.java` (nuevo)
7. `src/main/java/um/tesoreria/core/service/DocumentoService.java`
8. `src/main/java/um/tesoreria/core/service/DomicilioService.java`
9. `README.md`
10. `CHANGELOG.md`

## Testing
- [ ] Verificar que el nuevo endpoint `/domicilio/pagador` retorne correctamente los datos
- [ ] Verificar que la inyección por constructor funcione correctamente
- [ ] Verificar que los repositorios renombrados mantengan su funcionalidad
- [ ] Verificar que el manejo de strings vacíos sea consistente
- [ ] Verificar que la eliminación de archivos obsoletos no cause regresiones

## Documentación
- [x] Actualizado README.md
- [x] Actualizado CHANGELOG.md
- [x] Documentados nuevos endpoints
- [x] Documentados cambios en modelos

## Notas Adicionales
- Esta refactorización mejora la mantenibilidad del código
- Se ha mejorado la consistencia en el manejo de dependencias
- Se han eliminado archivos obsoletos para reducir la complejidad
- Se mantiene la compatibilidad con el sistema existente

## Relacionado
- Closes #127

---

