<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | Español | <a href="README.zh-TW.md">繁體中文</a>
</p>

Complemento de marketplace para Claude Code / Cursor: habilidad de verificación de la **fase 3 de design-dna**. Tras generar HTML a partir del JSON de Design DNA y el contenido, puntúa la fidelidad (tokens, estilo, efectos) y guía un bucle de corrección hasta que el resultado esté listo para envío.

## Requisitos

- [Node.js](https://nodejs.org/) instalado
- Poder ejecutar `npx`

## Instalación

### Instalación rápida (recomendada)

```bash
npx skills add zanwei/harness-design
```

### Instalar en un agente específico

```bash
# Solo Cursor, global, no interactivo
npx skills add zanwei/harness-design -a cursor -g -y

# Solo Claude Code
npx skills add zanwei/harness-design -a claude-code -g -y
```

### Instalar desde clon local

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

Luego instala desde la UI o:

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
| **harness-design** | Verificación en tres pasos, puntuación ponderada, plan de corrección frente al DNA JSON ([SKILL.md](skills/harness-design/SKILL.md)) |

Referencias: [rúbrica](skills/harness-design/references/rubric.md) · [lista de verificación](skills/harness-design/references/verification-checks.md)

## Flujo de trabajo

```mermaid
flowchart LR
    A["Design DNA JSON<br/>Salida fase 2<br/><br/>Especificación inmutable"]
    B["HTML generado<br/>Salida fase 3<br/><br/>Diseño generado por agente"]
    C["Informe del arnés<br/>Grado A–F · plan de corrección<br/><br/>Resultado listo para envío"]

    A --> B
    B -->|"Paso 1 — Verificaciones mecánicas"| C
    B -->|"Paso 2 — Revisión perceptual"| C
    B -->|"Paso 3 — Auditoría de efectos"| C
    C -.->|"Puntuación < 90 → bucle de corrección"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) fase 2 → JSON de Design DNA
2. design-dna fase 3 → HTML generado
3. **harness-design** → verificar, puntuar, corregir (bucle hasta aprobar o límite de iteraciones)

El arnés **no modifica** el JSON de DNA.

> [!TIP]
> **Corrección iterativa.** Si la primera verificación produce un grado inferior a A, el arnés genera automáticamente un plan de corrección priorizado y ejecuta un bucle de corrección — hasta 3 iteraciones — antes de recomendar aceptar tal cual o regenerar.

## Compatibilidad

Sigue la [especificación Agent Skills](https://github.com/anthropics/skills). Se puede instalar mediante la CLI `skills` en Cursor, Claude Code, Codex, GitHub Copilot y más agentes compatibles.

## Contribuciones

Si cambias el comportamiento, actualiza `skills/harness-design/SKILL.md`, `skills/harness-design/references/` y sube `metadata.version` en `.claude-plugin/marketplace.json`.

## Licencia

MIT
