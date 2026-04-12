<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | Español | <a href="README.zh-TW.md">繁體中文</a>
</p>

Complemento de marketplace para Claude Code / Cursor: habilidad de verificación de la **fase 3 de design-dna** con **verificación visual en el navegador**. Tras generar HTML a partir del JSON de Design DNA y el contenido, recopila los recursos de la página mediante inspección de consola y red, compara capturas sección por sección con el sitio de referencia, muestrea fotogramas de animación y guía un bucle de corrección hasta que el resultado esté listo para producción.

## Requisitos

- [Node.js](https://nodejs.org/) instalado
- Poder ejecutar comandos `npx`

### Opcional (verificación completa)

- [Playwright](https://playwright.dev/) — lo usa `web-shader-extractor` para recopilar recursos
- Herramientas MCP del navegador — alternativa cuando Playwright no está disponible

### Habilidades auxiliares (recomendadas)

Aportan conocimiento de dominio para una verificación profunda de efectos:

```bash
npx skills add https://github.com/lixiaolin94/skills --skill web-shader-extractor
npx skills add https://github.com/greensock/gsap-skills --skill gsap-scrolltrigger
npx skills add https://github.com/sickn33/antigravity-awesome-skills --skill 3d-web-experience
```

## Instalación

### Instalación rápida (recomendada)

```bash
npx skills add zanwei/harness-design
```

### Instalación por agente

```bash
# Solo Cursor, global, no interactivo
npx skills add zanwei/harness-design -a cursor -g -y

# Solo Claude Code
npx skills add zanwei/harness-design -a claude-code -g -y
```

### Desde un clon local

```bash
git clone https://github.com/zanwei/harness-design.git
cd harness-design
npx skills add . -y
```

Solo la carpeta de la habilidad:

```bash
npx skills add ./skills/harness-design -y
```

### Registrar como marketplace de plugins (Claude Code)

```text
/plugin marketplace add zanwei/harness-design
```

Luego instala desde la interfaz del marketplace, o:

```text
/plugin install harness-design@harness-design
```

### Listar metadatos

```bash
npx skills add zanwei/harness-design --list
```

## Habilidad disponible

| Habilidad | Descripción |
|-----------|-------------|
| **harness-design** | Verificación en 5 pasos en el navegador, puntuación ponderada, evidencia en capturas, plan de corrección frente al DNA JSON y la URL de referencia ([SKILL.md](skills/harness-design/SKILL.md)) |

Referencias: [rúbrica](skills/harness-design/references/rubric.md) · [comprobaciones de verificación](skills/harness-design/references/verification-checks.md) · [verificación en navegador](skills/harness-design/references/browser-verification.md)

## Flujo de trabajo

```mermaid
flowchart LR
    A["Design DNA JSON<br/>Salida fase 2<br/><br/>Especificación inmutable"]
    B["HTML generado<br/>Salida fase 3<br/><br/>Diseño del agente"]
    R["URL de referencia<br/>Sitio original<br/><br/>Verdad visual"]
    C["Informe Harness<br/>Grado A–F · capturas<br/><br/>Salida lista para envío"]

    A --> B
    R --> C
    B -->|"Pass 0 — Auditoría de recursos"| C
    B -->|"Pass 1 — Comprobaciones mecánicas"| C
    B -->|"Pass 2 — Comparación visual"| C
    B -->|"Pass 3 — Revisión perceptiva"| C
    B -->|"Pass 4 — Auditoría de efectos"| C
    C -.->|"Puntuación < 90 → bucle de corrección"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) fase 2 → JSON de Design DNA (desde la URL de referencia)
2. design-dna fase 3 → HTML generado
3. **harness-design** → verificar frente al DNA JSON y a la URL de referencia, puntuar, corregir (bucle hasta aprobar o límite de iteraciones)

El arnés **no modifica** el JSON de DNA.

### Verificación en 5 pasos

| Pass | Nombre | Método |
|------|--------|--------|
| **0** | Auditoría de recursos | Recopilar solicitudes de red, mensajes de consola e información de canvas en ambas páginas con Playwright o MCP del navegador |
| **1** | Comprobaciones mecánicas | Coincidencia de tokens del DNA JSON reforzada con valores renderizados en el navegador (getComputedStyle) |
| **2** | Comparación visual | Capturas sección por sección entre la página generada y la de referencia |
| **3** | Revisión perceptiva | Evaluación cualitativa del estilo basada en evidencia en capturas |
| **4** | Auditoría de efectos | Muestreo de fotogramas de animación, verificación de scroll-trigger, inspección 3D/shader, perfilado de CPU |

### Dimensiones de puntuación

| Dimensión | Peso |
|-----------|------|
| design_system (tokens) | 25% |
| design_style (percepción) | 20% |
| visual_effects (renderizado) | 20% |
| resource_integrity | 10% |
| visual_alignment | 25% |

### Integración de habilidades auxiliares

| Tipo de efecto | Habilidad auxiliar | Función |
|----------------|---------------------|---------|
| WebGL / Canvas / Shader | `web-shader-extractor` | Scripts de recopilación + extracción de parámetros de shader |
| GSAP ScrollTrigger | `gsap-scrolltrigger` | Verificación de posición de scroll y puntos de disparo |
| Three.js / R3F / 3D | `3d-web-experience` | Verificación de render 3D y análisis del motor |

> [!TIP]
> **Corrección iterativa.** Si la primera verificación obtiene una calificación inferior a A, el arnés genera automáticamente un plan de corrección priorizado con evidencia en capturas y ejecuta un bucle de corrección — hasta 3 iteraciones — antes de recomendar aceptar tal cual o volver a generar.

## Compatibilidad

Cumple la [especificación Agent Skills](https://github.com/anthropics/skills). Instalable mediante el CLI `skills` en Cursor, Claude Code, Codex, GitHub Copilot y más.

## Contribuciones

Si cambias el comportamiento, actualiza `skills/harness-design/SKILL.md`, `skills/harness-design/references/` y sube `metadata.version` en `.claude-plugin/marketplace.json`.

## Licencia

MIT
