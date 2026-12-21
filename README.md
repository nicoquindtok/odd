# ODD — Nicolás Quindt

**Organic-Driven Development** original y adaptable para desarrollar software asistido por inteligencia artificial sin burocracia innecesaria, manteniendo control humano, continuidad del proyecto y verificación proporcional al riesgo.

## Qué es

ODD adapta la profundidad del proceso según la complejidad y el impacto de cada pedido: una pregunta se responde sin editar código, una tarea pequeña se resuelve directamente y solo las operaciones complejas o críticas incorporan planificación y controles reforzados.

## Estructura del repositorio

```text
ODD/
  README.md
  LICENSE
  ATRIBUCION.md
  REGLAS.md
  METODOLOGIA.md
  GUIA_AGENTES.md
  prompts/
    01-evaluar-intencion.md
    02-ejecucion-directa.md
    03-cambio-con-cuidado.md
  roadmap/
    Arquitectura.md
    Backlog ejecutable.md
    Estado.md
    Deudas y riesgos.md
  ejemplos/
    ejemplo-ajuste-visual.md
```

## Cuándo utilizar ODD

- Ajustes rápidos, correcciones acotadas y mejoras visuales de bajo riesgo.
- Prototipos o utilidades en etapa temprana donde los requisitos evolucionan.
- Iteraciones diarias sobre un proyecto que ya tiene contexto y estructura clara.

Para cambios de alto riesgo (autenticación, pagos, datos personales o migraciones), escala a los controles de **SDD — Nicolás Quindt**.

## Inicio rápido

1. Copia `roadmap/` a la raíz de tu proyecto solo si necesitas mantener contexto entre sesiones.
2. Usa `prompts/01-evaluar-intencion.md` para clasificar el pedido.
3. Ejecuta directamente tareas simples o aplica `03-cambio-con-cuidado.md` cuando haya mayor impacto.
4. Consulta `GUIA_AGENTES.md` para usarlo en Antigravity, Codex o Claude Code.

## Licencia y atribución

Distribuido bajo licencia MIT (`LICENSE`). Referencias conceptuales documentadas en `ATRIBUCION.md`.
