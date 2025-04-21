# Issues Activos

## #113: Eliminación de parámetro geograficaId en endpoint de ChequeraSerie
**Creado:** 2025-04-21T17:27:30+00:00

**Milestone:** Chequeras

**Labels:** enhancement

# Breaking Change: Eliminación de parámetro geograficaId en endpoint de ChequeraSerie

## Descripción
Se ha eliminado el parámetro `geograficaId` del endpoint `/lectivo/{facultadId}/{lectivoId}` en el controlador `ChequeraSerieController`. Este cambio afecta a todos los clientes que consumen este endpoint.

## Cambios realizados
- Eliminado parámetro `geograficaId` del endpoint `/lectivo/{facultadId}/{lectivoId}`
- Modificado método de búsqueda para usar `findAllByLectivoIdAndFacultadId`
- Eliminado método `findAllByFacultadIdAndGeograficaIdAndLectivoId` del repositorio
- Eliminado método `findAllByLectivo` del servicio

## Impacto
- Los clientes existentes que envían el parámetro `geograficaId` fallarán
- Necesario actualizar la documentación de la API
- Requiere actualización de los sistemas que consumen este endpoint

## Acciones requeridas
1. Actualizar la documentación de la API
2. Notificar a los equipos que consumen este endpoint
3. Considerar implementar un período de deprecación
4. Actualizar los sistemas cliente para eliminar el envío del parámetro `geograficaId`

---

