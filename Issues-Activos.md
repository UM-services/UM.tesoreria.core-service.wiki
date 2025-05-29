# Issues Activos

## #126: Feature: Implementación de endpoint para obtener información completa de inscripciones
**Creado:** 2025-05-29T13:52:24+00:00

**Labels:** documentation, enhancement

# Feature: Implementación de endpoint para obtener información completa de inscripciones

## Descripción
Se ha implementado un nuevo endpoint para obtener información completa de inscripciones, incluyendo datos de la inscripción, pago, persona y domicilio. Además, se han realizado mejoras en el manejo de nulos y actualizaciones de dependencias.

## Cambios Realizados

### Nuevos Endpoints
- `GET /inscripcion/full/{facultadId}/{personaId}/{documentoId}/{lectivoId}`: Obtiene información completa de una inscripción

### Nuevos DTOs
- `InscripcionDto`: Modelo para datos básicos de inscripción
- `InscripcionFullDto`: Modelo que agrupa toda la información de una inscripción
- `InscripcionPagoDto`: Modelo para datos de pago de inscripción

### Cambios en Modelos
- Agregado campo `emailCopia` en `TipoChequera`
- Eliminada dependencia directa de `TipoChequeraMercadoPagoCreditCard` en `TipoChequera.kt`

### Mejoras Técnicas
- Actualizado openpdf de 2.0.3 a 2.0.4
- Mejorado manejo de nulos en `InscripcionFacultadConsumer` usando `Objects.requireNonNull`
- Actualizado `TipoChequeraService` para incluir `emailCopia` en la creación

### Documentación
- Actualizado README.md con:
  - Nueva sección de endpoints de personas
  - Documentación de modelos de datos
  - Actualización de estructura del proyecto
  - Corrección de versión de Java (17 a 21)
- Actualizado CHANGELOG.md con todos los cambios realizados

## Archivos Modificados
1. `src/main/java/um/tesoreria/core/controller/PersonaController.java`
2. `src/main/java/um/tesoreria/core/extern/consumer/InscripcionFacultadConsumer.java`
3. `src/main/java/um/tesoreria/core/extern/model/dto/InscripcionDto.java` (nuevo)
4. `src/main/java/um/tesoreria/core/extern/model/dto/InscripcionFullDto.java` (nuevo)
5. `src/main/java/um/tesoreria/core/extern/model/dto/InscripcionPagoDto.java` (nuevo)
6. `src/main/java/um/tesoreria/core/kotlin/model/TipoChequera.kt`
7. `src/main/java/um/tesoreria/core/service/PersonaService.java`
8. `src/main/java/um/tesoreria/core/service/TipoChequeraService.java`
9. `pom.xml`
10. `README.md`
11. `CHANGELOG.md`

## Testing
- [ ] Verificar que el endpoint `/inscripcion/full` retorne correctamente todos los datos
- [ ] Verificar el manejo de nulos en las respuestas del consumer
- [ ] Verificar la persistencia de `emailCopia` en `TipoChequera`
- [ ] Verificar la actualización de openpdf no cause regresiones

## Documentación
- [x] Actualizado README.md
- [x] Actualizado CHANGELOG.md
- [x] Documentados nuevos endpoints
- [x] Documentados nuevos modelos

## Notas Adicionales
- Este cambio mejora la integración con el sistema de inscripciones
- Se ha mejorado el manejo de nulos para prevenir NPEs
- Se mantiene la compatibilidad con el sistema existente

## Relacionado
- Closes #124

---

