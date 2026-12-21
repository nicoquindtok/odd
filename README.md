<p align="center">
  <img src="assets/banner-odd.svg" alt="ODD — Nico Quindt: Organic-Driven Development" width="100%" />
</p>

# ODD — Nico Quindt

**Organic-Driven Development** original y adaptable para desarrollar software asistido por inteligencia artificial sin burocracia innecesaria, conservando control humano, continuidad y verificación proporcional al riesgo.

---

## El problema que resuelve

No todas las tareas necesitan una especificación extensa. Pedir el mismo proceso pesado para corregir un margen CSS que para tocar pagos o autenticación solo frena el trabajo y consume tokens. **ODD** escala la planificación hacia arriba o hacia abajo según la complejidad y el riesgo real de cada pedido.

## Principales características

- **Adaptable por riesgo:** bajo (directo), medio (micro-plan breve) y alto (controles reforzados / SDD).
- **Solo lectura respetado:** una pregunta o auditoría no autoriza modificar código.
- **Continuidad del proyecto:** respeta decisiones ya tomadas y reutiliza lo existente.
- **4 plantillas de Roadmap** (`roadmap/`) para cuando necesites mantener contexto entre sesiones.
- **Prompts breves y reutilizables** (`prompts/`) en Markdown plano.
- **Sin dependencias ni CLI obligatorios:** listo para usar en proyectos nuevos o existentes.

## Funcionamiento adaptativo

<p align="center">
  <img src="assets/arquitectura-odd.svg" alt="Funcionamiento adaptativo ODD" width="100%" />
</p>

## Flujo de trabajo

<p align="center">
  <img src="assets/flujo-odd.svg" alt="Flujo de trabajo ODD" width="100%" />
</p>

## Instalación y primeros pasos

### En un proyecto nuevo o existente

```bash
git clone https://github.com/nicoquindtok/odd.git
```

1. Usa [prompts/01-evaluar-intencion.md](prompts/01-evaluar-intencion.md) para clasificar el pedido (tipo y riesgo).
2. Para tareas simples de bajo riesgo, usa [prompts/02-ejecucion-directa.md](prompts/02-ejecucion-directa.md).
3. Para cambios de riesgo medio o alto, usa [prompts/03-cambio-con-cuidado.md](prompts/03-cambio-con-cuidado.md).
4. Si el proyecto se extiende entre varias sesiones, copia `roadmap/` a la raíz para conservar el contexto.

## Ejemplo real de utilización

Revisa [ejemplos/ejemplo-ajuste-visual.md](ejemplos/ejemplo-ajuste-visual.md), donde un ajuste visual en el encabezado se resuelve de forma directa, reutilizando las clases existentes y sin burocracia innecesaria.

## Compatibilidad con agentes de IA

ODD utiliza Markdown estándar sin plugins propietarios:

- **Antigravity:** puedes guardar las instrucciones en `.agents/skills/<nombre>/SKILL.md` o referenciar los archivos en tu conversación.
- **Codex:** referencia `REGLAS.md`, `METODOLOGIA.md` y el prompt adecuado al nivel de riesgo.
- **Claude Code:** referencia los archivos Markdown desde tu sesión o desde el archivo de instrucciones del proyecto.

Consulta los detalles en [GUIA_AGENTES.md](GUIA_AGENTES.md).

## Estructura del repositorio

```text
odd/
  assets/
    banner-odd.svg
    arquitectura-odd.svg
    flujo-odd.svg
  ejemplos/
    ejemplo-ajuste-visual.md
  prompts/
    01-evaluar-intencion.md
    02-ejecucion-directa.md
    03-cambio-con-cuidado.md
  roadmap/
    Arquitectura.md
    Backlog ejecutable.md
    Estado.md
    Deudas y riesgos.md
  ATRIBUCION.md
  GUIA_AGENTES.md
  LICENSE
  METODOLOGIA.md
  README.md
  REGLAS.md
```

## Documentación

- [METODOLOGIA.md](METODOLOGIA.md) — Flujo adaptable de ODD.
- [REGLAS.md](REGLAS.md) — Diez reglas compartidas con SDD.
- [GUIA_AGENTES.md](GUIA_AGENTES.md) — Cómo usarlo con Antigravity, Codex y Claude Code.
- [ATRIBUCION.md](ATRIBUCION.md) — Referencias conceptuales y licencias.

## Autor y proyecto complementario

- **Autor:** Nicolás Quindt — [nicoquindt.com](https://nicoquindt.com)
- **Metodología complementaria (flujo estructurado):** [github.com/nicoquindtok/sdd](https://github.com/nicoquindtok/sdd)

Si este enfoque te ayuda a avanzar más rápido sin perder control, considera **dejar una estrella (Star)** en este repositorio.

## Licencia

Distribuido bajo licencia **MIT**. Consulta [LICENSE](LICENSE) y [ATRIBUCION.md](ATRIBUCION.md).
