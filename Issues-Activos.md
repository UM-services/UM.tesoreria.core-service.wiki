# Issues Activos

## #111: Refactorización de DTOs y mejoras en servicios
**Creado:** 2025-04-20T23:48:44+00:00

**Labels:** enhancement

Title: Refactorización de DTOs y mejoras en servicios

Description:
Se han realizado varios cambios importantes en el código:

1. Refactorización de nombres de DTOs:
   - Se renombraron todas las clases DTO para seguir la convención de nomenclatura (ej: ChequeraSerieDTO -> ChequeraSerieDto)
   - Se actualizaron todas las referencias a estos DTOs en el código

2. Nuevas funcionalidades:
   - Se agregó un nuevo endpoint en LegajoController para obtener legajos por facultad
   - Se agregó un nuevo endpoint en ChequeraController para obtener cuotas y pagos de chequeras
   - Se agregó soporte para relacionar Legajo con Carrera

3. Mejoras en servicios:
   - Se renombraron interfaces de repositorios para seguir convenciones (ej: IChequeraCuotaRepository -> ChequeraCuotaRepository)
   - Se agregaron nuevos métodos en servicios para soportar las nuevas funcionalidades
   - Se mejoró el manejo de nulls usando Objects.requireNonNull()

4. Nuevos DTOs:
   - Se agregó ChequeraCuotaPagosDto para manejar cuotas con sus pagos asociados
   - Se agregó ChequeraPagoDto para representar pagos individuales
   - Se agregó CuotaPeriodoDto para manejar periodos de cuotas

5. Mejoras en la calidad del código:
   - Se agregaron aserciones para validar valores no nulos
   - Se mejoró el formateo del código para mayor legibilidad
   - Se actualizaron las dependencias y se eliminaron imports no utilizados

Impacto:
- Los cambios son compatibles con versiones anteriores ya que solo se modificaron nombres y se agregaron nuevas funcionalidades
- Se recomienda actualizar cualquier cliente que use los DTOs para usar los nuevos nombres
- Las nuevas funcionalidades proporcionan más flexibilidad para consultar datos relacionados

Testing:
- Se deben agregar pruebas unitarias para los nuevos endpoints
- Se deben verificar las nuevas relaciones entre entidades
- Se debe validar el comportamiento de los nuevos DTOs

---

