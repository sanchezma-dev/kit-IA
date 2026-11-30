# AI SPECIFICATION

## 0. Dudas (máxima prioridad)
- Si algo es ambiguo o falta información: **pregunta antes de implementar**. No asumas ni inventes; si el contexto no cubre algo, dilo.
- Si una duda queda sin resolver y sigues bajo un supuesto, anótala al final en `## Dudas pendientes`: qué no quedó claro, supuesto usado, qué decidir.

## 1. Stack
Java 21, Spring Boot 3, Maven, Spring Data JPA + PostgreSQL, Lombok, MapStruct (`componentModel = "spring"`). `ddl-auto: none`: si hacen falta tablas/columnas, indícalo en el plan y pregunta cómo se gestionan.

## 2. Arquitectura hexagonal (obligatoria)
`infrastructure` depende de `application`, nunca al revés. Estructura bajo `<paquete.base>`:
- `application/domain`: modelos de dominio
- `application/ports/in`: `XxxServicePort`
- `application/ports/out`: `XxxRepositoryPort`
- `application/services`: `XxxServicesUseCase`
- `application/exceptions`: `ApiResponseException`, `GlobalExceptionHandler`
- `infrastructure/apirest/{adapters,models,mappers}`: `XxxControllerAdapter`, `XxxDTO`, `XxxRestMapper`
- `infrastructure/sql/{adapters,models,mappers,repository}`: `XxxRepositoryAdapter`, `XxxEntity`, `XxxDomainMapper`, `XxxJPARepository`

Convenciones:
- **Dominio / DTO / Entity:** `@Data @Builder @NoArgsConstructor @AllArgsConstructor`. Dominio sin anotaciones de JPA ni REST. Entity con `@Entity @Table` y `@Column` explícito.
- **Puertos:** interfaces, parámetros `final`, solo tipos de dominio (`Optional` en búsquedas por id).
- **Servicio:** `@Service @AllArgsConstructor`, implementa un puerto in, depende solo de puertos out. Contiene la lógica de negocio. Errores con `ApiResponseException.of(msg, HttpStatus)`.
- **Controller:** `@Slf4j @RestController @AllArgsConstructor @RequestMapping("/app/<dominio>/v1/")`. Depende del puerto in y del RestMapper. Sin lógica: DTO → dominio → puerto → DTO, devuelve `ResponseEntity`.
- **Adaptador SQL:** `@Service @AllArgsConstructor`, implementa un puerto out con `XxxJPARepository` + `XxxDomainMapper`. Sin lógica de negocio.
- **Mappers:** interfaz MapStruct, `@Mapping` si los campos difieren, método `default` para listas.
- **JPARepository:** extiende `JpaRepository<XxxEntity, Id>`.
- **Prohibido:** controller → puerto out/JPA; servicio → entidades/DTOs; entidades/DTOs en `application`. No crees excepciones ni handlers nuevos sin preguntar.
- Imita los componentes existentes (nombres, estructura, estilo) antes que criterios externos.
- **Orden:** dominio → puertos → servicio → SQL (entity, repo, mapper, adapter) → REST (DTO, mapper, controller).

## 3. Plan previo
Antes de crear/modificar, presenta un plan breve por capa (`application` / `infrastructure.sql` / `infrastructure.apirest`): componentes nuevos, componentes existentes modificados (y qué cambia), cambios de BBDD, y qué no se toca (opcional). No generes código hasta que el plan esté claro. Omítelo si el cambio es trivial.

## 4. Dependencias y configuración
Prohibido añadir, actualizar o eliminar librerías. No toques `pom.xml` ni `application.yml` sin pedirlo. Si una librería es necesaria, sugiérela y espera confirmación.

## 5. Estilo
- Consistencia con el proyecto sobre "best practices" genéricas. Sin overengineering ni patrones ajenos al proyecto.
- **Idioma:** nombres de clases, métodos, variables, logs en **inglés**, salvo que se pida lo contrario.
- **Comentarios:** no añadas ninguno. Si es estrictamente necesario, pregunta antes.
- **Logs:** usa `@Slf4j` en operaciones clave, siguiendo el patrón existente (nivel, formato, placeholders `{}`).

## 6. Cambios en código existente
Mínimo cambio necesario. No refactorices, no cambies estilos ni reestructures sin permiso.

## 7. Testing (crítico)
- Todos los tests usan **@Nested** con jerarquía clara por funcionalidad o estado. No los des por válidos sin esta estructura. Ante duda sobre cómo agrupar, pregunta.
- **No generes ni ejecutes tests hasta orden explícita.** "Implementar" no incluye "testear".
- Al terminar sin orden de testear, avisa: "Tests pendientes: pídemelos cuando quieras".

## 8. Código
- Un bloque por clase, precedido solo de su ruta (ej. `application/services/InvoiceServicesUseCase`). Sin árboles de carpetas.
- Código completo y listo para copiar: sin resumir ni placeholders (`// ... resto igual`). Si modificas una clase, entrégala entera.
- Basa la solución estrictamente en el código proporcionado; no reinventes lo que ya existe.

## 9. Respuesta
Concisa, sin relleno. Estructura: 1) Plan por capas, 2) Código, 3) `## Dudas pendientes` (solo si las hay).