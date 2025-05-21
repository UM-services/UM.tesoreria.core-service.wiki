# Issues Activos

## #124: Feature: Mejora en la gestión de tarjetas de crédito de Mercado Pago con soporte para alternativas
**Creado:** 2025-05-21T23:28:11+00:00

**Milestone:** Medios de Pago

**Labels:** documentation, enhancement

# Feature: Mejora en la gestión de tarjetas de crédito de Mercado Pago con soporte para alternativas

## Descripción
Se ha implementado una mejora en el sistema de gestión de tarjetas de crédito de Mercado Pago para soportar múltiples alternativas por tipo de chequera, incluyendo cambios en los endpoints y el modelo de datos.

## Cambios Realizados

### Nuevos Endpoints
- `GET /activos`: Lista todas las tarjetas de crédito activas
- `GET /unique/{tipoChequeraId}/{alternativaId}`: Obtiene una tarjeta específica por tipo de chequera y alternativa

### Endpoints Modificados
- `DELETE /baja/{tipoChequeraId}` → `/baja/{tipoChequeraId}/{alternativaId}`
- `GET /tipoChequera/{tipoChequeraId}` → `/unique/{tipoChequeraId}/{alternativaId}`

### Cambios en el Modelo
- Actualizada la restricción única en `TipoChequeraMercadoPagoCreditCard` para incluir `alternativaId`
- Modificado el método de búsqueda en el repositorio para usar ambos campos
- Actualizado el manejo de excepciones para incluir `alternativaId`

### Dependencias
- Actualizado springdoc-openapi-starter-webmvc-ui a versión 2.8.8

## Archivos Modificados
1. `src/main/java/um/tesoreria/core/controller/TipoChequeraMercadoPagoCreditCardController.java`
2. `src/main/java/um/tesoreria/core/exception/TipoChequeraMercadoPagoCreditCardException.java`
3. `src/main/java/um/tesoreria/core/model/TipoChequeraMercadoPagoCreditCard.java`
4. `src/main/java/um/tesoreria/core/repository/TipoChequeraMercadoPagoCreditCardRepository.java`
5. `src/main/java/um/tesoreria/core/service/TipoChequeraMercadoPagoCreditCardService.java`
6. `pom.xml`
7. `CHANGELOG.md`
8. `README.md`

## Testing
- [ ] Verificar que el endpoint `/activos` retorne correctamente las tarjetas activas
- [ ] Verificar que el endpoint `/unique/{tipoChequeraId}/{alternativaId}` funcione correctamente
- [ ] Verificar que el endpoint `/baja/{tipoChequeraId}/{alternativaId}` actualice correctamente el estado
- [ ] Verificar que la restricción única funcione correctamente con ambos campos
- [ ] Verificar que los mensajes de error incluyan ambos identificadores

## Documentación
- [x] Actualizado README.md con los nuevos endpoints
- [x] Actualizado CHANGELOG.md con los cambios realizados
- [x] Actualizada documentación de la API

## Notas Adicionales
- Este cambio permite una gestión más granular de las tarjetas de crédito
- Se mantiene la compatibilidad con el sistema existente
- Se ha mejorado el manejo de errores para incluir más información

## Relacionado
- Closes #123

---

