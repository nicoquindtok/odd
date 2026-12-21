# Ejemplo original: ajuste visual de un encabezado

## Intención y riesgo
- **Pedido:** mantener los enlaces de navegación en una sola fila en escritorio.
- **Tipo:** implementación.
- **Riesgo:** bajo (solo HTML/CSS del header).

## Ejecución orgánica (sin burocracia SDD)
1. Inspeccionar las clases existentes del header.
2. Ajustar `flex-wrap`, `gap` y `padding` reutilizando las mismas clases.
3. Comprobar que no haya desbordamiento en móvil ni cambios fuera de alcance.
4. Revisar `git diff` y entregar resumen corto.

No fue necesario crear una especificación formal ni modificar `roadmap/Arquitectura.md`.
