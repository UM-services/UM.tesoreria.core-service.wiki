# Issues Activos

## #138: Refactoring: Eliminación de prefijo 'I' en repositorios y actualización de documentación
**Creado:** 2025-06-16T17:31:51+00:00

**Labels:** documentation, enhancement, cleanup, dependencies

# Refactoring: Eliminación de prefijo "I" en repositorios y actualización de documentación

## Descripción

Este conjunto de cambios incluye refactoring de código y actualización de documentación basado en los commits verificables del repositorio local.

## Cambios Específicos

### Refactoring de Repositorios
- **Renombrado masivo de repositorios**: Eliminación del prefijo "I" en interfaces de repositorio siguiendo convenciones de Spring
  - `IArancelPorcentajeRepository.java` → `ArancelPorcentajeRepository.java`
  - `IArancelTipoRepository.java` → `ArancelTipoRepository.java`
  - `IArticuloRepository.java` → `ArticuloRepository.java`
  - `IAsientoRepository.java` → `AsientoRepository.java`
  - `IBajaRepository.java` → `BajaRepository.java`
  - `IBuildRepository.java` → `BuildRepository.java`
  - `ICargoMateriaRepository.java` → `CargoMateriaRepository.java`
  - `ICarreraChequeraRepository.java` → `CarreraChequeraRepository.java`
  - Y múltiples repositorios adicionales

### Actualización de Dependencias
- **SpringDoc OpenAPI**: Actualizado de 2.8.8 a 2.8.9
- **OpenPDF**: Actualizado de 2.0.5 a 2.2.1

### Nuevas Funcionalidades
- **Nuevo modelo de búsqueda**: `TipoChequeraSearch.java` agregado para funcionalidad de búsqueda
- **Mejoras en controladores**: Actualizaciones en `TipoChequeraController.java` y `TipoChequeraMercadoPagoCreditCardController.java`

### Documentación
- **README.md**: Actualización de versiones de dependencias y correcciones de información técnica
- **CHANGELOG.md**: Limpieza de información no verificable y documentación de cambios reales

## Commits Relacionados

### Commits de Refactoring y Limpieza
- `42b667c` - chore(cleanup): remove obsolete files and improve SpoterService
- `1cc4146` - Merge PR #131: Limpieza de código y mejoras en gestión de domicilios
- `a8b9de1` - refactor(domicilio): improve dependency injection and add pagador endpoint

### Commits de Optimización de Rendimiento
- `8a93581` - Merge PR #137: Optimización de rendimiento en calculatedeuda con computación paralela
- `c6632e9` - perf(calculateDeuda): implement parallel computation with CompletableFuture

### Commits de Documentación
- `a7e078b` - Merge PR #135: Actualización de documentación y limpieza de código
- `cc5be90` - docs(changelog): actualiza documentación con cambios verificables

## Archivos Modificados

### Documentación
- `CHANGELOG.md` - 74 líneas modificadas
- `README.md` - 26 líneas modificadas

### Configuración
- `pom.xml` - 4 líneas modificadas (actualizaciones de dependencias)

### Código Fuente
- Múltiples archivos de repositorio renombrados (eliminación de prefijo "I")
- `TipoChequeraController.java` - 6 líneas agregadas
- `TipoChequeraMercadoPagoCreditCardController.java` - 6 líneas agregadas
- `TipoChequera.kt` - 2 líneas eliminadas
- `ProveedorSearch.java` - 2 líneas agregadas
- `TipoChequeraSearch.java` - 35 líneas agregadas (nuevo archivo)

## Impacto

### Verificable
- **Mejora de convenciones**: Eliminación de prefijo "I" en repositorios para seguir estándares de Spring
- **Actualización de dependencias**: Versiones más recientes de SpringDoc OpenAPI y OpenPDF
- **Nueva funcionalidad**: Sistema de búsqueda para TipoChequera

### No Verificable
- Fechas específicas de implementación
- Razones detalladas para cada cambio
- Impacto en rendimiento de las actualizaciones de dependencias
- Prioridad de los cambios

## Labels Aplicables

- `cleanup` - Para el refactoring de repositorios y limpieza de código
- `dependencies` - Para las actualizaciones de dependencias
- `documentation` - Para las actualizaciones de README y CHANGELOG
- `enhancement` - Para las nuevas funcionalidades agregadas

## Notas

- Todos los cambios documentados son verificables directamente del código fuente y historial de git
- No se incluyen fechas de implementación ya que no pueden ser determinadas del contexto actual
- Los commits referenciados son reales y verificables del historial de git
- La información de impacto se basa únicamente en los cambios observables en el código 

---

