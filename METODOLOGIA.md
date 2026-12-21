# Metodología ODD — Nicolás Quindt

## Principio central

No todas las tareas merecen la misma burocracia. ODD clasifica primero la intención y el riesgo para elegir el flujo más liviano que siga siendo seguro.

## Flujo adaptable

1. **Analizar intención:** distinguir si el usuario pide una explicación/auditoría (solo lectura) o una modificación.
2. **Evaluar complejidad y riesgo:**
   - **Bajo:** texto, estilo puntual, ajuste pequeño en 1–2 archivos → ejecución directa.
   - **Medio:** nueva vista o comportamiento acotado → micro-plan breve en el mismo hilo + verificación dirigida.
   - **Alto:** autenticación, permisos, pagos, datos personales o migraciones → controles reforzados (similar a SDD).
3. **Reconocer decisiones ya tomadas:** no volver a preguntar ni deshacer acuerdos previos.
4. **Ejecutar el mínimo cambio seguro:** reutilizar componentes y contratos existentes.
5. **Verificar proporcionalmente:** comprobar sintaxis, comportamiento afectado y `git diff`.
6. **Actualizar `roadmap/` cuando proceda:** solo si cambió el estado real, la arquitectura o un riesgo relevante.
7. **Publicar solo si está autorizado:** incluir únicamente los archivos de la tarea.
