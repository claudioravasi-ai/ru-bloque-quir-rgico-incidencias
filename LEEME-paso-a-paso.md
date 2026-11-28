# Publicar HRU 3.54.1 — Cambio de fecha: se ve al volver a entrar y el consentimiento pasa a «Falta firmar»

Firebase: nada que subir (las reglas no cambian).
Apps Script: nada que subir.

## GitHub (lo único)
1. https://github.com/claudioravasi-ai/ru-bloque-quir-rgico-incidencias/upload/main
2. Arrastrar TODO lo de adentro de **SUBIR-HRU-3.54.1** (Escritorio): index.html, sw.js, el PDF del manual y las carpetas **demo** y **manual**.
3. «Commit changes».
4. Esperar 1-2 minutos y abrir la app: abajo del menú tiene que decir 3.54.1 (si no, cerrar y abrir la app una vez).

## Probar
- Entrar como médico, salir y volver a entrar SIN cerrar la app: los turnos se ven con sus datos reales (fecha nueva incluida) y «Pase del paciente › Reenviar» funciona.
- POZO NICOLAS: al abrir la app usted (médico del turno) o la Jefatura, la firma del 03/12 pasa sola a «No concretados»; en Consentimientos queda en «Falta firmar» y al paciente le llega el correo para aceptar de nuevo.
- Pasar un turno con pase a otro día: el aviso verde dice que el pase ya muestra la fecha nueva y que al paciente le llega el correo (no hace falta reenviarlo); en Consentimientos queda en «Falta firmar».
