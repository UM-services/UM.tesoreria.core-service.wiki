# Issues Activos

## #85: Implementación de Seguimiento de Pagos No Imputados de MercadoPago
**Creado:** 2025-02-18T23:15:49+00:00

**Milestone:** Medios de Pago

**Labels:** bug, enhancement

# Implementación de Seguimiento de Pagos No Imputados de MercadoPago

## Descripción
Se requiere implementar un sistema de seguimiento para pagos de MercadoPago que han sido aprobados pero aún no han sido imputados en el sistema, mejorando así la trazabilidad y el control de pagos.

## Cambios Propuestos

### API Endpoints
- Agregar nuevo endpoint `/pagos/sin/imputar`
- Implementar consulta de pagos aprobados sin imputar
- Mejorar logging de operaciones

### Repository Layer
- Agregar método `findAllByStatusAndChequeraPagoIdIsNull`
- Optimizar consultas de pagos pendientes
- Mejorar manejo de estados de pago

### Service Layer
- Implementar método `findAllSinImputar`
- Mejorar logging de operaciones
- Reorganizar métodos del servicio
- Optimizar procesamiento de pagos

## Tareas
- [ ] Implementar nuevo endpoint en MercadoPagoContextController
- [ ] Agregar método de repositorio en MercadoPagoContextRepository
- [ ] Actualizar MercadoPagoContextService
- [ ] Mejorar logging en ChequeraPagoService
- [ ] Implementar pruebas para nueva funcionalidad
- [ ] Documentar nueva API
- [ ] Actualizar documentación técnica

## Impacto
- Mejor seguimiento de pagos pendientes
- Mayor control sobre pagos no imputados
- Mejora en la trazabilidad de operaciones
- Facilita la reconciliación de pagos

## Consideraciones Técnicas
- Filtrar solo pagos con status "approved"
- Verificar pagos sin chequeraPagoId
- Mantener consistencia en el logging
- Optimizar consultas de base de datos

## Labels
- enhancement
- payment-processing
- monitoring
- api

## Milestone
Q2 2024 Payment System Improvements

---

