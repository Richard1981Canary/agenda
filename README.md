# Agenda · GREPCON

Agenda semanal del equipo GREPCON (Conchi, Cundo, Esther, Maykel, Nuria y Ricardo), desde la semana 43 de 2026.

**App:** https://richard1981canary.github.io/agenda/

- **Semana**: tablero por persona y día (en el móvil, día a día).
- **Lista**: buscador, filtros y exportación a CSV (de la semana o de todo el histórico).
- **Resumen**: horas por persona y tipo de actividad.
- **Objetivos** y **Registro de cambios**: trazabilidad completa; nunca se borran semanas anteriores.
- **＋ Añadir**: a mano, dictando con el micrófono o adjuntando la foto/PDF de la agenda.
  - Sin token: «Enviar a Ricardo» lo manda por WhatsApp, correo, etc.
  - Con token (modo administrador, en ⚙ Ajustes): «Guardar en la agenda» lo publica para todos y lo anota en el registro.

## Datos

Todo está en `data/agenda.json` (actividades, objetivos, semanas y registro). Los adjuntos van a `adjuntos/<semana>/`.
Cada cambio queda como un commit en el historial de GitHub.

Las actividades de tipo *Personal* se muestran solo como «No disponible» o «Ausente (asunto personal)», porque la página es pública.
