# Evaluacion-unidad2

Análisis estático (SAST) con CodeQL y GitHub Actions sobre `sast.py`.

## Flujo de trabajo

El workflow `.github/workflows/codeql.yml` analiza el código en cada push y Pull Request a `main` y reporta las vulnerabilidades en **Security → Code scanning**.

```mermaid
flowchart TD
  subgraph auto["Automático (GitHub Actions)"]
    A["Push o PR a main"] --> B["Workflow codeql.yml"]
    B --> C["Análisis CodeQL"]
    C --> D["Alertas en Code scanning"]
  end
  subgraph manual["Lo que hace el alumno"]
    E["Corregir en rama nueva"] --> F["Pull Request con check de CodeQL"]
    F --> G["Merge a main"]
    G --> H["0 alertas abiertas"]
  end
  D --> E
```
