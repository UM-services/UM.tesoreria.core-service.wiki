# Issues Activos

## #99: Agregar funcionalidad para marcar chequeras como enviadas
**Creado:** 2025-03-09T18:20:42+00:00

**Labels:** bug, enhancement

# Agregar funcionalidad para marcar chequeras como enviadas

## Descripción
Se necesita implementar la capacidad de marcar una chequera como enviada a través de un nuevo endpoint REST. Esto permitirá actualizar el estado de envío de las chequeras en el sistema.

## Cambios Necesarios
- [x] Agregar endpoint POST `/mark/sent/{facultadId}/{tipoChequeraId}/{chequeraSerieId}`
- [x] Implementar método `markSent` en `ChequeraSerieService`
- [x] Agregar formato de fecha para `ultimoEnvio` en `ChequeraSerie`
- [x] Implementar logging para seguimiento de cambios

## Detalles Técnicos
- El endpoint debe retornar la chequera actualizada
- El campo `enviado` debe actualizarse a 1
- Se debe mantener registro de la operación en los logs
- El formato de fecha para `ultimoEnvio` debe ser "yyyy-MM-dd'T'HH:mm:ssZ"

## Pruebas
- [ ] Verificar que el endpoint responde correctamente
- [ ] Comprobar que el campo enviado se actualiza
- [ ] Validar el formato de fecha en la respuesta
- [ ] Verificar los logs de la operación

## Impacto
Este cambio afecta al módulo de chequeras y es necesario para el proceso de gestión de envíos.

## Relacionado con
- Sistema de envío de chequeras
- Gestión de estados de chequeras

/label enhancement
/milestone v2024.02

---

