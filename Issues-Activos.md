# Issues Activos

## #122: Implementación de endpoint para listar tarjetas de crédito activas de Mercado Pago
**Creado:** 2025-05-07T23:15:15+00:00

**Milestone:** Chequeras

**Labels:** enhancement

# Implementación de endpoint para listar tarjetas de crédito activas de Mercado Pago

## Descripción
Se ha implementado un nuevo endpoint para listar las tarjetas de crédito de Mercado Pago que están activas en el sistema.

## Cambios realizados
### Nuevos endpoints
- `GET /activos`: Lista todas las tarjetas de crédito activas

### Nuevos métodos
- `findAllByActive` en TipoChequeraMercadoPagoCreditCardRepository
- `findAllActivos` en TipoChequeraMercadoPagoCreditCardService

### Documentación
- Actualizado README.md con la documentación del nuevo endpoint
- Actualizado CHANGELOG.md con los cambios realizados

## Archivos modificados
1. `src/main/java/um/tesoreria/core/controller/TipoChequeraMercadoPagoCreditCardController.java`
   - Agregado endpoint GET `/activos`

2. `src/main/java/um/tesoreria/core/repository/TipoChequeraMercadoPagoCreditCardRepository.java`
   - Agregado método `findAllByActive`

3. `src/main/java/um/tesoreria/core/service/TipoChequeraMercadoPagoCreditCardService.java`
   - Agregado método `findAllActivos`

4. `README.md`
   - Agregada documentación del nuevo endpoint

5. `CHANGELOG.md`
   - Actualizado con los cambios realizados

## Testing
- [ ] Verificar que el endpoint `/activos` retorne correctamente las tarjetas activas
- [ ] Verificar que el endpoint maneje correctamente casos de error
- [ ] Verificar que la documentación sea clara y completa

## Notas adicionales
- El endpoint utiliza el campo `active` de tipo Byte para filtrar las tarjetas
- Se mantiene la consistencia con los endpoints existentes

---

