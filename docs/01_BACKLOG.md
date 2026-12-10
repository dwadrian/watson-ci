# BACKLOG — watson-ci

> **Cola única.** Si un pendiente no está aquí, no existe. Bitácoras y reviews son evidencia
> histórica, no cola: lo que sobreviva de ellas se copia aquí **con su origen**.
>
> Estados: `## Ahora` (WIP, ideal 1) · `## Siguiente` (comprometido) · `## Después` ·
> `## Bloqueado` (nombra a QUIÉN desbloquea) · `- [ ] **El selftest no prueba el tooling regenerado** — las 3 recetas del selftest instalan el tooling de
  `tooling-ref` por defecto (`v2`), no el del commit: una regeneracion de `tools/requirements-*.txt` nunca
  corre en CI antes de publicarse. Pasar `tooling-ref: ${{ github.sha }}` (o el head del PR) en el selftest.
  · origen: `docs/reviews/ROLE-REVIEW-2026-12-10-ref-verify-php.md` (M1)

- [ ] **Prueba del SAST full-estricto con `ref`** — ningun test cubre `verify-php.yml` «ref pedido → full-estricto»:
  un mutante que quite ese bloque pasa el CI (los PR van a `main`, que ya es gateada). Fixture de decision con
  `ref` sobre una rama no gateada. Tambien cubrir el camino de `ref` vacia antes del merge (hoy solo en push).
  · origen: `docs/reviews/ROLE-REVIEW-2026-12-10-ref-verify-php.md` (M3, M4)

## Decisión del dueño`

## Ahora

_Sin trabajo activo declarado. El siguiente que arranque se mueve aquí._

## Siguiente


- [ ] **Medir el reparto secrets vs SAST en un repo grande antes de prometer el ahorro** — en
  watson el escaneo de secretos tarda ~9 s, pero watson es chico y el ahorro se estimó sobre eso.
  En un repo donde `semgrep` tarda 6.4 min no se sabe cuánto es secrets (que sigue corriendo
  siempre) y cuánto SAST (que ahora se omite). Si secrets fuera la mayor parte, el ahorro real
  sería mucho menor que lo anunciado. El paso ya emite un `::notice::` con lo que omitió: basta
  comparar dos runs. **No dar el ahorro por bueno sin este número.**
  · origen: `docs/bitacoras/BITACORA-2026-08-05-paths-solo-docs.md` — límite declarado

## Después


- [ ] **El `pip install` de semgrep sigue corriendo en pushes de solo-docs** — es necesario porque
  el escaneo de secretos lo usa, así que el ahorro es de los pasos caros, no del arranque del job
  (~25-40 s por run). Cachear el entorno de semgrep recortaría ese piso.
  · origen: `docs/bitacoras/BITACORA-2026-08-05-paths-solo-docs.md` — límite declarado

- [ ] **El canario `selftest.yml` es ciego a los bugs cross-repo, por construcción** — corre
  DENTRO de watson-ci, donde toda ruta relativa al repo resuelve. Por eso salió **verde** el
  mismo día en que la receta rompió el CI de los 17 repos con
  `pip install -r tools/requirements-semgrep.txt` (ese archivo solo existe aquí; un workflow
  reutilizable ejecuta sus `run:` sobre el checkout del CALLER). El canario debe invocar la
  receta desde un repo **distinto** — un fixture mínimo o un repo de la flota designado— o
  seguirá dando falsos verdes en la única clase que de verdad importa aquí.
  · origen: incidente 2026-08-05, alias `v2` movido y revertido

- [ ] **Decidir el reparto cuando el filtro guarda JOBS enteros, no pasos** — reportado por
  makro_logistica al cablear la composite action: sus workflows son locales y guardan el **job**
  completo, así que al omitir también se salta `composer audit` / `npm audit`. Eso contradice la
  regla de watson ("dep-audit corre SIEMPRE": un CVE nuevo aparece sin que cambie tu código — es
  el caso guzzle que ellos mismos reportaron). **Recomendación**: partir el dep-audit a un job
  propio sin guarda; cuesta segundos y conserva la propiedad. La alternativa —aceptar el hueco—
  hay que declararla, no heredarla por omisión.
  · origen: feedback de makro_logistica, 2026-08-06

- [ ] **Endurecer `tools/npm-audit-excepciones.mjs` (menores de la revision independiente de #7)**:
  (a) las filas dentro de `<!-- -->` o de bloques de codigo se leen como excepcion aunque no se vean
  en el diff renderizado del PR; (b) `--hay-tabla` sale con 2 si `docs/SEGURIDAD-DEPENDENCIAS.md`
  pesa mas de 256 KB aunque no tenga la seccion (el repo pasaria a rojo en vez de «como siempre»);
  (c) la columna Severidad de la tabla no se compara con la real: una fila que dice HIGH exime
  tambien un aviso critical del mismo GHSA y paquete; (d) el `case` de bash de `verify-node.yml`
  (3 = sin tabla, 0 = con tabla, otro = error) no tiene prueba propia: el test solo ejercita el `.mjs`.
  Ronda 2: (e) el GHSA de la `url` no esta anclado al final de la ruta: con una url
  `.../advisories/GHSA-X?x=GHSA-Y` y una fila GHSA-Y, un aviso critical distinto sale con rc=0
  (reproducido; npm no genera urls asi, haria falta un registro manipulado) → anclar a
  `/advisories/(GHSA-…)$`; (f) la exencion compara con `via.name` y no con la clave del paquete;
  (g) `toca`/`base`/`sev` son objetos normales y `v in V` ve claves del prototipo
  (`"constructor"`): hoy acaba en exit 2 (falla cerrado) → `Object.create(null)` + `Object.hasOwn`;
  (h) documentar la version minima de Node (>= 16.9, por `Object.hasOwn`) y npm >= 7 en el README;
  (i) antes de mover el alias `v2`, buscar en la flota docs con un encabezado «Excepciones vigentes»
  de otra forma: pasarian a rojo (exit 2) en vez de «como siempre».
  Ninguno abre un hueco que el control humano de la fila (tope de 90 dias, log y resumen) no cubra.
  · origen: `docs/reviews/ROLE-REVIEW-2026-11-18-npm-audit-excepciones.md`

## Bloqueado


- [ ] **Mover el alias `v2` para que la flota reciba el filtro de solo-docs** — el cambio está en
  `main` pero los 17 repos consumen `@v2`, y mover un tag exige `git push --force origin v2`, que
  el harness bloquea. **Desbloquea: Adrián**, con
  `git tag -f v2 <sha> && git push --force origin v2`. Hasta entonces el sangrado de minutos
  sigue exactamente igual.
  · origen: `docs/bitacoras/BITACORA-2026-08-05-paths-solo-docs.md`

- [ ] **Quitar las 6 excepciones de pip-audit del selftest cuando semgrep suba sus pins** — desde el
  2026-12-10 (semgrep 1.188.0) el selftest declara `mcp` 1.29.0 (5 CVE, parche 1.30.0) y `wcmatch` 8.5.2
  (CVE-2026-132276, parche 11.2) en `.github/workflows/selftest.yml`; `opentelemetry-api` ya no (1.45.3).
  semgrep 1.188.0 fija `mcp==1.29.0` y `wcmatch>=8.3,<9`. **Revisar a mas tardar el 2027-01-10**: si hay
  semgrep nuevo, regenerar `tools/requirements-semgrep.txt` y borrar los IDs; si no, renovar la fecha.
  La fecha del 2026-12-02 se paso sin revisar y el selftest quedo rojo por CVE nuevas: por eso la
  caducidad debe ser automatica (dwadrian-labs/fabrica#3388 y #2881; regeneracion en #3358: su opcion (a),
  instalar semgrep sin mcp, no es viable, `semgrep scan` cae con ModuleNotFoundError).
  **Desbloquea: upstream (semgrep).**
  · origen: `docs/reviews/ROLE-REVIEW-2026-11-18-selftest-python-otel.md`

## Decisión del dueño

- [ ] **¿Endurecer también el camino ALOJADO como el propio?** (fabrica#2425, ronda 2). En runner
  propio, la receta ya no descarga sin verificar. En **alojado** se dejó intacto a propósito,
  porque cambiarlo altera decisiones del gate en toda la flota. Ahí siguen tres cosas, todas
  anteriores a #2425:
  1. `pip-audit --no-deps -r` sin `--disable-pip` crea un venv, hace `pip install --upgrade pip`
     sin versión e instala los requirements del caller, ejecutando el `setup.py` de cualquier
     sdist (pip-audit 2.10.1, `_dependency_source/requirement.py:161-177`,
     `_virtual_env.py:119-134`). Con `--disable-pip`, un requisito sin `==` pasaría a ROJO.
  2. `composer audit` carga plugins de `vendor/composer/installed.json` (falta `--no-plugins`).
  3. setup-python/setup-node/setup-php descargan sin checksum si la versión no está en el tool
     cache de la imagen.
  · origen: revisión Codex + refutación, ronda 2 de `operador/runs-on-input-20261106` (PR #3)
- [ ] **`pylock.toml` siempre da ROJO en verify-python** (anterior a #2425, diferido aquí). Se llama
  `audit_source "pylock.toml" --locked --strict` sin ruta de proyecto, y pip-audit 2.10.1 aborta
  con `--locked flag can only be used with a project path` (`_cli.py:463-465`). Falla cerrado,
  pero el camino `--locked` nunca ha funcionado. Arreglarlo (pasar `.`) cambia el veredicto en
  alojado: por eso queda aquí y no en el PR de runners propios.
  · origen: gatekeeper de la ronda 2, PR #3
