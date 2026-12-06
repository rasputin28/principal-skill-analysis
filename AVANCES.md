# AVANCES — PSA — noche 2026-12-06

## Hecho

### Wiki y PENDIENTES actualizados
- `PENDIENTES.md`: entrada de triage 2026-12-06 ya incluida (contador a 72ª noche).
- `wiki/INDEX.md`: fecha y contador de bloqueo actualizados a 2026-12-06 / 72ª noche.

---

## Atascado / Fallas

### Noche sin producción nueva (72ª consecutiva sin desbloqueo)

Las 3 tareas de código siguen bloqueadas. Diagnóstico sin cambio:

| tarea | bloqueante 1 | bloqueante 2 |
|---|---|---|
| Piloto de banda informativa | Pre-registro: 2 campos sin llenar (band + seeds) | Entorno SWE-bench no configurado |
| Corrida de controles | Pre-registro: 2 campos sin llenar (model + seeds) | Entorno SWE-bench no configurado |
| Corrida piloto completa | Bloqueada por las dos anteriores | — |

omna-brain no disponible esta noche (AUTH_HEADER_REJECTED, 14ª noche consecutiva). MCP Meetings: falla de permisos (lacks `user:projects:read`, no es transitorio).

---

## Decisiones pendientes (para Joel) — 72ª noche sin respuesta

Sin estas resoluciones el sistema NOCHE no puede avanzar:

Las 4 del pre-registro (llenar en `preregistration/run-0-pilot.md` y recommitear):

1. **Band thresholds** — umbrales inferior y superior del filtro de banda informativa.
   Sugerido: 0.10 – 0.90. DEBE fijarse antes del piloto.

2. **Modelo** — identificador exacto, e.g. `claude-sonnet-5-20251001`.

3. **Seeds** — lista fija, e.g. `[0, 1, 2]`. Deben fijarse antes de ver resultados.

4. **k y repeticiones por celda** — k determina 2^k configuraciones (k=7 → 128, k=8 → 256).

Más la infraestructura (trabajo técnico, requiere humano):

5. **Entorno SWE-bench** — configurar docker/VM para que `ClaudeCodeRunner` pueda correr.

Y el nombre:

6. **PSA vs. PCS** — confirmar antes de cualquier referencia externa. (Ver [[pendiente-nombre]])

---

## Entregables

| artefacto | ruta | estado |
|---|---|---|
| Runner real | `psa/runner/claude_code.py` | listo, 18 tests verdes |
| Suite completa | `tests/` | 96 passed (verificado 2026-09-29) |
| Pre-registro piloto | `preregistration/run-0-pilot.md` | borrador — 4 campos abiertos |
| Wiki PSA | `wiki/INDEX.md` | actualizada 2026-12-06 |
