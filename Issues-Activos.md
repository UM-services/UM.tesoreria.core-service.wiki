# Issues Activos

## #91: Mejora en el Manejo de Fechas de Último Envío de Chequeras
**Creado:** 2025-02-24T11:48:13+00:00

**Milestone:** Chequeras

**Labels:** bug, enhancement

# Mejora en el Manejo de Fechas de Último Envío de Chequeras

## Descripción
Se requiere mejorar el manejo de fechas de último envío en el servicio de chequeras, implementando un manejo más robusto de valores nulos y optimizando el procesamiento de fechas.

## Problema Actual
El código actual no maneja adecuadamente los casos donde no existe un último envío, lo que puede resultar en NullPointerException. Además, el manejo de zonas horarias no es óptimo.

## Cambios Propuestos

### Manejo de Nulos
- Implementar Optional para el manejo de valores nulos
- Mejorar la cadena de llamadas para evitar NullPointerException
- Mantener consistencia en el retorno de fechas

### Optimización de Fechas
- Mejorar el ajuste de zona horaria
- Implementar manejo más claro de offset horario
- Mantener consistencia en el formato de fechas

## Tareas
- [ ] Refactorizar método findAllByPersonaLectivo
- [ ] Implementar manejo de Optional
- [ ] Mejorar manejo de zonas horarias
- [ ] Agregar tests unitarios
- [ ] Actualizar documentación
- [ ] Verificar compatibilidad con sistemas existentes

## Impacto
- Mayor robustez en el manejo de fechas
- Reducción de errores por valores nulos
- Mejor mantenibilidad del código
- Mayor claridad en el manejo de zonas horarias

## Consideraciones Técnicas
- Compatibilidad con Java 21
- Manejo de OffsetDateTime
- Procesamiento de Optional
- Zonas horarias

## Labels
- enhancement
- bugfix
- refactoring
- date-handling

## Milestone
Q2 2024 Code Quality Improvements

---

