# ROLE-REVIEW — verify-php: entrada `ref` y dependencias del selftest

> **Roles-Validated: GO** (decisión del dueño del 2026-12-10, «opción 1: excepción única», dwadrian-labs/fabrica#3388).
> Dos rondas de revisor independiente (Claude Opus, contexto nuevo en cada ronda, solo lectura, mandato de REFUTAR;
> eje: fail-closed, identidad del commit verificado e inyección). Ronda 1 sobre `2309853`: **NO-GO** (2 bloqueantes).
> Ronda 2 sobre `ea755ee`: **GO**, sin bloqueantes. Los menores se aplicaron (documentación) o van a `docs/01_BACKLOG.md`.

## Qué cambia
- `verify-php.yml`: input `ref` opcional (vacío = el commit del evento, igual que antes). Con `ref`: checkout de ese
  commit; paso «Verificar el commit pedido» que falla cerrado si no es un SHA de 40 hex o si `HEAD ≠ ref` (va por `env`,
  no se interpola en el shell); SAST ERROR full-estricto sobre ese commit; `ref` en el grupo de `concurrency`.
- `selftest.yml`: el job php pasa el head del PR (en push queda vacía) y deja de ignorar las 2 CVE de opentelemetry;
  entran CVE-2026-115563 (mcp) y CVE-2026-132276 (wcmatch), sin versión instalable con semgrep 1.188.0/1.189.0.
- `tools/requirements-pip-audit.txt` regenerado (filelock 4.4.2: 0 vulnerabilidades); `tools/requirements-semgrep.txt`
  regenerado con semgrep 1.188.0 (opentelemetry-api 1.45.3). README y backlog.

## Cobertura
| rol | quién | independiente |
|---|---|---|
| ronda 1 · refutación del checkout con `ref`, alcance, SAST, inyección y selftest | Claude Opus, contexto nuevo, solo lectura | ✅ |
| ronda 2 · verificación de los arreglos + mutante (checkout sin `ref` → rc=1), 3 240 combinaciones del SAST con semgrep falso (0 diferencias con `ref` vacía), 12 entradas hostiles, `uv pip compile` de las restricciones de semgrep, pip-audit con y sin la lista, instalación con hashes y misma salida 1.184 vs 1.188 | Claude Opus, contexto nuevo, sin el de la ronda 1 | ✅ |
| implementación | el Coordinador (excepción del dueño a D-PLAT-021) | ❌ |

Límite: revisores de la misma familia de modelos que el autor (distinto contexto, no distinta familia). No se probó la
ejecución real de semgrep 1.188 en Linux (solo en macOS y `pip download` con hashes para x86_64 y aarch64).

## Trazabilidad por hallazgo
| hallazgo | estado |
|---|---|
| R1-B1 gate-roles rojo: falta ROLE-REVIEW | **CERRADO**: este archivo, en el mismo commit |
| R1-B2 el selftest no probaba `ref` (ni vacía ni ignorada) | **CERRADO**: head del PR + paso fail-closed; mutante rc=1 |
| R1 SAST solo advisory con `ref` en rama no gateada / vuelta atrás | **CERRADO**: con `ref`, full-estricto |
| R1 publicaciones seguidas se cancelan | **CERRADO**: `ref` en el grupo |
| R1 formato de `ref` sin validar; README sin documentar | **CERRADO** |
| rojo previo de main: pip-audit (filelock, mcp, wcmatch; fecha de revisión del 2026-12-02 vencida) | **CERRADO**: regeneración + 2 IDs nuevos sin arreglo instalable; revisión 2027-01-10 |
| R2-M1 el CI no prueba el tooling regenerado | backlog |
| R2-M2 descripción del PR desactualizada | **CERRADO** (PR editado) |
| R2-M3 / M4 sin prueba de `ref` vacía antes del merge ni del full-estricto con `ref` | backlog |
| R2-M5 / M6 README: salvedades de `strict-on-gated`, solo-docs y concurrencia | **CERRADO** |
| R2-M7 semgrep 1.189.0 | anotado en la cabecera (mismos pins) |
| R2-M8 backlog remitía a un archivo inexistente | **CERRADO**: cita fabrica#3388, #2881 y #3358 |
