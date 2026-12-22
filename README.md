# codigo-civil-formulacion-juridica

[![Versión en main](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnovanoticia%2Fcodigo-civil-formulacion-juridica%2Fmain%2Fplugin.json&query=%24.version&prefix=v&label=Versi%C3%B3n%20en%20main&color=blue)](https://github.com/novanoticia/codigo-civil-formulacion-juridica/blob/main/plugin.json)
[![Última versión publicada](https://img.shields.io/github/v/release/novanoticia/codigo-civil-formulacion-juridica?display_name=tag&label=%C3%9Altima%20versi%C3%B3n%20publicada&color=green)](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases/latest)

Skill para asistentes conversacionales (Claude de Anthropic; también compatible con las **Skills de ChatGPT**, de **Perplexity** y de **Mistral AI**) de **apoyo a la formulación jurídica de casos civiles** ya estudiados por jurista habilitado, usando el **Código Civil español** como referencia normativa primaria. Estructura el caso, jerarquiza calificaciones, identifica descartes obligatorios, detecta lagunas de información y de Derecho, anticipa riesgos procesales y somete la propia formulación a cuestionamiento argumental. **No emite dictamen ni asesora a la parte.**

> **Autor:** Pablo · [mindandhealth.org](https://mindandhealth.org) · [github.com/novanoticia](https://github.com/novanoticia)
> **Licencia:** [Apache-2.0](LICENSE)
> **Versión actual:** v0.5

**En esta página:**
[Antes de empezar](#antes-de-empezar-lee-el-manual) · [Cómo empezar](#cómo-empezar) · [Estado](#estado-del-proyecto) · [Audiencia](#audiencia-esperada) · [Qué hace](#qué-hace) · [Idiomas](#idiomas) · [Qué NO hace](#qué-no-hace) · [Instalación](#instalación) · [Privacidad](#privacidad-y-tratamiento-de-datos) · [Licencia](#licencia) · [Cómo citarlo](#cómo-citarlo)

---

## Antes de empezar: lee el manual

Antes de probar el skill, conviene leer el manual profesional. Explica encuadre, presupuestos deontológicos, anatomía de la salida, modos de invocación, convenciones de marcado, reglas duras transversales, limitaciones conocidas, recomendaciones de uso prudente y autoría:

📄 **[Manual de uso para profesionales del derecho (PDF, v0.5)](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases/download/v0.5.0/codigo-civil-formulacion-juridica-manual-v0.5.pdf)**

El PDF se descarga desde la [release v0.5.0](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases/tag/v0.5.0), no desde el repositorio, para que el paquete del plugin contenga solo texto legible.

Es un documento pensado para leer una vez antes del primer uso. Sin esa lectura, hay riesgo de tratar la herramienta como caja negra, lo que en este caso significa creer que produce dictamen jurídico cuando solo produce un andamio de calificaciones a contrastar por el jurista responsable.

---

## Cómo empezar

1. **Lee el manual** (enlace de arriba) una vez antes del primer uso.
2. **Instala el skill** donde vayas a usarlo; elige tu opción en [Instalación](#instalación).
3. **Seudonimiza el caso** y abre una conversación temporal antes de pegar nada sensible.
4. **Invoca** `/codigo-civil-formulacion-juridica` (modo `completo`) o añade un modo: `alternativas`, `lagunas`, `riesgo` o `auditoria`. El formato de entrada está en [`plantilla-caso.md`](./skills/codigo-civil-formulacion-juridica/plantilla-caso.md).
5. **Verifica** las citas marcadas `[verificar]` y el articulado vigente en fuentes oficiales antes de usar nada.

Detalle de cada paso en [Modo recomendado de uso](#modo-recomendado-de-uso-cualquier-opción).

---

## Estado del proyecto

Versión **v0.5**. Probado con cinco casos sintéticos: contractual con vicios del consentimiento y caducidad del art. 1301 CC; sucesiones con vecindad civil catalana (foral); responsabilidad extracontractual con concurrencia de culpas y vía penal alternativa; familia con custodia disputada y mediación familiar autonómica andaluza; mercantil entre empresarios sin consumo con concurso del deudor en horizonte.

> **No validado con casos reales por juristas en ejercicio.** Pendiente de prueba en despacho real antes de cualquier uso institucional.

---

## Audiencia esperada

Profesionales habilitados en derecho (abogados en ejercicio, asesores jurídicos, juristas de empresa) y estudiantes avanzados bajo supervisión académica o profesional, que quieran un andamio metodológico para preparar casos civiles destinados a uso interno: redacción de dictámenes, preparación de demandas o contestaciones, supervisión de asuntos en despacho, formación.

**No es para autoasesoramiento legal del propio usuario en asuntos personales sin mediación profesional, no es para uso por personas no cualificadas profesionalmente, no sustituye revisión humana experta, no es asesoramiento jurídico ni dictamen.**

---

## Sobre el autor

Desarrollado por **Pablo** ([mindandhealth.org](https://mindandhealth.org), GitHub: [novanoticia](https://github.com/novanoticia)) — **no jurista en ejercicio**. Es un proyecto personal con interés autodidacta en razonamiento jurídico, dogmática civil y crítica de la mediación algorítmica de la información profesional sensible.

El skill se ha construido con **asistencia de Claude (Anthropic)** en la redacción de los archivos de texto. Las decisiones de diseño, la estructura, los criterios deontológicos y la responsabilidad del contenido corresponden al autor humano. Requiere validación profesional antes de cualquier uso real.

---

## Qué hace

Recibe un caso civil real ya estudiado por un jurista habilitado y devuelve, en este orden (modo `completo`):

1. **Avisos iniciales**, si concurren: vecindad civil foral, materia consumidor, persona con medidas de apoyo (Ley 8/2021), menor de edad como parte.
2. **Caso estructurado** en formato consistente de diez apartados.
3. **Calificaciones jurídicas a considerar**: principales (las que se sostienen con los hechos disponibles) y, en su caso, a vigilar (las que requerirían más hechos acreditados).
4. **Calificaciones alternativas y descartes obligatorios**: norma especial vs CC, calificaciones concurrentes en el propio CC, otras vías de tutela, normativa imperativa que reescribe la lectura.
5. **Lagunas y plan de exploración**: lagunas de información y legales (art. 1.3 CC), traducidas en bloques operativos (documentación a recabar, pruebas a articular, investigación jurídica pendiente, fuentes externas).
6. **Riesgos procesales**: plazos (prescripción, caducidad), presupuestos procesales, legitimación con análisis de litisconsorcio cuando proceda, carga de la prueba con matizaciones del art. 752 LEC en procedimientos especiales, vías previas y resolución alternativa.
7. **Cuestionamiento argumental**: dos o tres ángulos seleccionados (steelmanning de la posición contraria, riesgos pasivos del cliente, supuestos del relato no contrastados, sesgo de disponibilidad jurisprudencial, lectura constitucional, lectura desde el Derecho de la UE, etc.).
8. **Nota final** que recuerda el carácter del documento como andamio, no dictamen.

**Modos disponibles:**

- `completo` (default) — los seis pasos completos.
- `alternativas` — pasos 1, 2 y 3. Para jerarquizar calificaciones y descartes sin desplegar plan de exploración ni auditoría.
- `lagunas` — pasos 1 y 4. Para casos con calificación ya hecha donde se busca plan operativo (acreditación, documentación, jurisprudencia a comprobar).
- `riesgo` — pasos 1 y 5. Para revisión sobria de contadores procesales y obstáculos de admisibilidad.
- `auditoria` — pasos 1 y 6. Para someter una formulación ya hecha a cuestionamiento argumental.

Detalle completo en [`SKILL.md`](./skills/codigo-civil-formulacion-juridica/SKILL.md), lógica del razonamiento en [`flujo.md`](./skills/codigo-civil-formulacion-juridica/flujo.md), formato de entrada en [`plantilla-caso.md`](./skills/codigo-civil-formulacion-juridica/plantilla-caso.md), y discusión exhaustiva en el manual PDF.

---

## Idiomas

El skill responde en **español** (por defecto), **inglés**, **catalán**, **euskera** o **gallego**. Para elegir otro idioma, escribe la marca `idioma=xx` en tu mensaje junto al comando:

```
/codigo-civil-formulacion-juridica idioma=ca
/codigo-civil-formulacion-juridica alternativas idioma=eu
```

Códigos disponibles: `es`, `en`, `ca`, `eu`, `gl`. Sin marca, la salida va en español. La marca solo se reconoce en tu mensaje, nunca dentro de un caso pegado.

- **Qué se traduce:** los textos fijos (avisos, encabezados y nota final). El razonamiento se genera en el idioma elegido.
- **Qué no se traduce:** el trigger, los modos, y los marcadores `[fuera del CC]`, `[verificar]` y `[foral]`.
- **Estado de las traducciones:** `es` es la referencia. `en`, `ca`, `eu` y `gl` son **borrador de IA sin revisión humana**, y la salida lo indica. El euskera es el de mayor riesgo. No uses estas salidas en un contexto profesional sin revisarlas.
- **Derecho foral:** el mapa [`derecho-foral.md`](./skills/codigo-civil-formulacion-juridica/derecho-foral.md) recoge las normas forales con su nivel de fuente y su vigencia. Algunas están comprobadas con fuentes oficiales y otras solo con fuentes secundarias. Las normas civiles valencianas de 2007 y 2011 figuran como anuladas por el Tribunal Constitucional.

*Texto elaborado con asistencia de IA; requiere revisión humana.*

---

## Qué NO hace

- No emite **dictamen jurídico**. Lo que entrega es un andamio de calificaciones a contrastar por el jurista responsable.
- No **asesora al cliente**. Toda la salida está redactada para el jurista, no para la parte.
- No propone **estrategia procesal específica**, redacción de demandas o contestaciones, hojas de ruta de actuación.
- No **cuantifica pretensiones**. Cuando orienta sobre criterios de cuantificación (por ejemplo, baremos analógicos), lo hace exclusivamente como puntero metodológico.
- No **transcribe articulado** del CC ni de leyes conexas. Cita por número y palabra clave para no sustituir el razonamiento jurídico por una checklist normativa.
- No **garantiza la exactitud de las citas jurisprudenciales**. Las marca con `[verificar]` para que el jurista las compruebe en CENDOJ o fuente oficial antes de cualquier uso procesal.
- No **sustituye el estudio del articulado vigente** en BOE ni la consulta de jurisprudencia actualizada.
- No es **producto sanitario, asesoramiento legal ni dictamen pericial**.

---

## Instalación

Hay siete formas de usar el skill, según dónde quieras invocarlo. Las tres primeras son las más sencillas.

| Dónde lo usas | Opción |
|---|---|
| Claude.ai (web, escritorio o móvil) | [1](#opción-1--claudeai-web-app-de-escritorio-o-móvil) |
| ChatGPT | [2](#opción-2--chatgpt-complementos) |
| Perplexity | [3](#opción-3--perplexity-skills) |
| Mistral AI | [4](#opción-4--mistral-ai-skills) |
| Claude Code, como skill suelto | [5](#opción-5--claude-code-línea-de-comandos) |
| Claude Code o Cowork, como plugin | [6](#opción-6--como-plugin-claude-code-y-cowork) |
| Cualquier otra IA | [7](#opción-7--otras-inteligencias-artificiales) |

> **Compatible con [Agent Plugins 1.0.0](https://agent-plugins.org/specification)** — el
> formato portátil de empaquetado de la Agentic AI Foundation (OpenAI, Amazon, Microsoft,
> Cursor y Vercel, con Google como *core maintainer*). El paquete lleva el manifiesto
> portable `plugin.json` en la raíz y el skill en
> `skills/codigo-civil-formulacion-juridica/`, así que cualquier cliente conformante lo
> descubre.
>
> **Funciona en ChatGPT.** El skill es texto —protocolo de razonamiento, criterios y
> plantilla, sin ejecución local—, así que se sube tal cual y funciona igual que en
> Claude. Su frontmatter valida contra el conjunto cerrado de
> [Agent Skills](https://agentskills.io/specification), que es lo que ChatGPT, claude.ai
> y la Skills API exigen para aceptar la subida: una clave de más ahí no se ignora, falla
> con error duro. Disponible también en el **plan gratuito**, con límites de uso.

### Opción 1 — Claude.ai (web, app de escritorio o móvil)

Es la vía recomendada y más rápida.

1. Descarga el paquete de instalación: **[`codigo-civil-formulacion-juridica.zip`](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases/latest/download/codigo-civil-formulacion-juridica.zip)**.
2. En Claude.ai, ve a **Ajustes → Capacidades → Skills**.
3. Asegúrate de que **Code execution and file creation** está activado.
4. Pulsa **Subir skill** (o *Upload skill*).
5. Selecciona el archivo `.zip` descargado.
6. El skill aparece en tu lista de Skills, activado por defecto.

A partir de ese momento, el skill se invoca con `/codigo-civil-formulacion-juridica` seguido opcionalmente del modo (`alternativas`, `lagunas`, `riesgo`, `auditoria`) en cualquier conversación. Si no se especifica modo, se ejecuta el modo `completo` por defecto.

> El archivo equivalente con extensión `.skill` (**[`codigo-civil-formulacion-juridica.skill`](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases/latest/download/codigo-civil-formulacion-juridica.skill)**) es el mismo paquete con extensión alternativa, presente para compatibilidad con marketplaces de terceros (Agensi, etc.). Para Claude.ai oficial hay que renombrarlo a `.zip` antes de subirlo, o simplemente usar directamente el `.zip`.

### Opción 2 — ChatGPT (Complementos)

ChatGPT instala este repositorio como **complemento**, sin descargar nada ni
reempaquetar.

1. Abre ChatGPT y **activa `Work` en el selector**.
2. Ve a **Complementos** (*Plugins*).
3. Busca el complemento por nombre, o **añádelo desde URL** con la de este
   repositorio:
   ```
   https://github.com/novanoticia/codigo-civil-formulacion-juridica
   ```

Se invoca igual que en Claude: `/codigo-civil-formulacion-juridica` seguido opcionalmente del modo.

> Funciona también en el **plan gratuito**, con límites de uso.
>
> Que la instalación sea desde la URL del repositorio, y no subiendo un zip, es
> posible porque el repo es un plugin conforme a
> [Agent Plugins 1.0.0](https://agent-plugins.org/specification): lleva el
> `plugin.json` portable en la raíz y el skill en `skills/codigo-civil-formulacion-juridica/`. El paquete
> `.zip` para las plataformas que sí lo piden está en la sección de
> [Releases](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases).

### Opción 3 — Perplexity (Skills)

Perplexity admite el mismo paquete de skill que Claude.ai, subiendo el `.zip` directamente.

1. Descarga **[`codigo-civil-formulacion-juridica.zip`](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases/latest/download/codigo-civil-formulacion-juridica.zip)**.
2. En Perplexity, entra en la gestión de **Skills** y elige **subir / importar skill**.
3. Selecciona el archivo `.zip` descargado.
4. Se invoca igual que en Claude: `/codigo-civil-formulacion-juridica` seguido opcionalmente del modo (`alternativas`, `lagunas`, `riesgo`, `auditoria`).

> **Nota técnica:** el límite de longitud del campo `description` depende de la plataforma: Perplexity valida **en bytes UTF-8** (límite 1024) y Mistral **en caracteres** (límite 500). En español, las vocales acentuadas y la `ñ` cuentan como 2 bytes. La descripción de este skill mide **485 caracteres / 493 bytes**, dentro de ambos umbrales. Si la editas, no superes los **500 caracteres** para conservar la compatibilidad con Mistral.

### Opción 4 — Mistral AI (Skills)

Mistral admite Skills en su espacio **Work**, a partir de la carpeta del skill descomprimida.

1. Descarga **[`codigo-civil-formulacion-juridica.zip`](https://github.com/novanoticia/codigo-civil-formulacion-juridica/releases/latest/download/codigo-civil-formulacion-juridica.zip)** y **descomprímelo**.
2. En Mistral AI, dentro del espacio **Work**, abre la sección de **Skills**.
3. Selecciona la **carpeta** resultante (`codigo-civil-formulacion-juridica/`, la que contiene `SKILL.md`).
4. Se invoca igual que en las demás plataformas: `/codigo-civil-formulacion-juridica` seguido opcionalmente del modo (`alternativas`, `lagunas`, `riesgo`, `auditoria`).

### Opción 5 — Claude Code (línea de comandos)

Para usar el skill desde Claude Code en tu Mac:

```bash
# Skills personales (disponibles en cualquier proyecto)
mkdir -p ~/.claude/skills
cd ~/.claude/skills
unzip /ruta/a/codigo-civil-formulacion-juridica.zip

# O bien, skills del proyecto actual
mkdir -p .claude/skills
cd .claude/skills
unzip /ruta/a/codigo-civil-formulacion-juridica.zip
```

Tras descomprimir tendrás `~/.claude/skills/codigo-civil-formulacion-juridica/` con los archivos del runtime. Claude Code lo detecta automáticamente; se invoca igual que en la app: `/codigo-civil-formulacion-juridica [modo]`.

### Opción 6 — Como plugin (Claude Code y Cowork)

Desde la v0.4 el repositorio también es un **plugin** conforme a
[Agent Plugins 1.0.0](https://agent-plugins.org/specification), el formato
portátil de la Agentic AI Foundation. Eso permite instalarlo entero en vez de
copiar la carpeta del skill:

```bash
# Probarlo sin instalar
claude --plugin-dir /ruta/al/repo

# O clonar e instalar desde el repositorio
git clone https://github.com/novanoticia/codigo-civil-formulacion-juridica
claude --plugin-dir ./codigo-civil-formulacion-juridica
```

En Cowork: comprime la **raíz del repositorio** (donde están `plugin.json`,
`.claude-plugin/` y `skills/`) y súbela en *Customize → Plugins → Upload*.

Invocado como plugin el comando queda namespaced, con el nombre del plugin por
delante. Si prefieres el `/codigo-civil-formulacion-juridica` a secas, usa la
Opción 5.

### Opción 7 — Otras inteligencias artificiales

> **Importante desde la v0.5:** si pegas el contenido a mano, pega también la carpeta `idiomas/` (los cinco catálogos) y `derecho-foral.md`. Sin ellos, las salidas en inglés, catalán, euskera o gallego no funcionan, y el mapa foral no está disponible.

El skill es texto Markdown. Cualquier asistente conversacional capaz de seguir instrucciones extensas puede aplicarlo, pegándolo como prompt inicial.

1. Abre una conversación efímera o temporal en la IA correspondiente:
   - **ChatGPT**: *Temporary Chat*.
   - **Mistral LeChat**: conversación efímera.
   - **Google Gemini**: chat temporal cuando esté disponible.
   - **LLM local** (Ollama, LM Studio): cualquier sesión nueva.
2. Pega como primer mensaje el contenido concatenado de:
   - `SKILL.md`
   - `flujo.md`
   - `plantilla-caso.md`
3. Añade al final del bloque: *«Sigue este protocolo. Espera mi caso.»*
4. La IA debería confirmar que el protocolo está cargado. A partir de ahí, invoca con `/codigo-civil-formulacion-juridica [modo]` o describe el modo en lenguaje natural si la IA no soporta comandos de barra.

> Avisos por plataforma:
> - **Meta AI en WhatsApp**: no recomendado para casos sensibles por la integración con la cuenta del usuario y la falta de un modo temporal verificable.
> - **Modelos pequeños** (≤ 7B parámetros): tienden a saltarse pasos del flujo o a generar citas jurisprudenciales inventadas con mayor frecuencia. Prefiere modelos de razonamiento de tamaño medio o grande.
> - **El modo `auditoria`** puede aplicarse a formulaciones producidas por cualquier IA para revisar su solidez con un segundo modelo distinto del primero.

### Modo recomendado de uso (cualquier opción)

Independientemente de cómo lo instales:

1. **Pseudonimiza el caso en origen** antes de pegarlo. Sustituye nombres, DNI/NIE, denominaciones sociales identificables, número de procedimiento, juzgado y partido judicial concretos, número de finca registral, datos bancarios, fechas exactas (usar marcas relativas: «hace 14 meses»). Para esta tarea puede usarse el skill complementario [`seudonimizador-clinico-juridico`](https://github.com/novanoticia/seudonimizador-clinico-juridico) en modo `B`.
2. **Activa Conversación Temporal** o equivalente antes de pegar nada sensible.
3. **Invoca** con `/codigo-civil-formulacion-juridica [modo]`.
4. **Verifica las citas marcadas `[verificar]`** en CENDOJ, BOE u otra fuente oficial antes de cualquier uso procesal o publicado.
5. **Consulta el articulado vigente en BOE** para los artículos del CC y leyes conexas citados; el skill no garantiza estar sincronizado con la última reforma.
6. **Cierra la conversación** una vez tengas el resultado en disco local, dentro del expediente del cliente.

> La pseudonimización por el jurista no resuelve por sí sola el cumplimiento del RGPD ni del secreto profesional (art. 542.3 LOPJ). El sometimiento de información profesional sensible a un sistema de IA externo puede comprometer el deber de sigilo. La compatibilidad del uso del skill con las normas profesionales aplicables debe valorarse caso por caso por el propio jurista usuario.

---

## Estructura del repositorio

```
codigo-civil-formulacion-juridica/
├── plugin.json              # Manifiesto portable (Agent Plugins 1.0.0)
├── .claude-plugin/
│   └── plugin.json          # Manifiesto de Claude Code
├── skills/
│   └── codigo-civil-formulacion-juridica/
│       ├── SKILL.md         # Descriptor del skill: trigger, modos, función
│       ├── flujo.md         # Razonamiento de los seis pasos + apéndice canónico
│       ├── plantilla-caso.md # Formato de entrada para el jurista
│       ├── derecho-foral.md # Mapa de fuentes forales
│       └── idiomas/         # Catálogos de textos fijos: es, en, ca, eu, gl
├── scripts/
│   ├── build-dist.sh        # Regenera dist/ (local, no versionado) desde skills/
│   ├── validar-idiomas.sh   # Valida catálogos, bloques, mapa foral y versiones
│   ├── pruebas-validador.sh # Mutantes contra el validador
│   └── pruebas-empaquetado.sh # Comprueba el contenido del paquete
├── LICENSE                  # Apache-2.0
├── NOTICE                   # Autoría, avisos y alcance de la licencia
├── README.md                # Este archivo
├── CHANGELOG.md             # Historial de versiones
├── SECURITY.md              # Cómo comunicar una vulnerabilidad
├── .gitignore
└── tests/
    ├── test-A-vicios-caducidad.md
    ├── test-B-sucesiones-foral.md
    ├── test-C-extracontractual-penal.md
    ├── test-D-familia-mediacion.md
    ├── test-E-mercantil-concurso.md
    └── escenarios-idioma.md
```

El paquete de la Release es ligero: contiene solo los archivos que el skill necesita en tiempo de ejecución (`SKILL.md`, `flujo.md`, `plantilla-caso.md`, `derecho-foral.md` y la carpeta `idiomas/`) más `LICENSE` y `NOTICE`. Si tienes instalada una versión anterior a la v0.5, reemplázala por el paquete completo: la anterior no incluye `idiomas/`. El directorio `tests/` agrupa los cinco enunciados sintéticos usados durante el desarrollo y queda fuera del paquete instalable; sirve como material de referencia para colaboradores y para futuras iteraciones.

---

## Encadenamiento con otros skills

Está pensado para encadenarse con los skills de pseudonimización y formulación clínica del mismo autor:

- Caso jurídico crudo → [`seudonimizador-clinico-juridico`](https://github.com/novanoticia/seudonimizador-clinico-juridico) modo `B` → `/codigo-civil-formulacion-juridica`.

El primer skill produce un texto seudonimizado con cronología consistente, apto para uso secundario (estudio, supervisión, formación). El segundo formula jurídicamente sobre ese texto. La separación de responsabilidades es deliberada: pseudonimización y formulación son operaciones distintas que conviene mantener desacopladas.

---

## Privacidad y tratamiento de datos

Este plugin **no recopila, almacena ni transmite datos**. Es un conjunto de instrucciones en texto (Markdown): no incluye servidores MCP, conectores, scripts de ejecución ni llamadas a servicios externos, y el autor no opera ningún servicio que reciba información de quien lo usa. Todo el procesamiento ocurre dentro de la conversación del usuario con la plataforma de IA que haya elegido (Claude, ChatGPT, Perplexity, Mistral u otra), y el tratamiento que esa plataforma haga de la conversación se rige por sus propias condiciones y política de privacidad.

El skill **no está diseñado para recibir datos identificables de partes reales**: pseudonimiza el caso en origen antes de pegarlo (véase «Modo recomendado de uso»).

---

## Disclaimer

Este skill es una **herramienta metodológica experimental sin validación formal**. Lo que produce es un **andamio de calificaciones**; no es dictamen jurídico, no es consulta legal, no es estrategia procesal. El uso real con casos reales es responsabilidad exclusiva del jurista habilitado que lo emplee y debe ajustarse al marco normativo aplicable (RGPD, LOPDGDD, Estatuto General de la Abogacía, secreto profesional del art. 542.3 LOPJ).

Las citas jurisprudenciales que produce el skill marcadas con `[verificar]` son orientativas y pueden contener errores en número, fecha o atribución; ninguna debe usarse en escrito procesal sin haber sido comprobada en CENDOJ, BOE u otra fuente oficial. La actualización del modelo subyacente va por detrás del BOE; leyes recientes pueden no estar reflejadas.

Ni el autor ni la herramienta ofrecen garantía alguna sobre la exactitud, idoneidad o consecuencias derivadas de su uso. Cualquier uso por personas no cualificadas profesionalmente queda fuera del alcance previsto del proyecto y bajo entera responsabilidad de quien lo realice.

---

## Referencias y atribuciones

Este skill referencia, sin reproducir literalmente, las siguientes obras y marcos:

- **Código Civil español** — Real Decreto de 24 de julio de 1889, con sus reformas posteriores. Referencia normativa primaria del skill.
- **LEC** — Ley 1/2000, de Enjuiciamiento Civil. Referencia procesal central.
- **LOPJ** — Ley Orgánica 6/1985 del Poder Judicial. Citada respecto al secreto profesional (art. 542.3) y a aspectos competenciales.
- **RGPD** — Reglamento (UE) 2016/679. Citado para el régimen de pseudonimización (art. 4.5) y categorías especiales de datos (art. 9).
- **LOPDGDD** — Ley Orgánica 3/2018, de Protección de Datos Personales y garantía de los derechos digitales (España).
- **TRLC** — Texto Refundido de la Ley Concursal (RDLeg 1/2020), con sus reformas.
- **Ley 8/2021** — Reforma del régimen de capacidad y medidas de apoyo a personas con discapacidad.
- **RDL 1/2007** — Texto Refundido de la Ley General para la Defensa de los Consumidores y Usuarios.
- **Compilaciones y leyes civiles forales**: Código Civil de Catalunya (Llei 10/2008 y reformas), Código del Derecho Foral de Aragón, Compilación Navarra (Fuero Nuevo), Ley de Derecho Civil Foral del País Vasco, Ley de Derecho Civil de Galicia, Compilación de Derecho Civil de las Islas Baleares.

Toda referencia es nominativa y conceptual. El usuario es responsable de cumplir las condiciones de licencia o derechos de autor de cualquier material consultado a partir de estas referencias.

---

## Asistencia de IA

Este skill ha sido elaborado con asistencia de **Claude (Anthropic)** en la redacción del `SKILL.md`, el `flujo.md` y la plantilla de caso. El diseño conceptual, la decisión sobre estructura, los criterios deontológicos, la selección de los pasos del flujo, las reglas duras transversales y la validación con casos ficticios son del autor humano. La asistencia de IA se ha empleado como herramienta de redacción y de iteración, no como autoría conceptual. Las traducciones a inglés, catalán, euskera y gallego son igualmente texto de IA sin revisión humana. Requiere revisión profesional adicional antes de cualquier uso real.

---

## Licencia

[Apache License 2.0](LICENSE) (`Apache-2.0`). Copyright (c) 2026 Pablo — mindandhealth.org · github.com/novanoticia.

Permite usar, modificar y redistribuir el material, incluso comercialmente, conforme al texto íntegro de `LICENSE`. Al redistribuir, conserva la licencia y los avisos aplicables de autoría y atribución, incluye `NOTICE` e indica los archivos modificados. Se distribuye sin garantías; Apache 2.0 incluye una concesión de patentes y no concede derechos sobre marcas.

El cambio se aplica al material original del proyecto. Las referencias y materiales de terceros conservan sus propios derechos y condiciones; en particular, esta licencia no relicencia clasificaciones, publicaciones ni normas externas. Las salidas generadas sobre casos concretos no quedan automáticamente sujetas a esta licencia.

Las versiones ya distribuidas bajo CC BY 4.0 conservan los permisos concedidos. Los manuales PDF (publicados como adjuntos de las releases; antes, en `docs/`) se mantienen como documentos históricos bajo la licencia indicada en ellos; no se sustituyen retroactivamente los archivos de releases anteriores. Véase `NOTICE`.

---

## Cómo citarlo

Si lo referencias en un trabajo o adaptación:

> Pablo (2026). *codigo-civil-formulacion-juridica* (v0.5). Skill de apoyo a la formulación jurídica civil para juristas habilitados. mindandhealth.org · github.com/novanoticia/codigo-civil-formulacion-juridica

---

## Feedback y contribuciones

Cualquier feedback profesional es valioso, especialmente sobre: errores doctrinales en la salida del skill, omisión de calificaciones obligatorias en supuestos típicos, fallos en la detección de los avisos iniciales (foral, consumidor, discapacidad, menor), citas jurisprudenciales inventadas o desplazadas en el tiempo, casos donde el régimen normativo aplicable está fuera del CC y el skill no deriva correctamente, sugerencias de modos adicionales o de ángulos de cuestionamiento argumental no recogidos.

El autor puede ser contactado a través de [mindandhealth.org](https://mindandhealth.org). Issues y pull requests en GitHub también son bienvenidos. Las contribuciones de **juristas habilitados** que quieran probar el skill con casos reales (sometidos a la pseudonimización adecuada) son especialmente valoradas, porque a partir de la versión actual el principal vector de mejora ya no son las rondas con casos ficticios sino el contacto con casos reales en despacho.

Más detalles sobre el skill, sus limitaciones y su uso prudente en el manual PDF.

Nota sobre esta actualización de licencia: preparada con asistencia de IA (Codex, OpenAI); pendiente de revisión humana.
