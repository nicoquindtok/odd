# Reglas compartidas (SDD y ODD)

Estas diez reglas aplican en cualquier flujo asistido por IA:

1. **Control humano de las decisiones:** el agente propone, implementa y verifica dentro del alcance aprobado; el humano decide objetivos, arquitectura crítica y publicación.
2. **Mínimo cambio seguro y necesario:** modificar únicamente lo requerido para cumplir la tarea, evitando refactorizaciones no solicitadas.
3. **Reutilización de código y contratos:** inspeccionar lo existente antes de crear nuevos archivos, modelos o utilidades.
4. **Prohibición de inventar funcionalidades:** no fabricar datos, enlaces, endpoints ni resultados de pruebas inexistentes.
5. **Protección de secretos y datos:** no exponer `.env`, credenciales, tokens, rutas personales ni datos privados en código, documentación o repositorios.
6. **Validación proporcional al riesgo:** aplicar comprobaciones acordes al impacto real del cambio.
7. **Documentación actualizada:** reflejar cambios relevantes en `roadmap/` sin sobrecargar con documentos innecesarios.
8. **Verificación antes de publicar:** revisar `git diff` y ejecutar las comprobaciones pertinentes antes de crear commits.
9. **Gestión controlada de Git:** incluir solo archivos de la tarea, evitar `force push` y no mezclar cambios ajenos.
10. **Evitar consumo innecesario de tokens:** ser conciso, leer solo los archivos necesarios y limitar iteraciones.
