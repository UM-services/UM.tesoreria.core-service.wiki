# Issues Activos

## #101: Implementar sistema de verificación de mensajes para chequeras
**Creado:** 2025-03-22T11:50:56+00:00

**Labels:** enhancement

# Implementar sistema de verificación de mensajes para chequeras

## Descripción
Se requiere implementar un sistema de verificación de mensajes para el proceso de chequeras que permita rastrear y validar los mensajes enviados a través del sistema de colas.

## Objetivos
- Crear entidad `ChequeraMessageCheck` para almacenar información de verificación
- Implementar repositorio y servicio para gestionar los registros de verificación
- Agregar endpoint REST para consultar y crear registros de verificación
- Integrar UUID en los mensajes de chequera para su trazabilidad
- Implementar logging detallado para debugging

## Detalles Técnicos
- Crear nueva entidad JPA con los campos:
  - chequeraMessageCheckId (UUID)
  - facultadId (Integer)
  - tipoChequeraId (Integer)
  - chequeraSerieId (Long)
  - payload (String)
- Implementar endpoints REST:
  - GET /{chequeraMessageCheckId}
  - POST /
- Agregar campo UUID en ChequeraMessageDto
- Implementar manejo de excepciones apropiado

## Criterios de Aceptación
- [x] Los mensajes de chequera deben incluir un UUID único
- [x] Se debe poder consultar el estado de un mensaje por su ID
- [x] El sistema debe registrar logs detallados para debugging
- [x] Manejo apropiado de errores con mensajes claros
- [x] Documentación de los nuevos endpoints

## Impacto
Este cambio mejorará la trazabilidad de los mensajes en el sistema de chequeras y facilitará la detección y resolución de problemas.

---

