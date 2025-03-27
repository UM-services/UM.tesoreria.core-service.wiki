# Issues Activos

## #103: Actualizar dependencias y ordenar resultados de MercadoPago
**Creado:** 2025-03-27T09:30:01+00:00

**Labels:** bug, enhancement, help wanted

# Actualizar dependencias y ordenar resultados de MercadoPago

## Descripción
Se requiere actualizar las dependencias del proyecto a sus últimas versiones estables y modificar la consulta de contextos activos de MercadoPago para que retorne los resultados ordenados por ID de forma descendente.

## Objetivos
### Actualizaciones de Dependencias
- Spring Boot 3.4.3 → 3.4.4
- Kotlin 2.1.10 → 2.1.20
- Spring Cloud 2024.0.0 → 2024.0.1
- Spring Boot Log4j2 3.4.3 → 3.4.4
- Springdoc OpenAPI 2.8.5 → 2.8.6

### Cambios Funcionales
- Modificar la consulta de contextos activos para ordenar por mercadoPagoContextId descendente

## Detalles Técnicos
- Actualizar versiones en pom.xml
- Renombrar método en MercadoPagoContextRepository de:
  - `findAllByActivo` a
  - `findAllByActivoOrderByMercadoPagoContextIdDesc`
- Actualizar la referencia del método en MercadoPagoContextService

## Criterios de Aceptación
- [x] Todas las dependencias actualizadas correctamente
- [x] La aplicación compila y ejecuta sin errores
- [x] Los contextos activos se retornan ordenados por ID descendente
- [x] Se mantiene la funcionalidad existente sin regresiones

## Impacto
- Mejora en la seguridad por actualizaciones de dependencias
- Mejor organización de resultados para análisis y debugging
- No requiere cambios en la base de datos

---

