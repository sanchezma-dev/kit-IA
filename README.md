\# Claude Code: agentes, roles, skills y reglas



Guía sobre las distintas formas de organizar las instrucciones en Claude Code, sus diferencias y cuándo utilizar cada una.



\---



\## 1. Dónde se ubican los recursos



Cada recurso puede instalarse en un proyecto concreto o de forma global, para que esté disponible en todos tus proyectos.



| Recurso | En un proyecto | Global |

|---|---|---|

| Agentes | `.claude/agents/` | `\~/.claude/agents/` |

| Comandos | `.claude/commands/` | `\~/.claude/commands/` |

| Skills | `.claude/skills/<nombre>/SKILL.md` | `\~/.claude/skills/<nombre>/SKILL.md` |

| Reglas personales | `CLAUDE.local.md` en la raíz | Fichero común importado (sección 5) |

| Roles | Cualquier carpeta; se referencia su ruta | Cualquier carpeta; se referencia su ruta |



\*\*Nota para Windows:\*\* `\~` corresponde a `C:\\Users\\<usuario>`.



> \[!IMPORTANT]

> Si un recurso referencia la ruta de otro, debes ajustarla cuando cambies de una instalación local a una global.



\---



\## 2. Qué lee Claude Code y cuándo



Cada tipo de recurso tiene un comportamiento diferente a la hora de incorporarse al contexto de Claude Code.



| Recurso | Cuándo entra en contexto |

|---|---|

| `CLAUDE.md` y `CLAUDE.local.md` | Al abrir la sesión |

| Agentes | Claude conoce su `description`; las instrucciones completas cargan al invocarlos |

| Skills | La `description` está disponible; el contenido carga al utilizarlas |

| Roles | Solo cuando le pides explícitamente que los lea |



\---



\## 3. Opción A: equipo de subagentes



Consiste en trabajar con varios \*\*subagentes coordinados por un orquestador\*\*.



Cada rol trabaja con su propio contexto y devuelve el resultado al orquestador.



\### Ejemplo de flujo



```text

/orchestrator <tarea>

&#x20;  │

&#x20;  ├──► architect  (solo lectura)

&#x20;  │       └── Diseño → Validación del diseño

&#x20;  │

&#x20;  ├──► developer  (edita y compila)

&#x20;  │       └── Código → Validación contra el diseño

&#x20;  │

&#x20;  ├──► tester     (tests)

&#x20;  │       └── Cobertura → Validación de tests

&#x20;  │

&#x20;  └──► Informe final

```



\### Reglas de coordinación



Conviene que el orquestador tenga definido cómo actuar en cada situación.



Por ejemplo:



\- \*\*Duda bloqueante:\*\* llega al usuario y la respuesta vuelve al agente que preguntó.

\- \*\*Duda no bloqueante:\*\* se registra como `FIXME(n)` con una decisión provisional.

\- \*\*Validación fallida:\*\* se devuelve el trabajo al mismo agente, con un máximo de intentos por etapa.

\- \*\*Hallazgo del tester:\*\* el flujo vuelve al desarrollador o al arquitecto, según corresponda.



\### Configuración de los agentes



Cada agente necesita una cabecera con `name` y `description`. Sin ella, el fichero \*\*no se reconoce como agente\*\*.



Estructura básica:



```yaml

\---

name: <nombre-del-agente>

description: <qué hace y cuándo usarlo>

tools: <herramientas permitidas>

\---

```



Las herramientas deben ajustarse a la responsabilidad de cada rol:



| Rol | Responsabilidad | Herramientas habituales |

|---|---|---|

| Arquitecto | Diseña la solución, no escribe código | `Read, Grep, Glob` |

| Desarrollador | Implementa el diseño validado | `Read, Write, Edit, Grep, Glob, Bash` |

| Tester | Escribe los tests del código implementado | `Read, Write, Edit, Grep, Glob, Bash` |



Opcionalmente, también se pueden configurar:



\- `model`

\- `color`

\- `maxTurns`

\- `skills`

\- `memory`



> Consulta los ejemplos en tus agentes personales.



\#### Dónde deben estar los agentes



Los subagentes deben estar dentro de la carpeta `agents/` de `.claude`:



```text

.claude/agents/          ← solo este proyecto

\~/.claude/agents/        ← todos tus proyectos

```



\- Se pueden organizar en subcarpetas dentro de `agents/`. La identidad del agente la da su `name`, no la ruta.

\- Un `.md` en cualquier otra carpeta, o suelto en `.claude/`, no se reconoce como agente.

\- Existen otras vías (plugins, el parámetro `--agents` o la configuración de la organización), no necesarias para un proyecto personal.



\### Configuración del orquestador



El orquestador es un \*\*comando\*\*, no un agente.



Estructura básica:



```yaml

\---

description: <qué orquesta>

argument-hint: <tarea a desarrollar>

\---

```



> Consulta el ejemplo en tus comandos personales.



\#### Dónde debe estar el orquestador



Para disponer del comando `/orchestrator`, el fichero no puede estar en cualquier carpeta:



| Ubicación | Alcance |

|---|---|

| `.claude/commands/orchestrator.md` | Este proyecto |

| `\~/.claude/commands/orchestrator.md` | Todos tus proyectos |

| `.claude/skills/orchestrator/SKILL.md` | Alternativa en formato Skill |



\- El nombre del comando sale del nombre del fichero (en una Skill, del nombre de su carpeta).

\- Comando y Skill funcionan igual. Si coinciden los nombres, gana la Skill.

\- En otra carpeta sería solo un texto: podrías pedir `Sigue @<ruta>/orchestrator.md. Tarea: ...`, pero no tendrías el comando ni la sustitución de `$ARGUMENTS`.



\### Nota: qué es `$ARGUMENTS`



`$ARGUMENTS` \*\*no es una variable de entorno\*\*. Es un marcador de texto de los comandos y las Skills que se sustituye por todo lo que escribas después del nombre.



En el fichero:



```markdown

Tarea: $ARGUMENTS

```



Escribes:



```text

/orchestrator Crear GET /api/products/{id}/name

```



Claude recibe:



```text

Tarea: Crear GET /api/products/{id}/name

```



| Marcador | Qué contiene |

|---|---|

| `$ARGUMENTS` | Todo el texto escrito tras el nombre |

| `$0`, `$1` | El primer y el segundo valor (un valor con espacios va entre comillas) |



\- `Tarea:` es solo una etiqueta; puedes usar otra.

\- `argument-hint`, en la cabecera, es la ayuda que se muestra al autocompletar.

\- Si el fichero no incluye ningún marcador, Claude Code añade `ARGUMENTS: <tu texto>` al final.

\- En un rol referenciado con `@` no se sustituye: escribe la tarea en tu mensaje.

\- Un subagente no lo necesita: la tarea le llega en el mensaje de delegación.



Una \*\*variable de entorno\*\* es otra cosa: configura Claude Code. Por ejemplo, `CLAUDE\_CODE\_EXPERIMENTAL\_AGENT\_TEAMS=1`.



\### Agent Teams



Agent Teams es otra funcionalidad de Claude Code, actualmente \*\*experimental\*\*.



Permite trabajar con varias sesiones que pueden enviarse mensajes entre sí.



Se activa mediante la siguiente variable de entorno:



```bash

CLAUDE\_CODE\_EXPERIMENTAL\_AGENT\_TEAMS=1

```



\#### ¿Cuándo utilizar cada alternativa?



| Necesidad | Alternativa recomendada |

|---|---|

| Flujo secuencial (diseño → código → tests) | \*\*Subagentes + orquestador\*\* |

| Investigar en paralelo, revisar y debatir | Agent Teams |

| Cambios pequeños o trabajo conversacional | Roles en la misma sesión |



\---



\## 4. Opción B: roles en la misma sesión



Permite trabajar sin un equipo de subagentes: tú diriges el proceso y apruebas cada paso.



Cuando un rol menciona al orquestador, en este caso eres tú.



\### Formas de utilizar un rol



| Forma | Cómo utilizarlo | Contexto | Limita herramientas |

|---|---|---|---|

| Referenciar el fichero | `Actúa según @<ruta>/architect.md. Tarea: ...` | Compartido | No |

| Skill por rol (recomendada si repites) | `/rol-architect <tarea>` | Compartido | No |

| Sesión completa con un rol | `claude --agent architect` | Una sesión, un rol | Sí |



\### Dónde guardar los roles y cómo se relacionan



Los roles usados como ficheros sueltos pueden estar en \*\*la carpeta que quieras\*\*. No necesitan encadenarse entre sí (arquitecto → desarrollador → tester):



| Modo | Quién decide el orden |

|---|---|

| Equipo de subagentes | El orquestador |

| Misma sesión | Tú |



Cada rol solo necesita definir:



\- \*\*Qué recibe:\*\* por ejemplo, el desarrollador recibe un diseño.

\- \*\*Qué entrega:\*\* por ejemplo, el código y un informe.

\- \*\*Qué reglas comparte:\*\* aquí sí conviene referenciar otro fichero. Desarrollador y tester pueden leer las reglas de arquitectura del rol arquitecto, sin copiarlas.



Escribe esas referencias desde la raíz del proyecto (por ejemplo, `<carpeta-roles>/architect.md`) y actualízalas si mueves los ficheros.



En la misma sesión, lo que entrega un rol ya está en la conversación. Si abres una sesión nueva, guárdalo en un fichero y pásaselo al siguiente rol.



\### Crear una Skill por rol



Si utilizas habitualmente los mismos roles, puedes convertirlos en Skills.



Ejemplo de estructura:



```markdown

\---

name: rol-<nombre>

description: Actúa como <rol> en esta sesión

disable-model-invocation: true

\---



Lee `<ruta-del-rol>.md` y actúa con ese rol hasta que se indique otro.



Tarea: $ARGUMENTS

```



> Consulta el ejemplo en tus roles personales.



\### Flujo de trabajo recomendado



```text

┌─────────────────────┐

│      Arquitecto     │

└──────────┬──────────┘

&#x20;          ▼

┌─────────────────────┐

│ Revisión y aprobación│

└──────────┬──────────┘

&#x20;          ▼

┌─────────────────────┐

│    Desarrollador    │

└──────────┬──────────┘

&#x20;          ▼

┌─────────────────────┐

│ Revisión y aprobación│

└──────────┬──────────┘

&#x20;          ▼

┌─────────────────────┐

│       Tester        │

└─────────────────────┘

```



\### Consideraciones importantes



\- \*\*Cambio de rol:\*\* indícalo claramente. Las instrucciones anteriores siguen presentes en el contexto.

\- \*\*Revisión independiente:\*\* abre una sesión nueva para evitar que las instrucciones anteriores condicionen la revisión.

\- \*\*Modo plan:\*\* utilízalo si el arquitecto no debe editar código.

\- \*\*Parámetro `--agent`:\*\* necesita que el rol esté definido como agente, con su correspondiente cabecera. Su texto sustituye al \*system prompt\* de Claude Code.

\- \*\*CLAUDE.md:\*\* no importes todos los roles en este fichero. Se cargarían siempre y podrían mezclarse las instrucciones.



\### Combinar prompts y Skills



Además de los roles, puedes utilizar prompts específicos para separar el análisis, la implementación y los tests.



\#### Flujo de trabajo



```text

&#x20;      Prompt de análisis

&#x20;              │

&#x20;              ▼

&#x20;        Análisis y dudas

&#x20;              │

&#x20;              ▼

&#x20;   Prompt de implementación

&#x20;              │

&#x20;              ▼

&#x20;        Agente de código

&#x20;              │

&#x20;              ▼

&#x20;        Implementación

&#x20;              │

&#x20;              ▼

&#x20;      Solo si lo solicitas:

&#x20;         Prompt de tests

&#x20;              │

&#x20;              ▼

&#x20;          Skill de tests

```



\#### Consideraciones



\- El prompt de análisis no implementa código.

\- Puede utilizarse en un chat aparte o convertirse en una Skill.

\- Una Skill de tests necesita su propia cabecera, seguida de las instrucciones correspondientes.



Estructura básica:



```yaml

\---

name: <nombre-de-la-skill>

description: <qué hace y cuándo usarla>

\---

```



> Consulta los ejemplos en tus prompts y Skills personales.



\---



\## 5. CLAUDE.local.md



Contiene tus \*\*reglas personales para un proyecto\*\*: sus particularidades y las instrucciones que quieres que Claude tenga presentes durante el desarrollo.



\### Qué incluir



\- Dudas y decisiones pendientes.

\- Stack tecnológico.

\- Arquitectura y convenciones.

\- Plan previo de implementación.

\- Estilo de programación.

\- Estrategia de tests.

\- Formato de respuesta esperado.



\### Cómo funciona



\- Se carga al abrir la sesión, desde la carpeta actual y las superiores.

\- En cada carpeta se carga después de `CLAUDE.md`.

\- Los ficheros se suman, no se sustituyen.

\- Ante reglas contradictorias, Claude puede elegir cualquiera.

\- Los subagentes también reciben estas instrucciones, salvo que tengan `omitClaudeMd: true`.

\- Es orientación, no una barrera de seguridad. Las restricciones obligatorias deben imponerse mediante \*hooks\* o permisos.

\- Se recomienda mantenerlo por debajo de 200 líneas.

\- Debe añadirse al `.gitignore` del proyecto.



\### Reutilizar reglas sin duplicarlas



Para utilizar las mismas reglas en varios proyectos, crea un fichero global, por ejemplo:



`\~/.claude/reglas-comunes.md`



Después, impórtalo desde el `CLAUDE.local.md` de cada proyecto:



```markdown

@\~/.claude/reglas-comunes.md

```



Así las reglas quedan centralizadas y solo necesitas actualizarlas en un sitio.



> Consulta el ejemplo en tus plantillas personales.



\### Combinarlo con roles y agentes



Antes de utilizar conjuntamente estos recursos, comprueba que no se contradigan y elige un único criterio.



Los puntos donde suelen aparecer conflictos son:



| Área | Posibles conflictos |

|---|---|

| Estructura del proyecto | Nombres y ubicación de las clases |

| Convenciones de código | Inyección de dependencias, parámetros y comentarios |

| Modificación de ficheros | Ficheros que no se pueden modificar sin permiso |

| Estrategia de tests | Cuándo y cómo se deben escribir los tests |



\*\*Recomendación:\*\* define las reglas generales en `CLAUDE.local.md` y deja que cada agente o rol incorpore únicamente las instrucciones específicas de su responsabilidad.



\---



\## 6. Documentación oficial



Referencias oficiales de Claude Code para ampliar información y consultar los detalles de configuración.



| Tema | Documentación |

|---|---|

| Subagentes | \[Sub-agents](https://code.claude.com/docs/en/sub-agents) |

| CLAUDE.md y memoria | \[Memory](https://code.claude.com/docs/en/memory) |

| Skills | \[Skills](https://code.claude.com/docs/en/skills) |

| Agent Teams | \[Agent Teams](https://code.claude.com/docs/en/agent-teams) |



\---



<sub>Última revisión de la documentación oficial: 30/11/2026.</sub>

