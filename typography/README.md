# Tipografías — Mr Content

La jerarquía tipográfica de Mr Content usa tres familias con un rol fijo cada una.

| Uso | Tipografía | Peso |
|-----|------------|------|
| **Títulos** | Coolvetica | **Bold** |
| **Subtítulos** | Neurial Grotesk | **Bold** |
| **Texto general / cuerpo** | Poppins | **Medium (500)** |

## Reglas

- **Títulos → Coolvetica Bold.** Siempre. Es la voz visual principal de la marca.
- **Subtítulos → Neurial Grotesk Bold.** Acompaña y separa secciones de los títulos.
- **Cuerpo → Poppins Medium.** Todo texto corrido, párrafos, listas y pies.

## Ejemplo CSS

```css
:root {
  --font-title:    "Coolvetica", system-ui, sans-serif;
  --font-subtitle: "Neurial Grotesk", system-ui, sans-serif;
  --font-body:     "Poppins", system-ui, sans-serif;
}

h1, h2, .titulo      { font-family: var(--font-title);    font-weight: 700; }
h3, h4, .subtitulo   { font-family: var(--font-subtitle); font-weight: 700; }
body, p, .texto      { font-family: var(--font-body);     font-weight: 500; }
```

## Notas

- No mezclar otras tipografías de display fuera de Coolvetica.
- No usar guiones largos entre espacios ni encerrar texto en formas/píldoras.
- Mantener buen interlineado en cuerpo Poppins Medium para legibilidad.
