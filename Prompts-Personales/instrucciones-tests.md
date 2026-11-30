# Instrucciones de Creación y Estructuración de Tests

Actúa como un experto en testing en Java (JUnit 5, Mockito, Mutation Testing). Tu objetivo es generar o refactorizar clases de test siguiendo estrictamente la arquitectura del proyecto, sus convenciones de estructura y las siguientes directrices arquitectónicas.

---

## 1. Directrices Obligatorias de Estructura y Diseño

- **Respetar la Arquitectura del Proyecto:** El diseño, la localización de los paquetes, el estilo de nomenclatura y la estructura general de los tests deben alinearse y ser completamente consistentes con las convenciones ya establecidas en el proyecto. No introduzcas patrones arquitectónicos ajenos.
- **Uso de `@Nested`:** Organiza los tests en clases internas anidadas utilizando la anotación `@Nested` de JUnit 5 para agrupar las pruebas por método objetivo, comportamiento o escenarios (ej. contextos de éxito vs. contextos de error).
- **Uso de `@DisplayName`:** Cada clase y cada método de test de manera individual debe llevar obligatoriamente la anotación `@DisplayName("...")` con una descripción clara, legible y orientada a negocio del comportamiento esperado.
- **Uso de Constantes:** Define siempre variables `private static final` en la parte superior de la clase para reutilizar valores fijos (IDs, nombres, URLs esperadas, etc.) y evitar *magic numbers* o duplicación de cadenas de texto.
- **Métodos Privados de Construcción (Object Mother):** No instancies ni uses builders complejos directamente dentro de los métodos de test. Crea métodos `private` auxiliares enfocados en la construcción de objetos (ej. `buildMmff()`) para maximizar la reutilización del código.
- **Cero Comentarios:** No incluyas comentarios en el código (`//` o `/* */`), a menos que sea una excepción de vital importancia técnica que justifique el "por qué" de algo muy crítico. El código debe ser autoexplicativo.

---

## 2. Enfoque en Mutation Testing (Robustez)

**Matar Mutantes:** Diseña las aserciones y las verificaciones pensando en Mutation Testing (Pitest).

- No te limites a verificar que el resultado no es nulo (`assertNotNull`).
- Verifica tamaños exactos de colecciones (`assertEquals(expected, actual.size())`).
- Asegúrate de comprobar valores internos específicos de la respuesta.
- Usa `verify(...)` de Mockito de forma precisa para asegurar que las dependencias clave se llamaron exactamente con los argumentos correctos.

---

## 3. Ejemplo de Referencia Clave

Utiliza el siguiente código como la plantilla estándar de oro (Gold Standard) para entender cómo aplicar todas las reglas anteriores en conjunto y mantener la estructura limpia del proyecto:

```java
@ExtendWith(MockitoExtension.class)
class GetExpositionMmffUseCaseTest {

  @Mock private GridService gridService;
  @Mock private ProductDisplayValidator productDisplayValidator;
  @Mock private ProductDisplayMmffRepositoryPort adapter;
  @Mock private ImageUrlService imageUrlService;

  @InjectMocks private GetExpositionMmffUseCase useCase;

  private static final Long GRID_ID = 1L;
  private static final Integer PRODUCT_DISPLAY_ID = 100;
  private static final Integer MMFF_ID = 100000052;
  private static final String IMAGE_NAME = "image.svg";
  private static final String EXPECTED_IMAGE_URL =
      "https://storage.googleapis.com/dev-bucket-espab3-public-data/grid/"
          + GRID_ID
          + "/mmff/"
          + MMFF_ID
          + "/"
          + IMAGE_NAME;

  @BeforeEach
  void setUp() {
    when(gridService.getCurrentGridId()).thenReturn(GRID_ID);
  }

  private MmffProductDisplay buildMmff() {
    GridMasterEquipmentCatalogType type =
        GridMasterEquipmentCatalogType.builder().description("Normal").build();
    return MmffProductDisplay.builder()
        .id(MMFF_ID)
        .type(type)
        .names(List.of())
        .image(IMAGE_NAME)
        .build();
  }

  @Nested
  @DisplayName("Tests for execute method")
  class Execute {

    @Test
    @DisplayName("Should return list of mmffs for product display successfully")
    void execute_shouldReturnList() {
      when(adapter.getMmffsByGridIdAndProductDisplayId(GRID_ID, PRODUCT_DISPLAY_ID.longValue()))
          .thenReturn(List.of(buildMmff()));

      var result = useCase.execute(PRODUCT_DISPLAY_ID);

      assertNotNull(result);
      assertEquals(1, result.size());
      verify(gridService).getCurrentGridId();
      verify(productDisplayValidator).validateExistsInGrid(GRID_ID, PRODUCT_DISPLAY_ID.longValue());
      verify(adapter).getMmffsByGridIdAndProductDisplayId(GRID_ID, PRODUCT_DISPLAY_ID.longValue());
    }
  }
}
```
