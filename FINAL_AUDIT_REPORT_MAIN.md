# FINAL AUDIT REPORT — AQUADATA LSDFMS

**Audit date:** 2026-12-16
**Audited repository:** `C:\Users\sebas\Desktop\ciclo 8\programacion concurrente\proyecto final`
**Audited revision:** `ab69c7e` (`main`, "docs: record final milestone commit in roadmap")
**Audit type:** Independent, evidence-based final audit (senior software engineer / software architect / technical auditor perspective). No implementation, refactoring, or repair was performed as part of the audit.
**Files created by this audit:** `FINAL_AUDIT_REPORT.md` only. Existing `SPECS.md`, `README.md`, `CODESTYLE.md`, `ROADMAP.md`, source code, datasets, and artifacts were preserved. All destructive tests were run on isolated copies under `%TEMP%\audit_sandbox`; repository data was only read and verified.

---

## 0. Scope, sources inspected, and limitations

| Source | Access / action | Result |
|---|---|---|
| `aquadata_adaptation_docs/SPECS.md`, `README.md`, `CODESTYLE.md`, `ROADMAP.md` | Read completely | Used as project specification and roadmap baseline |
| `README.md` (root), `proyecto-simulador/README.md`, `docs/INFORME_FINAL.md`, `MODELO_DATOS.md`, `CONTRATO_API.md`, `DESPLIEGUE.md`, `EVIDENCIAS.md`, `AUDITORIA_INICIAL.md` | Read | Cross-checked against code and runtime behavior |
| `drive-download-20261216T021135Z-1-001/*.docx` (5 source documents) | Extracted `word/document.xml` text with Python (zip/XML) | Read: assignment, class notes, syllabus, EP, Trabajo 1 |
| Professor Java examples (`Create_RAF.java`, `Demo_RAF2.java`, `DataIndex.java`, `SynchronizedQueue.java`, `ClusterComputing_1.java`, `MultiThreading_UbiGeo_1/2/3.java`, `SO_Tools.java`, `PP_Library.java`, `Global.java`) | Read source / method inventories | Educational purpose identified; relation to project assessed |
| Google Drive folder `https://drive.google.com/drive/u/1/folders/1uy_urHRqfSSstu8sEM5OIsKIfNmkY3wG` | Attempted via HTTP fetch | **Not accessible:** redirected to Google sign-in page. The local `drive-download-20261216T021135Z-1-001` folder (containing the same document names) was inspected instead. |
| Complete Java source (`proyecto-simulador/src/lsdfms/*.java`, 33 files) | Read, compiled independently with `javac --release 17`, executed | Compiles cleanly (`exit 0`); behavior independently tested |
| Frontend (`web/index.html`, `css/estilos.css`, `js/*.js`) | Inspected; exercised via real backend + Chrome headless | Real API calls only; no mocks, no external requests |
| Existing repository `proyecto-simulador/datos` (ignored, present on disk) | Read-only verification and Python binary scan | 5 `Fnnn.dat`, metadata, 5 indices, post-PACK state |
| Existing artifacts in `proyecto-simulador/resultados/` | Inspected; SHA-256 recomputed | Checksums match `docs/EVIDENCIAS.md` |
| Independent execution | Sandbox copy at `%TEMP%\audit_sandbox` | E2E, web E2E, benchmark, edge-case tests executed |
| Sibling repository `aquadata-lsdfms/` (`Rodr1Dev/aquadata-lsdfms`, branch `rimac-cloud`) | Inspected git log/diff/evidence; read-only HTTP check of its Azure endpoint | Separate divergent implementation with real Azure deployment evidence; **not merged into the audited revision** |

**Limitations of this audit:**
- Google Drive folder was not directly accessible (authentication required); local downloaded copies were audited instead.
- No real cloud credentials or cloud topology confirmation exist for the audited codebase; no remote deployment of this revision was possible. The sibling branch's Azure endpoint was checked read-only (`/health` returned HTTP 200), but its code is not part of revision `ab69c7e`.
- No 20 GB dataset was generated or processed. Measured scale is 343,209 to 2,719,062 records (up to 320 MiB initial / 289 MiB post-PACK).
- Docker daemon was not running; `Dockerfile` and systemd unit were not built/executed here.
- Memory/RSS and per-thread CPU/disk profiling were not instrumented; only JVM-reported heap/thread snapshots and code-level memory bounds were inspected.
- Responsive/mobile rendering and full WCAG audit were not independently executed; desktop 1440×1000 screenshots and automated DOM checks were used.

---

## 1. Executive verdict

**Overall status: READY WITH LIMITATIONS**

| Question | Answer | Basis |
|---|---|---|
| Is the project finished? | **PARTIALLY** | Core LSDFMS engine, `INDEX()`, `PACK()`, five persistent indices, metadata recovery, parallelism, CLI, API, web UI, and E2E evidence are implemented and independently verified (Fases 0–7 and 9). However, `ROADMAP.md` still has 6 unchecked items: 5 for Phase 8 (cloud remote execution) plus the cloud topology decision. Independent audit also found real edge-case defects (empty-repository `INDEX` publishes no indices; server returns tombstones after logical purge before `PACK`; cross-process/read-publish concurrency gaps) and the 20 GB reference volume is untested. |
| Does it comply with the professor's main assignment? | **YES** (for the confirmed written assignment and available course materials) | All 15 functional requirements from `TRABAJO DE APLICACIÓN - Indexación y Compactación de Datos a Gran Escala.docx` are implemented and independently exercised: multi-file direct-access LSDFMS, variable record/field lengths, metadata repository, index references ordered by field, real `INDEX()` and `PACK()` (physical deletion), parallel optimization, and a real-case application. Course concepts (explicit threads, synchronization, producer-consumer, decomposition, speedup, equivalence) are demonstrated. Cloud/20 GB/official-data/index-structure expectations are **not established by the written assignment** and require professor confirmation. |
| Is it ready for academic demonstration? | **YES, with disclosed limitations** | A complete local/API/web demo works end-to-end and is repeatable. The demo must use supported flows (e.g., after `PACK` for the concurrent query server), avoid unsupported claims about 20 GB/cloud in this revision, and the professor should be asked the pending questions in §8. |
| What prevents "finished/complete"? | Phase 8 remote execution is not done for revision `ab69c7e`; 20 GB target not demonstrated and has a file-descriptor scalability risk; edge-case defects in §6; "record structure parametrizable" is only partially implemented; deployment files are unverified; no authentication for remote HTTP exposure. |

**Important:** The full original goal is **not** fully closed according to `ROADMAP.md` and `SPECS.md` acceptance criteria because Phase 8 (cloud execution) remains blocked/pending and several medium defects exist. The main academic LSDFMS assignment, however, is demonstrably implemented and verified.

---

## 2. Professor compliance matrix

### 2.1 Main LSDFMS assignment (Section A)

Source for A1–A15: `TRABAJO DE APLICACIÓN - Indexación y Compactación de Datos a Gran Escala.docx` — headings **VISIÓN GENERAL**, **DEFINICIÓN DEL PROBLEMA**, **MODALIDAD**; corroborated by `indicaciones_profesor_proyecto_actualizado.md` §§1–18.

| ID | Requirement | Source | Implementation evidence | Verification evidence | Status | Missing work |
|---|---|---|---|---|---|---|
| A1 | Implements a Large Scale Data File Management System (LSDFMS) | Assignment, VISIÓN GENERAL / DEFINICIÓN DEL PROBLEMA | Java engine `src/lsdfms/`: `Formato`, `Metadata`, `Indexador`, `Indice`, `Eliminador`, `Compactador`, `Recuperador`, `Verificador`; CLI `Main`, HTTP API `ServidorWeb` | Compiled clean; independent E2E PASS; persisted repository verified (`VERIFICAR: CORRECTO`, 2,457,788 active records, 0 errors); see §10 | PASS | None confirmed |
| A2 | Repository supports multiple components F1…FN | Assignment, VISIÓN GENERAL ("sucesión F1, F2, … FN") | `Generador.generar(dir, archivos, mb, hilos, semilla)`: parallel generation of `F001.dat…Fnnn.dat`; `Metadata.Catalogo.archivos` list | Persistent `datos/` has `F001.dat`–`F005.dat` with distinct sizes/record counts (463,290–513,323 records each); independent E2E 5 files; configurable `--archivos` | PASS | None |
| A3 | Files organized in direct-access mode | Assignment ("modo de acceso directo"); `indicaciones…` §7/§18 (RAF) | All data/index/metadata I/O uses `RandomAccessFile` + `seek()` (`LectorSecuencial`, `EscritorBloques`, `Metadata.leerRegistro`, `Metadata.grabar`, `Indice.abrir`); offsets and lengths validated | E2E direct access by `(archivo, offset)`; API/CLI index lookup and inspection; `Metadata.leerRegistro` bounds checks; grep of `RandomAccessFile` usage | PASS | None |
| A4 | Records support variable lengths | Assignment, VISIÓN GENERAL ("longitud de registro variable") | `Formato`: `int32 longitud` prefix delimits each record; 3 record types `MEDICION`/`ESTACION`/`ALERTA` with different layouts and variable strings | Binary scan of `datos/`: record lengths 105–257 bytes (avg 123.3), 3 types (2,308,050 MEDICION; 149,726 ALERTA; 12 ESTACION); E2E variable records | PASS | None |
| A5 | Fields support variable lengths | Assignment, VISIÓN GENERAL ("longitud de campo variable"); examples Salario, Edad, DNI, Teléfono | `Bytes.putCadena/getCadena`: 2-byte length prefix + UTF-8 for `usuario`-equivalent strings (`unidad`, `metodo`, `observacion`, station `nombre`/`distrito`/`descripcion`, alert `mensaje`/`accion`) | `Registro`/`Bytes` bounds-checked; binary data contains variable strings; E2E decodes all types; verified no out-of-bounds reads in tests | PASS | None |
| A6 | Metadata repository manages structure and interpretation data | Assignment, VISIÓN GENERAL ("gestionados mediante … repositorio de metadata") | `Metadata.java`: binary `metadata.cat` with schema (`ESQUEMA`), file list/statistics, index catalog; schema documented in `docs/MODELO_DATOS.md`; atomic write and reconstruction | `meta --esquema`; E2E corrupts `metadata.cat` and `Metadata.leerORecuperar` rebuilds it; independent CLI `recuperar` on corrupted copy rebuilt catalog, `verificar` 0 errors; `VERIFICAR` checks catalog↔physical headers | PASS | None |
| A7 | Each file managed as a component | Assignment, VISIÓN GENERAL | `Metadata.InfoArchivo` per `Fnnn.dat` (num, name, size, total, logically eliminated, bytes eliminated, generation, idMin/idMax); `CabeceraArchivo` per file; operations iterate components | `meta` output lists all 5 components; `Verificador` checks each file's header vs catalog; E2E per-file PACK and verification; CLI/API `/api/archivos` lists all | PASS | None |
| A8 | Each component has an index structure | Assignment ("Cada archivo es un componente … con estructura de índices") | Repository-wide partitioned indices (`indice_<campo>_pNN.idx`) contain 16 B references `(clave, (file<<48)|offset)` for every record of every `Fnnn.dat`; index files are shared across components rather than one separate index set per file | Index entries = active record count across all files; `Verificador` confirms each active record of each file is present in all 5 indices; per-file offsets/headers validated | PASS (interpretation note) | If professor requires physically separate index files per component, current design uses repository-wide key-partitioned indices; confirm with professor (see §8) |
| A9 | Records randomly accessed via index references | Assignment ("Cualquier registro puede ser accedido de manera aleatoria mediante la referencia de índices") | `Indice.buscar`, `buscarConLimite`, `buscarRango`, `contiene`; `Metadata.leerRegistro(dir, ubicacion)` reads at file+offset | Independent E2E: `id` exact location, `estacion`/`parametro`/`cuenca` contain sample, `fecha` range valid, future range empty; persisted `datos` verify 0 errors; UI E2E queries by parameter/station render real records | PASS | None |
| A10 | Index files contain references to data positions ordered by information fields | Assignment, VISIÓN GENERAL ("referencia a las posiciones de los datos ordenados en cada campo") | `Indexador`: runs sorted by `(clave, ubicación)`, k-way merge; entries 16 B; five fields; header gen; doc `MODELO_DATOS.md` §4 | E2E logical digest (count/hash) serial vs parallel **IDENTICAL** for all 5 indices; `Verificador` checks `(clave, ubicación)` presence and index→data samples; binary inspection confirms persisted indices (5×37.5 MiB, entries 2,457,788) | PASS | None |
| A11 | `INDEX()` implemented | Assignment, DEFINICIÓN DEL PROBLEMA | `Indexador.construir`: 2-phase external merge-sort, segmented phase 1, quantile range partitions, explicit thread pool, publication, metadata update | Independent E2E PASS; speedup 1.72× (4 threads, 5×8 MiB) and artifact 1.45× (8 threads, 5×16 MiB); benchmark 1.57× (4 threads, 320→289 MiB); persisted indices valid | PASS | None for core; see edge defect M1 (empty repository) and scalability defect H2 |
| A12 | `PACK()` implemented | Assignment, DEFINICIÓN DEL PROBLEMA | `Eliminador` (marks `marca=1`), `Compactador.compactar`: parallel copy-active to `.tmp`, validation, `pack.journal`, atomic replace, delete obsolete indices, metadata update, reindex; `Recuperador` roll-forward | E2E pre-commit and mid-commit simulated failures recovered; active fingerprint preserved; persisted `datos` after real PACK (2,719,062→2,457,788; 31 MB recovered; gen 1; 0 tombstones); independent truncation test aborts safely | PASS | See M1 (all-records-deleted edge) and M2 (concurrency gaps) |
| A13 | `PACK()` physically removes records marked for deletion | Assignment, VISIÓN GENERAL ("eliminar los registros marcados … optimizar almacenamiento") | `Compactador.compactarArchivo` copies only `marca==ACTIVO`, discards marked records, writes new header; `Eliminador` logical marks are separate | Independent E2E: 65,584 deleted, physical total 683,845→618,261, size 80.0→72.3 MB, active ids sum/xor identical; independent `datos` scan: 0 deleted marks, parameter 7 (Plomo) absent after purge+PACK, total physical = active; `verificar` 0 errors | PASS | None |
| A14 | Parallel computing optimizes LSDFMS performance | Assignment, DEFINICIÓN DEL PROBLEMA ("solución de computación paralela para optimizar el rendimiento") | Explicit `Thread` workers via `PoolHilos` + own `ColaSincronizada`; data decomposition (files/segments/partitions); parallel INDEX phase 1/2, PACK per file, purge per file, verify per file; synchronized result accumulation; detailed thread logs | Real benchmark in `resultados/benchmark.csv` (5×64 MiB, 2,457,788 records, best of 3): INDEX 1.57× at 4 threads, PACK 1.23× at 8 threads; independent sandbox E2E 1.72×; worker thread names in logs (`[index-*]`, `[fusion-*]`, `[pack-*]`, `[purga-*]`, `[verif-*]`); serial vs parallel digest identical | PASS (with scaling limits documented) | 20 GB scalability / FD limit risk (H2); speedups are modest due to single-disk I/O, explained in report |
| A15 | Solution associated with a real-world application | Assignment, DEFINICIÓN DEL PROBLEMA; `indicaciones…` §2 | Domain: Rímac River water quality — 12 referential stations in 3 basins, 11 parameters, thresholds/alert levels, measurement/alert/station records; documented hybrid provenance in `MODELO_DATOS.md` §2 and `INFORME_FINAL.md` §2 | Persistent dataset contains 12 stations (101–112), 11 parameters, 149,726 alerts, 2,457,788 records after PACK; UI exposes stations/measurements/parameters; generator code uses basin gradients, seasonality, contamination episodes — not arbitrary random rows | PASS (caveat) | Data is **synthetic calibrated** + curated referential catalog, not official ANA/OEFA measurements; confirm with professor whether representative synthetic data suffices (see §8) |

### 2.2 Parallel and concurrent programming concepts (Section B)

| ID | Requirement / concept | Source | Implementation evidence | Verification evidence | Status | Missing work |
|---|---|---|---|---|---|---|
| B16 | Concurrent, parallel and distributed programming | `SILABO…` Sumilla, Unidades I–IV, contents 1–13; `NOTAS DE CLASE…` | Concurrent/parallel: explicit threads, shared memory, task pool, synchronized queue; multi-process distributed only conceptually (single JVM) | E2E/benchmark logs and timings; no distributed/multi-node implementation | PASS for concurrency & parallel; distributed **NOT REQUIRED by written assignment** (concept only) | Distributed/multi-node only if professor explicitly requires it (cloud Option B, §8) |
| B17 | Task creation and termination | `SILABO…` Unidad I, content "Creación y Terminación de tareas"; `NOTAS DE CLASE…` task threads | `PoolHilos` creates named `Thread`s, assigns tasks from `ColaSincronizada`, joins all; `ServidorConsultas` creates server/client threads, joins; `OperacionManager` creates one background thread | E2E completes cleanly; thread names appear in logs; no lingering threads; 960 requests handled; independent E2E/UI E2E pass | PASS | None |
| B18 | Task dependencies and scheduling | `SILABO…` Unidad I "Grafos de dependencias y Paralelismo Ideal"; class notes task-dependency example | Explicit phase barriers via sequential `PoolHilos.ejecutar` calls: segment limits → phase 1 runs → phase 2 merge → publish; PACK phase A → journal → commit → reindex; purge → PACK | Code review of `Indexador.construir`, `Compactador`, `MotorOperaciones`; E2E failure/recovery respects ordering; worker logs | PASS | No general DAG scheduler — not needed for this project's dependency structure |
| B19 | Shared-memory and distributed-memory concepts | `SILABO…` Unidad I content 2 (modelos de memoria compartida vs distribuida) | Shared-memory: JVM heap shared across threads; `synchronized` accumulators, shared `ColaSincronizada`, per-worker ownership. Distributed-memory: not implemented (single host) | Code review; E2E consistency; no cluster/multi-node code | PASS for shared-memory; distributed N/A pending requirement | Distributed-memory only if professor requires multi-node |
| B20 | Message passing and process communication | `SILABO…` Unidad II (MPI, paso de mensajes) | Not used: no MPI/multi-process. In-process client/server coordination uses synchronized request/response queues (`ColaSincronizada`), not message passing | `ServidorConsultas` architecture is threads + shared-memory queues; E2E 960/960 responses, out-of-order verified | N/A for LSDFMS assignment (course topic; not required by assignment) | None unless professor adds an MPI/multi-process requirement |
| B21 | Explicit thread creation and synchronization | `NOTAS DE CLASE…` QR explicit-thread exercise; `indicaciones…` §10 explicit vs implicit parallelism | `new Thread(...)` in `PoolHilos`, `ServidorConsultas`, `OperacionManager`; `synchronized`, `wait/notifyAll` in `ColaSincronizada`; `join`; `AtomicInteger` progress; no `ExecutorService`/parallel streams in core algorithm (HTTP server uses JDK thread pool for request handling) | Code inspection; thread names in E2E logs; E2E/UI tests pass; UI E2E 34/34 | PASS | Note: HTTP layer uses `Executors.newFixedThreadPool` (implicit), core LSDFMS parallelism is explicit; acceptable distinction |
| B22 | Mutual exclusion and safe access to shared resources | `SILABO…` Unidad II contents 5–6 (mutex, thread-safety) | `ColaSincronizada` monitor methods; synchronized blocks in `Indexador`/`Compactador`/`Eliminador`/`Verificador`; per-file/segment/partition ownership; `Metadata` synchronized `actualizar`; single active operation in `OperacionManager` | E2E/benchmark/verify all 0 errors; no lost updates in tests; code review confirms shared accumulators synchronized | PASS (single-operation path) | Cross-process locking and reader-vs-index-publication isolation are gaps (M2); normal demo is single writer/API-serialized |
| B23 | Coordination and producer-consumer patterns | `SILABO…` Unidad II content 6 "Productores y consumidores"; `SynchronizedQueue.java` example; `indicaciones…` §11 | Own `ColaSincronizada<T>` (FIFO, `synchronized/wait/notifyAll`) used by `PoolHilos` (task producer/consumer) and `ServidorConsultas` (client producers → request queue → server consumers → client mailboxes) | E2E 8 clients × 120 queries → 960/960 responses, 668 out-of-order, 0 errors; logs show server/client threads; code review | PASS | None |
| B24 | Data decomposition or task decomposition | `SILABO…` Unidad IV content 10; `indicaciones…` §10 | Data decomposition: INDEX phase 1 by file then record-boundary segments (up to 8/file), phase 2 by quantile key ranges per field; task decomposition by file for PACK/purge/verify and by field×partition for merge | Code lines `Indexador` (`calcularLimites`, `planificarFusion`), logs showing `[seg 1/2]`, partitions; E2E segment count 5/10; independent test 5 segments; benchmark scaling | PASS | None |
| B25 | Load balancing, where applicable | `SILABO…` Unidad IV "Balanceo de carga y eficiencia" | Dynamic FIFO task pool (workers pull tasks); quantile-based range partitions aim for balanced counts; repeated-key partitions deduplicated; no explicit adaptive work stealing or rebalancing | Code review; E2E phase 2 tasks show balanced-ish outputs; low-cardinality `cuenca` has 3 non-empty partitions out of 8 potential; static quantile cuts | PASS (adequate basic balancing) | No formal load-balance metrics/adaptive rebalancing; optional improvement, not a missing assignment requirement |
| B26 | Performance measurement and speedup | `SILABO…` Unidad IV "Evaluación empírica de la aceleración"; `NOTAS DE CLASE…` QR "comparar los tiempos" | `Benchmark.java`: warm-up, same data, best of N, CSV with times/phase split/speedup/efficiency; `historial.jsonl` per-operation durations; `/api/monitoreo` JVM metrics | Existing artifact 5×64 MiB best of 3 (table §5); independent sandbox benchmark and E2E timings reproduced; checksums verified | PASS | 20 GB and remote-cloud performance not measured in this revision; no per-thread CPU/RSS profiling |
| B27 | Equivalence between serial and parallel results | `SILABO…` Unidad I/IV; `NOTAS DE CLASE…` QR equivalence | `PruebaE2E` builds indices serially (1 thread) and in parallel (N threads), computes logical digest over all entries of all 5 indices (count + two rolling hashes), compares | E2E artifact: **Equivalencia serial/par IDENTICA**; independent sandbox E2E also **IDENTICA**; `Verificador` 0 errors | PASS | None |

### 2.3 Professor's code examples (Section C)

| Example | Purpose in course | Relation to audited project | Evidence in project | Status |
|---|---|---|---|---|
| `Create_RAF.java` | Convert sequential fixed-width TXT to direct-access `.DAT` by padding (`Convert_TXT_DAT`) | Concept of direct-access binary storage reused; fixed-width padding **not** reused because assignment requires variable-length fields/records | `LectorSecuencial`/`EscritorBloques` over `RandomAccessFile`; binary v2 format with length prefix; documented in `AUDITORIA_INICIAL.md` / `MODELO_DATOS.md` | Reused/adapted concept |
| `Demo_RAF2.java` | Demonstration of `RandomAccessFile.seek()` and fixed-width record reading | Direct-access random positioning reused conceptually; fixed record width replaced by variable-length offsets and index references | `Metadata.leerRegistro` `raf.seek(offset)`; `Indice` offset references; E2E random lookups | Reused/adapted |
| `DataIndex.java` (root + drive folder) | Classroom demo: in-memory index over fixed-width `PPCCPP.DAT`, bubble-sort permutation table, offsets at fixed record width | Not reused directly (non-persistent, memory-resident, fixed width, quadratic sort, no output index); audited as baseline reference | `AUDITORIA_INICIAL.md` §2/§4; replaced by `Indexador` external sort + `Indice` binary search; `DataIndex.java` left untouched as course material and git-ignored | Not integrated; independently reimplemented |
| `SynchronizedQueue.java` | Uses `BlockingQueue`/`LinkedBlockingQueue` for request/response producer-consumer | Idea reused, implementation independently built without library (`ColaSincronizada` with monitor `synchronized/wait/notifyAll`) | `ColaSincronizada.java`, `PoolHilos.java`, `ServidorConsultas.java`; E2E out-of-order responses verified | Idea adapted (own implementation) |
| `MultiThreading_UbiGeo_1/2/3.java`, `SO_Tools.java` | Explicit threads processing geographic data per region, TXT/DAT conversion, shared helper methods; timing sleeps | Explicit thread creation idea reused; domain-specific UbiGeo code/API not integrated (different domain); own `PoolHilos` and `Generador` used | `PoolHilos` creates named threads; `Generador` parallel per file; `E2E` thread logs; `AUDITORIA_INICIAL.md` | Idea reused; code not integrated |
| `ClusterComputing_1.java`, `Configuracion.txt` | Network-aware processing: identifies local IP, reads `Configuracion.txt`, reads remote `\\192.168.124.60\data` share for regions | Not reused: project is single-host multithreaded; no network share/IP mapping, no multi-node protocol. Relevant only to pending cloud Option B | No IP/UNC paths in project (grep only `127.0.0.1` default bind); `docs/DESPLIEGUE.md` documents Option B as pending confirmation | Not integrated (not required by written assignment) |
| `PP_Library.java`, `Global.java` | Teaching utility library (vectors/matrices/frequencies, random data) and global frequency arrays (non-thread-safe) | Not reused; project avoids shared global mutable arrays; uses own `ListaLong`, `Bytes`, `Ordenamiento`, per-worker local arrays | `AUDITORIA_INICIAL.md`; no dependency on `PP_Library`/`Global`; project compiles standalone | Not integrated; educational reference only |

### 2.4 Separate academic exercises (Section D)

| Item | Source evidence | Relationship to LSDFMS | Status |
|---|---|---|---|
| Task-oriented parallelism with 8 processes/dependency graph | `EP - PCP.docx`, "EXAMEN PARCIAL 15/10/2026 — PARALELISMO ORIENTADO A TAREAS": Java serial/parallel application with 8 processes/nodes, dependency model, pattern/trend search in multidimensional datasets | Separate exam exercise; no evidence it is an LSDFMS project requirement. The LSDFMS project does not implement an 8-process dependency graph; it uses phase-based dependencies. | N/A for LSDFMS (not missing) |
| Data-oriented parallelism: load balancing across N network-connected nodes | `EP - PCP.docx`, "PARALELISMO ORIENTADO A DATOS": Java serial/parallel load balancing of disk data across N1…Nn computers with different capacities | Separate exam exercise; audited revision is single-host multithreaded. No multi-node load balancer implemented. | N/A for LSDFMS (pending only if professor makes cloud/topology a requirement) |
| Unsupervised learning assignment | `TRABAJO DE APLICACION 1.docx` (17/09/2026, "Aplicación: Aprendizaje No Supervisado", restrictions no libraries, no ArrayList, disk not memory, etc.) | Different assignment/problem; its restrictions are not LSDFMS requirements. Project does use `ArrayList` in engine/UI helper code; this is not a violation of the LSDFMS assignment. | N/A for LSDFMS |
| QR decomposition, matrix exercises, OpenMP/CUDA examples, `Demo_PCP1.java`, etc. | `NOTAS DE CLASE…` (QR matrix exercise), `SILABO…` contents 7–13, `Demo_OPENMP.cpp`, `Global.java` | Classroom examples for other topics; not LSDFMS requirements | N/A for LSDFMS |

### 2.5 Cloud computing (Section E), project decisions and pending confirmation

| Item | Source / status | Evidence | Status | Missing work |
|---|---|---|---|---|
| Cloud deployment of audited revision `ab69c7e` | `SPECS.md` §5, §11, RF-10 (project decision, not written assignment); `ROADMAP.md` Fase 8 unchecked | `Dockerfile`, `.dockerignore`, `deploy/docker-compose.yml`, `deploy/aquadata.service`, `deploy/aquadata.env.example`, `docs/DESPLIEGUE.md` exist. No cloud artifacts in this repo; Docker daemon off; no cloud run performed here. `docs/INFORME_FINAL.md` §10 honestly states not executed. | **NOT VERIFIED / PARTIAL** (prepared only) | Confirm whether cloud is required and topology; if yes, deploy tested image/systemd unit to VM, add authentication/restrictions, execute INDEX/PACK/E2E remotely, record host/provider/artifact evidence; or formally merge/accept sibling branch (which has separate Azure evidence) |
| Real remote execution evidence in sibling repo | Sibling folder `aquadata-lsdfms/`, remote `Rodr1Dev/aquadata-lsdfms`, branch `rimac-cloud` (commits `3a3e2c7`, `e8774d1`, etc.) | `resultados/cloud/evidencia_cloud.txt` (Azure for Students, `aquadata-vm`, westus2, Standard_B4s_v2, 4 vCPU/16 GB, IP 4.155.211.134), `e2e_aquadata_cloud.txt`, `benchmark_cloud*.csv`, `sha256.txt`; live read-only check of `http://4.155.211.134:8080/health` returned **HTTP 200**. However, the branch diverged from shared base `c9375e2` and uses a different engine format ("slot"/`anchoRanura`)/UI/API token; it is **not merged** into audited revision. | External evidence exists; **not compliance evidence for this revision** unless team integrates/presents that branch | Decide whether sibling `rimac-cloud` branch is the team's official cloud deliverable; if yes integrate/document; otherwise deploy audited revision |
| Cloud topology (one VM vs multi-node) | `SPECS.md` §11; `indicaciones…` §4 (single server allowed; multi-server conceptual only) | No cloud provider/topology requirement in the written assignment or available class notes | **PENDING PROFESSOR CONFIRMATION** | Ask professor; do not implement multi-node without confirmation |
| Project decision: domain Rímac water quality | `SPECS.md` §4/§5 (project decision) | `Dominio.java`, `Generador.java`, UI labels, dataset, docs | Implemented & verified (PASS) | Confirm synthetic calibrated data acceptability |
| Project decision: 5 indices | `SPECS.md` §5; ROADMAP Fase 1 | `id`, `estacion`, `parametro`, `fecha`, `cuenca`; all built/verified | Implemented & verified (PASS) | Confirm exact semantics expected by professor |
| Project decision: 20 GB reference volume | `SPECS.md` §5; `indicaciones…` §3 (example, not formal minimum) | Only up to 320 MiB initial / 289 MiB post-PACK tested; no 20 GB run; FD scalability risk (H2) | **NOT VERIFIED** as volume; treated as design reference | Confirm if 20 GB is minimum; if so scale test after fixing FD-bounded merge/temp-space constraints |
| Project decision: configurable record structure | `SPECS.md` §5, RF-03; ROADMAP 1.3 | Fixed v2 schema constants (`Formato` offsets; static `Dominio.PARAMETROS`); configuration limited to dataset size/seed/threads | **PARTIAL** | Clarify required level of parametrization; add schema configuration/import if required |
| Project decision: hybrid data source | `SPECS.md` §4/§5 | Documented curated referential station catalog + synthetic calibrated measurements/alerts; no official ANA/OEFA data bundled; OEFA dataset exploration documented in `MODELO_DATOS.md` §2 | Implemented as documented (PASS with data-authenticity caveat) | Confirm official vs representative data requirement |
| Project decision: visual direction Ambiental / Sostenible | `SPECS.md` RF-09; `CODESTYLE.md` §8 | `web/css/estilos.css`, inline SVG river motifs, forest/teal/mint palette, screenshots `resultados/capturas/*.png`, `resultados/ui_e2e_*.png` | PASS (desktop visual inspection; responsive not independently audited) | Optional mobile/a11y verification |
| Observability: real metrics/state | `SPECS.md` RF-08; `CODESTYLE.md` §5 | Real progress from `PoolHilos` tasks, real logs from `Consola` listener, operation state, history JSONL, JVM metrics; UI tests checked 0 console errors, 0 external requests, real data | PASS | None confirmed |

---

## 3. Roadmap completion matrix

Status legend: PASS / PARTIAL / FAIL / NOT VERIFIED / NOT APPLICABLE. Items follow the exact order of checkboxes in `aquadata_adaptation_docs/ROADMAP.md` (75 items). Checkboxes in that file are not taken as proof; each row reflects independent inspection/execution.

### Fase 0 — Reconocimiento y línea base (items 0.1–0.8)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 0.1 | Identify project root and distinguish app/demos/data/docs | `proyecto-simulador/` app; `drive-download…` reference; `aquadata_adaptation_docs/` spec docs; root `DataIndex.java` etc. reference | `docs/AUDITORIA_INICIAL.md`; directory inspection | PASS | None |
| 0.2 | Inventory folders, languages, versions, deps, scripts, entry points | Java 17 (33 source files), static web, `.bat` scripts, no external libraries | `AUDITORIA_INICIAL.md` §1–2; independent compile `javac --release 17` exit 0 | PASS | None |
| 0.3 | Read SPECS/README/CODESTYLE/course materials | All project docs and 5 `.docx` extracted/read in audit; local copia of Drive folder inspected; Drive URL itself required sign-in | This audit §0; source texts extracted | PASS (docs read); Google Drive direct access unavailable (recorded) | None for local materials |
| 0.4 | Inspect key professor examples | All listed Java examples inspected (source/methods) | This report §2.3; `AUDITORIA_INICIAL.md` | PASS | None |
| 0.5 | Determine AquaData files vs independent exercises | App under `proyecto-simulador`; course demos/data identified; sibling repo identified as external | `AUDITORIA_INICIAL.md`; repo inspection | PASS | Sibling repo is untracked in working tree (not part of audited commit) |
| 0.6 | Run project unmodified and save baseline | Baseline v1 E2E artifact preserved; independent current E2E reproduces PASS | `resultados/legacy_v1/baseline_e2e_inicial.txt` (PASS); independent sandbox `e2e_aquadata.txt` PASS 5×8 MiB | PASS | None |
| 0.7 | Register compile failures, paths, missing data, incomplete behavior | `AUDITORIA_INICIAL.md` records baseline audit and gaps; this audit adds defects M1–M4/H1–H2 | `AUDITORIA_INICIAL.md`; this report §6 | PASS | None |
| 0.8 | Class/module map and feature inventory | `AUDITORIA_INICIAL.md` §2 updated for v2? describes initial v1 then migration; current modules list in README | `AUDITORIA_INICIAL.md`, `README.md` tree | PASS | Minor: `AUDITORIA_INICIAL.md` primarily v1 inventory; current map in README/INFORME |

### Fase 1 — Requisitos y modelo de datos (items 1.1–1.8)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 1.1 | Translate LSDFMS statement into observable flows | Flow documented: generate→INDEX→queries→purge→PACK→verify; API contract | `MODELO_DATOS.md`, `CONTRATO_API.md`, `E2E` | PASS | None |
| 1.2 | Document Rímac case and data provenance | Domain catalog + hybrid provenance documented; synthetic calibrated data | `MODELO_DATOS.md` §1–2; dataset scan (12 stations, 11 params, 2.46M records) | PASS (with data-authenticity caveat) | Confirm official vs representative data |
| 1.3 | Define parameterizable model of variable fields/records compatible with current data | v2 format supports variable records/fields; **schema itself is hardcoded** (`Formato` fixed offsets; `Dominio.PARAMETROS`/`CUENCAS` static arrays); only dataset size/seed/threads configurable | `Formato.java` lines 40–88; `Dominio.java` lines 36, 65, 80; `Main.java` options | **PARTIAL** | Make schema runtime-configurable if required by project decision; clarify with professor |
| 1.4 | Define minimum metadata per file/structure/record/index/state | `metadata.cat` schema/files/indices/generations; file headers; operation history | `Metadata.java`; `meta --esquema`; E2E | PASS | None |
| 1.5 | Define logical deletion convention and PACK semantics | `marca` 0/1; purge criteria; journal/commit/roll-forward semantics documented | `MODELO_DATOS.md` §6; `Eliminador`, `Compactador`, `Recuperador`; E2E | PASS | None |
| 1.6 | Define five planned indices tied to real domain fields | `id`, `estacion`, `parametro`, `fecha`, `cuenca`; non-decorative (all used in API/UI/verifier) | `Formato.CAMPOS`; `Indice`; E2E queries all 5; UI `Mediciones`; data scan | PASS | Confirm semantics with professor if needed |
| 1.7 | Document binary/text formats, encoding, delimiters, lengths, offsets, validation | Format spec complete (AQDF/LSIX/LSMD, big-endian, UTF-8 strings, offsets) | `MODELO_DATOS.md` §3–4, §8; `Formato.java` | PASS | None |
| 1.8 | Design migration if current format insufficient | ADR-001 documents v1→v2 migration: keep engine, new v2 domain schema, v1 only in git history/baseline; no persisted v1 repository to convert | `AUDITORIA_INICIAL.md` §5; `MODELO_DATOS.md` §7 | PASS | No automated v1→v2 converter (not needed; no v1 data present) |

### Fase 2 — Persistencia y acceso directo (items 2.1–2.7)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 2.1 | Audit current RAF/seek/TXT-DAT conversion | Audit documented; RAF central; TXT-DAT examples identified as references | `AUDITORIA_INICIAL.md` §2–3; independent code grep | PASS | None |
| 2.2 | Preserve/correct existing implementation where adequate | Same classes (`LectorSecuencial`, `EscritorBloques`, `Bytes`, `Ordenamiento`, `ListaLong`, `PoolHilos`, `ColaSincronizada`) preserved and extended | Git history; source inspection | PASS | None |
| 2.3 | Read/write variable records via valid offsets | Index refs point to `(file, offset)`; `LectorSecuencial` yields offsets; `Metadata.leerRegistro` reads at offset | E2E queries all 5 indices; persisted repo verify; independent edge tests | PASS | None |
| 2.4 | Validate bounds, lengths, encoding, truncated files | `Formato.validarComun`, `LectorSecuencial` length/truncation checks, `CabeceraArchivo` magic/version/finDatos, `Metadata.leerRegistro` bounds, `Registro` string bounds | Independent edge test truncated `F003.dat`: `verificar` errored "Registro truncado…" exit 1; `pack` aborted "Archivo truncado", originals unchanged, no journal; invalid CLI args exit 1 | PASS | None |
| 2.5 | Resource closing and exception handling | try-with-resources widely used; `Indice.close`, `LectorSecuencial.close` flush marks; exceptions propagate | Code review; edge tests; compilation clean | PASS (minor) | Some IOExceptions are swallowed in API helpers (`ServicioConsultas` catches; `ServidorWeb.enviarJson`) — see L3; no data-path silent failures observed |
| 2.6 | Avoid loading entire repository into memory | INDEX uses bounded `CAP_RUN` chunks; phase 2 buffers bounded; PACK/purge/verify stream per file; per-record direct reads | Code review `Indexador` arrays, `LectorSecuencial` 1 MiB buffer; E2E 343k–683k records; `Eliminador.eliminarPorEstacion` loads all postings for one station (`buscarTodos`) — potential large memory spike at 20 GB | PASS (with note) | Stream station deletion instead of `buscarTodos` for large volumes (L6/H2) |
| 2.7 | Controlled reproducible dataset/generator if needed | Deterministic generator with seed; size/files configurable; domain simulation | `Generador.java`; identical regeneration seed 2026; binary scan; E2E reproducible | PASS | Generator clock produces timestamps into future 2038 (L4) |

### Fase 3 — Metadatos y operación de archivos (items 3.1–3.5)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 3.1 | Catalog of F1..Fn components | `Metadata.Catalogo.archivos`; `Metadata.actualizar` discovers existing `Fnnn.dat` | `meta` output; repository files; API `/api/archivos` | PASS | None |
| 3.2 | Register structure, size, version, record count, file state | Schema in catalog; per-file size/total/eliminated/bytes/generation/id range; headers magic/version/gen | `Metadata.java`; `CabeceraArchivo.java`; independent scan verified headers vs catalog | PASS | Version recorded in file headers/global format version, not per-file field in catalog (adequate) |
| 3.3 | Catalog recovery after unexpected close | Atomic metadata write; `leerORecuperar` reconstructs from headers; `Recuperador` handles PACK journal & catalog | E2E corrupts `metadata.cat` and rebuilds; independent CLI corrupted metadata test rebuilt catalog (F001 hash unchanged) and `verificar` 0 errors | PASS | None |
| 3.4 | Validate catalog vs physical files | `Verificador` checks counts, size, generation, totals, eliminated; catalog rebuild on mismatch | Persisted repo verify CORRECTO; edge tests; `Metadata.actualizar` rebuilds index info | PASS | None |
| 3.5 | Expose exploration/query operations from backend | API endpoints (`/api/estado`, `/archivos`, `/indices`, `/consultas`, `/estaciones`, etc.); CLI commands; UI | UI E2E 34/34; independent API/CLI tests; `CONTRATO_API.md` | PASS | None |

### Fase 4 — INDEX (items 4.1–4.8)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 4.1 | Audit `DataIndex.java` algorithm/format | In-memory permutation table over fixed-width `PPCCPP.DAT`, bubble sort per field, prints table, no persistent index | `DataIndex.java`; `AUDITORIA_INICIAL.md` | PASS | None |
| 4.2 | Compare with per-field index requirement | Not sufficient (memory-only, fixed width, 2 indices? actually 5 int columns; no persistent output); replaced | `AUDITORIA_INICIAL.md`; `Indexador`/`Indice` | PASS | None |
| 4.3 | Design persistent index structure with record position refs | Partitioned files `indice_<campo>_pNN.idx`: 32 B header + 16 B entries `(key, location)`; 5 fields | `MODELO_DATOS.md` §4; `Formato.java`; persisted index files; scan | PASS | None |
| 4.4 | Build indices without opaque library algorithm | Own merge sort (`Ordenamiento`), own min-heap (`Indexador`), own binary search (`Indice`) | Code inspection; no external libs; E2E digest | PASS | None |
| 4.5 | Implement index search/query | `Indice.buscar`, `buscarConLimite`, `contar`, `contiene`, `buscarRango`; API/CLI/UI | E2E queries all 5; persisted verify; UI E2E query by parameter/station; edge missing index error/409 | PASS | None |
| 4.6 | Allow index rebuild and validation | Re-running `index` rebuilds; `Verificador` validates; `recuperar` rebuilds missing/stale indices | E2E reindex after PACK; metadata corrupt recovery; independent missing-index `verificar` error and `recuperar`/verify; E2E 0 errors | PASS (except empty-repo bug M1) | Fix M1 for zero-active-record repo |
| 4.7 | Measure time, volume, resource use | Benchmark times/volumes; JVM metrics in API; progress tasks | `benchmark.csv`; independent benchmark; `/api/monitoreo`; code review | PASS | No per-thread CPU/disk/RSS profiling; not required explicitly |
| 4.8 | Keep serial reference to compare equivalence | 1-thread serial build in E2E + parallel build; logical digest comparison | E2E "IDENTICA"; independent sandbox E2E "IDENTICA"; `PruebaE2E.huellaIndices` | PASS | None |

### Fase 5 — PACK (items 5.1–5.7)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 5.1 | Record states and deletion mark | `marca` byte 0=ACTIVO/1=ELIMINADO; header `eliminados`/`bytesEliminados`; logical delete via `Eliminador` | `Formato`, `Eliminador`, `CabeceraArchivo`; E2E purge; data scan | PASS | None |
| 5.2 | Safe strategy to create compact file without premature destruction | `.tmp` built & validated in parallel; journal `pack.journal`; atomic moves; roll-forward; recovery removes pre-commit orphans | `Compactador`, `Recuperador`; E2E pre/mid failure injection; independent truncated test preserved originals | PASS | Journal has no checksum/expected count (minor; header validated). See M2 cross-process lock |
| 5.3 | Copy only active records and preserve content | `compactarArchivo` copies only `marca==ACTIVO`; validates header; `idMin/idMax` recomputed | E2E active fingerprint identical; persisted `datos` scan after PACK (0 marks, 2,457,788 active); size reduction | PASS | None |
| 5.4 | Update offsets, indices, metadata after compaction | Generation increments; old indices deleted/invalid; reindex in `MotorOperaciones.pack`; metadata updated; API rejects stale indices | E2E post-PACK queries/verify; stale index rejection test in E2E; persisted metadata/index gen 5 vs data gen sum 5; independent verify | PASS | None |
| 5.5 | Error handling, interruption, recovery | `fallo=pre/mid` simulation; `Recuperador.reparar` roll-forward / cleanup / catalog rebuild / reindex; `Recuperador` also run by CLI operations before mutating | E2E PASS both failure modes; independent corrupted metadata CLI recovery; truncated file pack aborted safely; recovery cleaned 3 orphan tmp files | PASS | Catalog corruption without tmp requires explicit `recuperar` CLI (UI GET rebuilds); documented in `DESPLIEGUE.md`; acceptable |
| 5.6 | Avoid incompatible simultaneous compactions/reads/writes | API `OperacionManager` allows one active operation and returns 409; `Compactador` rejects if journal exists. **But:** no inter-process lock; two CLI processes can both pass journal check before journal written and write same `.tmp`; concurrent reader can observe partial index partition set during delete-then-move publish | Code inspection `OperacionManager` lines 97–98, `Compactador` lines 50–62, `Indexador` lines 137–139; no reproduction attempted on shared repo | **PARTIAL** | Add lock file/atomic swap or index generation directory; document single-writer constraint; see M2 |
| 5.7 | Measure size before/after and time | PACK metrics in resumen/`historial.jsonl`; benchmark PACK times; E2E sizes | `benchmark.csv`; E2E 80.0→72.3 MB; persisted 320→289 MiB; independent sandbox benchmark | PASS | None |

### Fase 6 — Paralelismo y coordinación (items 6.1–6.8)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 6.1 | Independent work units for INDEX/PACK | INDEX: file/segment (phase 1), field×partition (phase 2); PACK: one task per file; purge/verify per file | `Indexador`, `Compactador`, `Eliminador`, `Verificador`; E2E logs; benchmark | PASS | None |
| 6.2 | Document dependencies, partitioning, sync, shared resources | `INFORME_FINAL.md` §4–6; class comments; `MODELO_DATOS.md` | Docs inspected; matches code | PASS | Document concurrency limitations from M2 if kept |
| 6.3 | Parallel execution with explicit threads | `PoolHilos` own `Thread`s consuming `ColaSincronizada`; `ServidorConsultas` threads; `OperacionManager` background thread | E2E logs; benchmark; `grep new Thread`; no core `ExecutorService` | PASS | None |
| 6.4 | Avoid races on files, indices, metadata, temporaries | Within one operation workers own disjoint data/tmp/indices; synchronized accumulators; metadata writes synchronized/atomic. Gaps: cross-process writers; concurrent reader during index publish can see partial partitions; `Consola`/`Historial` append etc. are synchronized in-process | Code inspection; normal E2E passes; no concurrent-process test | **PARTIAL** | Fix M2 (locks/atomic index publish); document single-writer; retest concurrency |
| 6.5 | Audit `SynchronizedQueue.java` and reuse idea only if fits | Audited; own `ColaSincronizada` (FIFO monitor) used in `PoolHilos` and `ServidorConsultas`; `BlockingQueue` library not used | `ColaSincronizada.java`, `PoolHilos`, `ServidorConsultas`; E2E out-of-order responses | PASS | None |
| 6.6 | Error propagation and task cancellation | `PoolHilos` captures first worker Throwable, `cola.vaciar()` drops pending tasks, joins workers, rethrows with cause; `ColaSincronizada` closed at start; no user cancel endpoint for running operation (not required) | Code; edge tests (truncated file aborts operation with error); E2E failure injection errors propagate | PASS (error propagation; pending-task cancellation; no explicit cancel UI) | Optional administrative cancellation if desired |
| 6.7 | Compare serial and parallel results | E2E serial vs parallel digest; verifier; benchmark | E2E "IDENTICA"; independent rerun "IDENTICA"; verifier 0 errors | PASS | None |
| 6.8 | Measure speedup and explain scalability limits | Benchmark CSV; report explains CPU vs single-disk I/O, HT, Amdahl; independent measurements corroborate | `benchmark.csv` table; `INFORME_FINAL.md` §8.3; independent sandbox timings | PASS | Explain 20 GB FD/IO limit risk in final presentation |

### Fase 7 — Interfaz y experiencia AquaData (items 7.1–7.7)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 7.1 | Inspect existing UI before redesign | Baseline had CLI/menu only (no web UI); documented | `AUDITORIA_INICIAL.md`; `Main.java` menu preserved | PASS | None |
| 7.2 | Apply Ambiental / Sostenible visual direction | Dark forest-green sidebar, water/teal accents, mint highlights, light background, inline river SVG, clean cards/tables | Manual visual inspection of `resultados/capturas/inicio.png`, etc.; screenshots regenerated in E2E; CSS inspection | PASS | None |
| 7.3 | Preserve working routes/components | CLI commands/bat scripts preserved and adapted; menu retained; old v1 artifacts moved to `legacy_v1/` | `Main.java`, `.bat` files; git history | PASS | None |
| 7.4 | Build views for summary, files, indices, operations, monitoring, history per real scope | 9 views: Inicio, Mediciones, Puntos de muestreo, Archivos, Índices, Procesamiento, Monitoreo, Reportes e historial, Configuración; no placeholder screens found | `web/index.html`, `web/js/views.js`; UI E2E visits all 9; screenshots | PASS | None |
| 7.5 | Connect UI to real backend state/metrics | All views call `/api/...`; no hardcoded demo metrics/mocks/random; UI displays real records, indices, times, logs; E2E checks no console errors/external requests | `grep` no mock/hardcoded metrics; UI E2E PASS (real backend); API results match DOM | PASS | None |
| 7.6 | Clearly distinguish available/running/completed/failed states | Status pill, operation states (`EJECUTANDO/COMPLETADO/FALLIDO`), badges, progress bar, logs; UI E2E checks idle/running/completed transitions | UI screenshots/captures; `components.js`; E2E steps 1–12 | PASS | Failure-state rendering verified by code/subagent prior mock, not triggered in this audit's real UI E2E; verify in demo if needed |
| 7.7 | Empty/loading/error states and confirmation for destructive ops | Empty repository state in Inicio; skeletons; error states with retry; confirmation modal for `generar`, `purgar`, `pack`, `benchmark`; backend also enforces `confirmar:true` | UI E2E step 0 empty state, step 1/7/8/12 confirmations; `ServidorWeb` validation; 400 on missing confirmation (code) | PASS | None |

### Fase 8 — Despliegue cloud (items 8.1–8.6)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 8.1 | Confirm professor topology before choosing infrastructure | No topology confirmation in source documents/available transcript; project docs state pending | `ROADMAP.md` unchecked; `SPECS.md` §11; `indicaciones…` only allows single server conceptually | **NOT VERIFIED / PENDING** | Ask professor; record answer |
| 8.2 | Environment config, remove hardcoded paths/IPs | CLI options `--dir`, `--resultados`, `--web`, `--host`, `--puerto`; Docker env `AQUADATA_*`; app default bind `127.0.0.1`; no hardcoded data paths/IPs in code | `Main.java`, `ServidorWeb.java`, `Dockerfile`; grep | PASS | Dockerfile env only covers dir/results/port (host hardcoded 0.0.0.0 in entrypoint, acceptable); docs use placeholders |
| 8.3 | Deploy in minimum remote environment | **Not performed for this revision.** Only prepared files exist. Sibling repo branch has Azure deployment evidence/live `/health` 200 but is a divergent implementation not merged here | `ROADMAP.md` unchecked; `docs/INFORME_FINAL.md` §10; audit check of sibling repo; Docker daemon unavailable | **FAIL / NOT VERIFIED (blocked)** | Deploy and verify in confirmed environment, or formally integrate sibling deliverable |
| 8.4 | If multi-node required, define protocol/task distribution/failure handling/coordination | Not implemented; no multi-node requirement confirmed | Code single JVM only; `docs/DESPLIEGUE.md` Option B pending | **N/A / NOT STARTED pending confirmation** | Only if professor requires Option B |
| 8.5 | If single VM used, prove remote execution and in-server parallelism | Prepared systemd/Docker/compose and guide; no remote execution evidence in this repo. Sibling branch evidence exists separately (Azure `aquadata-vm`, `Standard_B4s_v2`, cloud E2E, benchmark) | `deploy/*`, `docs/DESPLIEGUE.md`; sibling `resultados/cloud/*`; live sibling `/health` HTTP 200 | **FAIL / NOT VERIFIED for this revision** | Deploy prepared artifacts or integrate sibling evidence; capture remote host/provider/log/E2E artifacts in this repo |
| 8.6 | Document access, configuration, logs, persistence, recovery | `docs/DESPLIEGUE.md` prepared (local + Option A steps, volumes, logs, recovery, security note); no remote access details because no deployment in this repo | `docs/DESPLIEGUE.md`; `ROADMAP.md` unchecked | **PARTIAL** | Complete with actual remote host/provider/access/runbook evidence after deployment |

### Fase 9 — Rendimiento, robustez y entrega (items 9.1–9.7)

| # | Roadmap item | Actual implementation | Evidence | Status | Remaining work |
|---|---|---|---|---|---|
| 9.1 | Execute scenarios with different sizes/configurations | Generated/tested 1×1 MiB, 2×2 MiB, 3×4 MiB, 5×8 MiB, 5×16 MiB, 5×64 MiB; threads 1/2/4/8; hilos variants; seed | Independent sandbox tests + existing artifacts; data scan | PASS | 20 GB remains untested (decision question) |
| 9.2 | Compare serial/parallel same data/conditions | `Benchmark` warm-up/best-of-N; E2E 1 vs N threads same dataset; equivalence digests | `benchmark.csv`; E2E artifacts; independent sandbox E2E/benchmark | PASS | Method is warm-cache/best-of-N; state clearly in presentation (cold-cache/multi-disk not measured; one outlier run observed and excluded by documented best-of-3 rerun) |
| 9.3 | Verify data/index integrity after each operation | `Verificador` catalog/data/5-index checks; E2E after PACK; persisted repo verify; independent edge tests | Independent `VERIFICAR: CORRECTO` on persisted `datos`: 1,226 samples × 5 fields = 6,130 refs, 2,005 index entries, 0 errors; E2E 0 errors; truncated/missing-index caught; **edge empty repo fails** | PASS (core) | Fix M1; strengthen verifier sampling for small files (L1) |
| 9.4 | Document limitations, metrics, decisions, results | `INFORME_FINAL.md`, `README`, `EVIDENCIAS`, `DESPLIEGUE`; honestly notes cloud not executed and 20 GB not tested | Docs inspected; match most behavior | PASS | Update docs with audit findings M1–M4/H2 and sibling cloud branch status |
| 9.5 | Review README/docs match actual implementation | README commands/endpoints/artifacts accurate; checksums match; minor caveats: docs don't mention discovered edge defects; `EVIDENCIAS` dated earlier; README says "5×64 MB (inicialmente 320 MB y 2 719 062 registros)" matches history log; root README encoding/console display mojibake only display artifact | Docs vs code/execution; recomputed checksums | PASS (minor) | Add known-limitations/audit reference; keep claims aligned |
| 9.6 | Final medium/high E2E and repeatable artifact | `java -cp out lsdfms.Main e2e` (5×16 MiB) PASS; `node herramientas/e2e_web.mjs` 34/34 PASS; repeatable in sandbox with 5×8 MiB and 3×4 MiB; artifacts + screenshots + checksums | `resultados/e2e_aquadata.txt`, `e2e_web.txt`, `EVIDENCIAS.md`; independent sandbox re-runs PASS | PASS | Add edge-case tests/fixes M1–M3 only after audit; final artifacts should be regenerated after any code fix |
| 9.7 | Prepare academic demonstration of problem, solution, parallelism, results | `docs/INFORME_FINAL.md` complete academic report (problem, case, design, algorithms, parallelism, results, compliance, limits); UI/CLI demo; artifacts; no slide deck file in repo | `INFORME_FINAL.md`; screenshots; reproducible commands in README | PASS (report + demo ready) | Optional slide deck; rehearse demo and prepare answers to §8 |

### Decisiones bloqueantes (items D.1–D.4)

| # | Decision item | Evidence / status | Status | Remaining work |
|---|---|---|---|---|
| D.1 / 8.1 | Cloud topology: one VM vs multi-node | `ROADMAP.md` unchecked; no professor confirmation in source materials; sibling branch used one Azure VM (4 vCPU) but not integrated | **PENDING / NOT VERIFIED** | Confirm with professor; then deploy accordingly |
| D.2 | 20 GB as design target vs requirement | Transcript/`indicaciones…` §3 says example, not formal minimum; project docs treat as reference; **no 20 GB run**; scalability risk H2 | **PARTIAL / confirmation pending** | Confirm; if required, address scalability and execute larger test |
| D.3 | Final format and variable record structure | v2 `AQDF` documented and implemented; format is fixed schema, not runtime-configurable; ADR-001 migration documented | **PASS as project decision; professor confirmation not established** | Confirm schema parametrization expectation |
| D.4 | Selection/semantics of five indices | Implemented/verified 5 indices; all non-decorative | **PASS as project decision; professor confirmation not established** | Confirm expected index structure/semantics (e.g., B-tree vs sorted binary search; per-component indices) |

---

## 4. Functional audit

### 4.1 File repository and persistence — PASS (with edge defect M1)

- `proyecto-simulador/datos/` contains five binary data files `F001.dat`–`F005.dat`, `metadata.cat`, and five index families (`indice_id`, `indice_estacion`, `indice_parametro`, `indice_fecha`, `indice_cuenca`, with 8/8/8/8/3 partitions). File sizes: 60,605,957; 60,577,187; 61,002,089; 60,464,739; 60,421,688 bytes = **303,071,660 bytes (289.0 MiB)**.
- Independent binary scan of all five files: 2,457,788 records, 0 `marca=ELIMINADO`, magic `0x41514446` (`AQDF`), version 2, generation 1, header totals match physical record counts and file sizes. Types: 2,308,050 `MEDICION`, 149,726 `ALERTA`, 12 `ESTACION`. Record lengths: 105–257 bytes (average 123.3). Stations: 12 (codes 101–112). Parameters present: 0–6, 8–11 (parameter 7 absent after purge+PACK as expected). Basins: 787,497 / 790,601 / 879,690 records.
- `metadata.cat` lists all files with consistent stats; `meta` output matches scan. Restart/separate JVM read-only verification succeeded (CLI `meta`, `verificar` with temporary results dir; no repository mutation). Metadata corruption recovery verified in E2E and in independent CLI `recuperar` test (catalog rebuilt from headers; data file hash unchanged; `verificar` 0 errors).
- **Data realism observation:** generated timestamps span **2025-03-01 to 2038-04-05 UTC** in `datos` (future dates relative to 2026). Cause: each station visit advances its clock 1–8 hours and each 64 MiB file contains tens of thousands of visits. This does not break operations, but looks anachronistic for a monitoring log (defect L4).

### 4.2 Direct access — PASS

- `Metadata.leerRegistro(dir, ubicacion)` uses `raf.seek(offset)`, validates offset ≥ 64, offset+len within file, length 38..65536, reads exact record. `Indice.buscar/buscarConLimite/buscarRango` return packed `(file<<48)|offset`.
- Independent E2E: index `id` resolves exact location, `estacion`/`parametro`/`cuenca` contain sample location, `fecha` range returns only in-range records and future range empty. `Verificador` samples active records and checks presence of `(key, location)` in all 5 indices via O(log n) composite binary search; 0 errors.
- Query reads: id binary search ~18 probes at 343k–683k records; API query test returned 18 probes on 33,781 entries; log₂ scaling consistent.

### 4.3 Variable-length records and fields — PASS

- Record delimiter is `int32 longitud` at offset 0; `LectorSecuencial` reads length, validates 38..65536 and truncation; actual records vary 105–257 bytes across 3 layouts.
- Variable strings use 2-byte big-endian UTF-8 byte length; `Registro.decodificar` bounds-checks every string against record end; `Bytes.getCadena`/`putCadena` used for generator, decoding, and alerts. All values/units/methods/observations/stations decoded successfully in E2E and dataset scan.

### 4.4 Metadata — PASS

- Atomic `metadata.cat.tmp` → `moverAtomico` replacement; `Metadata.leerORecuperar` catches missing/corrupt catalog and rebuilds from data headers (`actualizar`); `Recuperador` checks coherence, reconstructs catalog, reindexes if requested. Catalog↔physical headers validated by `Verificador`. Evidence: existing E2E and independent tests above.

### 4.5 INDEX — PASS (core) / MEDIUM defect at empty-repository boundary

- Two-phase external merge-sort, parallel by file/segment in phase 1 (up to 8 segments when threads > files), then by field × quantile key partitions in phase 2 using own k-way heap. Runs use 16-byte entries; `CAP_RUN=262,144`. Submission moves partials into `indice_<campo>_pNN.idx`; `Metadata.actualizar` records entries/size/generation. Stale generation rejects queries.
- Independent E2E PASS: serial vs parallel digest identical; 683,845 records in existing artifact; sandbox 343,209 records with 1.72× at 4 threads. Benchmark real: 1.57× INDEX at 4 threads (see §5).
- **Defect M1 (reproduced):** with zero active records (all 8,306 records logically purged then PACKed to a 64-byte empty `F001.dat`), `INDEX` logged `0 registros activos -> 0 runs`, exited 0, but created **no `.idx` files**; subsequent `verificar` failed with `No existe el indice por id` (exit 1). Cause: in `Indexador.planificarFusion`, boundary dedup loop at lines 296–311 only adds a row when it differs from the previous; with `k=0` and `particiones=1`, the final boundary equals the first, so `limites` has only one row → `nPart=0`. Data remains intact; edge case (empty index) is functionally broken.

### 4.6 Index lookup — PASS (with server-mode caveat M3)

- `Indice`: binary search O(log n) over fixed 16-byte entries; `buscarConLimite` / `contar` / range scan use buffered sequential blocks; `contiene` composite binary search; validation of magic/version/campo/generation/truncation. 5 indices persisted; API query filters logically deleted records (reads record and skips `marca!=ACTIVO`, reports `omitidosEliminados`).
- **Defect M3 (reproduced):** `ServidorConsultas` asks indices directly and does **not** filter tombstones; after `purgar --parametro 7` but before `PACK`, an independent server run (2 files×2 MiB, 4 clients×30 queries, 4 threads) returned records marked deleted and its own independent verification failed with errors like `estacion=101 apunta a un registro eliminado` (exit 2). After `PACK` (as in E2E), it passes 960/960. Consistency gap between API/CLI/UI queries (which handle/flag tombstones) and concurrent server (which assumes no tombstones).

### 4.7 PACK — PASS (core/recovery) / defects M1, M2

- Logical deletion (`Eliminador`) and physical compaction (`Compactador`) separated; PACK builds `.tmp` per file in parallel, validates header/size/total/generation, writes journal, atomically moves, deletes obsolete indices, updates catalog; coordinator reindexes. Recovery (`Recuperador`) handles pre-commit orphans, mid-commit roll-forward, catalog reconstruction, reindex.
- Verified:
  - Existing E2E: 683,845 initial, 65,584 marked (Plomo), PACK to 618,261 active, 80.0→72.3 MB, active fingerprint identical, 0 verifier errors, stale index rejected, recovery both failure points PASS.
  - Real dataset `datos`: 2,719,062 generated → 261,274 marked → 2,457,788 active post-PACK; 320 MiB → 289.0 MiB; 0 eliminated marks; parameter 7 physically absent; metadata/index generation 5 consistent; verifier 0 errors.
  - Independent edge test: truncated `F003.dat` caused `pack` to abort with `Archivo truncado`, no journal, F001 hash unchanged; `recuperar` cleaned 3 orphan `.tmp`s. Independent corrupt metadata rebuilt.
- Empty active set edge (M1) breaks subsequent index creation as above.

### 4.8 Parallel processing — PASS (with scalability risk H2 and concurrency caveat M2)

- Explicit `Thread`s in `PoolHilos` (bounded by task count), `ColaSincronizada` own monitor implementation, synchronized accumulators, disjoint ownership. Parallel phases: generation (per file), INDEX phase 1 (file/segment) and phase 2 (field×partition), purge (per file), PACK (per file), verify (per file), concurrent query server (thread-per-server/client with queues/mailboxes). Named threads appear in logs; progress reflects completed tasks. HTTP server uses JDK fixed thread pool for requests (implicit request parallelism outside core LSDFMS algorithm; documented).
- Speedups real and reproducible but modest due disk I/O: see §5. Worker count 8 often slower than 4 for INDEX due hyper-threading/single disk; PACK is copy-bound. Not a failure; Amdahl/I/O explanation is provided in report.
- **Scalability defect H2 (static analysis):** phase-2 merge opens one `RandomAccessFile` per run (`LectorRun[]` length k, lines 392–400). For the 20 GB reference (≈154M records if avg 123 B → ~588 runs at `CAP_RUN=262,144`), a single merge task can hold ~588 file descriptors, and with multiple concurrent tasks (threads) this can exceed Linux default soft limit 1024. Also `Eliminador.eliminarPorEstacion` calls `buscarTodos` loading all postings for the station into memory. Only ≤320 MiB has been tested; 20 GB is unverified.

### 4.9 UI/backend integration — PASS

- `ServidorWeb` (JDK `HttpServer`, built-in MiniJson, static file serving with path traversal guard) exposes 15+ API endpoints; frontend 9 modules consume only real API; E2E with Chrome headless + CDP in sandbox reproduced **34/34 checks OK, 0 FAIL**: empty repo → generate confirmation → INDEX → query by parameter → stations → “Ver mediciones” → file inspect modal → purge confirmation → PACK confirmation → verify → indices → monitoring (real JVM metrics) → benchmark → reports (history/benchmark/artifacts) → config; 0 console errors, 0 JS exceptions, 0 external requests. Visual direction verified from screenshots (forest green/teal/mint, river SVG, cards/tables). No mock data/placeholder screens found; `grep` found no mock/hardcoded metrics/external URLs in web JS (only XML namespace/data URIs).
- **Security gap M4:** no authentication/token on API; if launched with `--host 0.0.0.0` (supported, and Dockerfile uses host 0.0.0.0), anyone who can reach port 8080 can call destructive POST endpoints (`confirmar:true`). Default CLI bind is 127.0.0.1 and docs warn; still blocks safe public-cloud exposure without a proxy/token. (Sibling `rimac-cloud` branch added token/Host checks, not in this revision.)

### 4.10 Remote/cloud execution — NOT VERIFIED for this revision

- This revision has no remote deployment evidence; `ROADMAP.md` Fase 8 items 8.1, 8.3, 8.4, 8.5, 8.6 are unchecked; `docs/INFORME_FINAL.md` §10 admits no remote execution. Deployment files (`Dockerfile`, `deploy/docker-compose.yml`, `deploy/aquadata.service`, `deploy/aquadata.env.example`) are unverified here (Docker daemon not running; systemd unit not exercised). Running locally is explicitly not claimed as cloud compliance.
- Sibling repository `aquadata-lsdfms/` (remote `Rodr1Dev/aquadata-lsdfms`, branch `rimac-cloud`, detached from our `c9375e2` and diverged) contains real Azure evidence: `resultados/cloud/evidencia_cloud.txt` (hostname `aquadata-vm`, Linux 7.0.0-1020-azure, 4 cores, 16 GB, OpenJDK 17.0.21.1, Azure westus2 `Standard_B4s_v2`), cloud E2E PASS, benchmarks, SHA-256 file; its endpoint `http://4.155.211.134:8080/health` returned HTTP 200 during this audit. However, it runs a different implementation (slot-format engine, different UI, token auth) and is not merged into revision `ab69c7e`. If the team designates that branch as the official cloud deliverable, it should be integrated/documented; otherwise cloud remains open for this codebase.

---

## 5. Performance audit (measured results only)

### 5.1 Main repo dataset (5 files × 64 MiB target)

| Metric | Value | Source |
|---|---|---|
| Files | 5 (`F001.dat`–`F005.dat`) | `datos/`, `meta` |
| Initial volume / records | 320 MiB target (5×64 MiB); 2,719,062 records generated | `historial.jsonl` `GENERAR`, `INFORME_FINAL` |
| After logical purge (`parametro=7`) + PACK | 2,457,788 active records; **303,071,660 bytes = 289.0 MiB**; 261,274 records physically removed (31.0 MiB reclaimed); generation 1; 0 tombstones | `meta`, independent binary scan, `historial.jsonl` |
| Index size | 5 × 37.5 MiB displayed = ~187.5 MiB (5×2,457,788 entries × 16 B + headers) | `meta`, file sizes |
| Record types / lengths | 2,308,050 MEDICION; 149,726 ALERTA; 12 ESTACION; lengths 105–257 B (avg 123.3) | Python scan |
| Persistent integrity | `VERIFICAR: CORRECTO`: 1,226 samples × 5 fields = 6,130 refs, 2,005 index entries, 0 errors (1.9 s) | Independent CLI run on `datos` (temp results dir) |

**Important:** numbers in `meta`/README are binary MB/MiB; report uses both bytes and MiB to avoid unit ambiguity.

### 5.2 Benchmark artifact (`resultados/benchmark.csv`, best of 3, 5×64 MiB target, post-PACK 289 MiB / 2,457,788 records)

Machine measured: AMD Ryzen 7 7435HS (8 physical cores / 16 logical), 11.7 GB RAM, SSD, Windows 11, OpenJDK 17.0.16.

| Threads | INDEX ms | INDEX speedup | Efficiency | PACK ms | PACK speedup | Efficiency |
|---|---|---|---|---|---|---|
| 1 | 1,408 | 1.000 | 100% | 440 | 1.000 | 100% |
| 2 | 1,070 | 1.316 | 65.8% | 336 | 1.310 | 65.5% |
| 4 | 896 | **1.571** | 39.3% | 376 | 1.170 | 29.3% |
| 8 | 1,004 | 1.402 | 17.5% | 357 | **1.232** | 15.4% |

- Speedup formula checked: speedup = T(1)/T(n); efficiency = speedup/n; CSV values match (rounded 3 decimals).
- Conditions: same repository, warm-up run, best of 3 per config; `PACK` benchmark is simulated (copies/validates/deletes `.tmp`, does not alter source); INDEX runs rebuild indices each iteration. These caveats are stated in `Benchmark.java`/docs.
- **Measurement anomaly:** one earlier benchmark invocation (`--repeticiones 2`) recorded an isolated outlier at 4 threads (INDEX 3,082 ms, PACK 1,480 ms) likely due to external system load/leftover idle server; it was discarded by re-running `--repeticiones 3` on the final build. The committed `benchmark.csv` contains only the clean rerun. This is transparently noted; timings are sensitive to machine load/antivirus/disk cache.
- **Interpretation:** INDEX scales best at 4 physical cores (1.57×); 8 logical cores contend for one SSD and hyper-threading (regression to 1.40×). PACK is mostly I/O copy and reaches 1.23× at 8 threads. Amdahl/I/O bound explanation in `INFORME_FINAL.md` §8.3 is consistent with data.

### 5.3 Independent audit runs (sandbox, isolated, not committed)

| Test | Dataset | Result |
|---|---|---|
| E2E (motor) `e2e --archivos 5 --mb 8 --clientes 6 --consultas 40 --hilos 4` | 5×8 MiB; 343,209 initial → 310,425 active after purge+PACK; 40.0 → 36.2 MiB | **PASS**; INDEX serial 765 ms vs parallel 445 ms (**1.72×**, 5 segments); logical digest identical; 32,784 records marked; 240/240 server responses, 0 errors; verifier 0 errors; metadata corrupted & recovered |
| UI E2E `node herramientas/e2e_web.mjs` | 3×4 MiB fresh repo; final 94,866 active; 5/5 indices | **PASS**, 34 OK / 0 FAIL, 0 console errors, 0 external requests |
| Benchmark sandbox `--hilos 1,2,4 --repeticiones 2` | 5 files, 36.2 MiB, 310,425 records | INDEX 253→215→212 ms (1.18×/1.19×); PACK 78→59→59 ms (1.32×/1.32×) — small dataset, overhead-limited |
| E2E existing artifact | 5×16 MiB; 683,845 initial → 618,261 active; 80.0→72.3 MiB | **PASS**; serial 980 ms vs parallel 675 ms (**1.45×**); 960/960 responses 0 errors; verifier 0 errors; SHA-256 matches `EVIDENCIAS.md` |

### 5.4 Memory and other measurements

- Not measured: peak heap/RSS, GC pauses, per-thread CPU/disk utilization, cold-cache performance, 20 GB volume, remote-cloud performance in this revision.
- Code-level memory bounds: `Indexador` phase 1 allocates per task `5 keys×CAP_RUN×8B` (10.5 MB) + locs (2.1 MB) + 4 sort/temp arrays (8.4 MB) ≈ **21 MB/task**; up to `hilos` tasks concurrently (≈336 MB at 16 threads) plus JVM overhead. `LectorSecuencial`/`EscritorBloques` use 1 MiB buffers. Phase-2 merge buffer ≤64 KiB per run with total cap ~32 MB per task (may degrade to 4096 B/run for very large k). These are design-level bounds, not measured peak RSS.
- `/api/monitoreo` reported Max heap ~2,994 MB on the 11.7 GB host; JVM thread count ~25 during UI E2E. These are runtime JVM snapshots, not peak memory used by an operation.

---

## 6. Critical defects

No **CRITICAL** defect (one that breaks core requirements in normal operation or demonstrably loses data) was confirmed. The following defects were found:

### HIGH

**H1 — Remote/cloud Phase 8 not delivered for the audited revision (conditional on requirement)**
- **Affected modules:** deployment (`Dockerfile`, `deploy/*`, `docs/DESPLIEGUE.md`), `ROADMAP.md` Fase 8, `SPECS.md` RF-10.
- **Evidence:** `ROADMAP.md` 8.1/8.3/8.4/8.5/8.6 unchecked; `docs/INFORME_FINAL.md` §10 says no remote execution; no `resultados/cloud/*` in this repo; Docker daemon unavailable; systemd unit untested. Sibling repo `aquadata-lsdfms` branch `rimac-cloud` has Azure evidence and live `/health` HTTP 200, but is a divergent implementation (different engine format/UI) not merged into `ab69c7e`.
- **Impact:** if the professor requires cloud execution, this revision has no evidence of remote execution; also, without token/auth (M4), current build is unsafe to expose publicly from a VM.
- **Recommended correction:** confirm whether cloud is required and which topology; if yes, add authentication + host restriction, validate Docker/systemd deployment, deploy to the agreed VM, run INDEX/PACK/E2E/benchmark remotely, and store host/provider evidence in `resultados/cloud/`. Alternatively, formally integrate and validate the sibling `rimac-cloud` branch if the team adopts it as the deliverable.

**H2 — Reference volume 20 GB not demonstrated; file-descriptor scalability risk in INDEX merge**
- **Affected modules:** `Indexador.fusionarParticion` (`LectorRun[] lectores = new LectorRun[k]` lines 392–400; `CAP_RUN=1<<18` line 37), `Eliminador.eliminarPorEstacion` (`buscarTodos`, line 150).
- **Evidence:** static analysis: one `RandomAccessFile` opened per run during k-way merge. Estimated runs for ~20 GB at observed average 123.3 B/record: ~170M records → ~650 runs with current `CAP_RUN`, each partition task opening all runs of its field; 8 worker threads × ~650 descriptors can exceed Linux default soft `ulimit -n 1024`. Only datasets up to 320 MiB generated / 289 MiB processed were tested (2.7 M records; ~10–11 runs per field, logs show "fusion de 10 runs"). Also temporary runs require roughly 80 B/record (~13+ GB for 20 GB) plus final indices (~13+ GB), unverified on disk.
- **Impact:** large-scale run may fail with "Too many open files" or exhaust temp disk; the project's 20 GB reference target is unproven.
- **Recommended correction:** bound simultaneous open readers (e.g., hierarchical/multi-pass merge or open/close with small reader pool), make `CAP_RUN`/partition/segment parameters adaptive, stream `eliminarPorEstacion`, and run a larger-scale test if 20 GB is confirmed required; until then document measured limit (289–320 MiB, 2.7 M records) clearly.

### MEDIUM

**M1 — `INDEX()` produces zero index partitions when there are zero active records (reproduced)**
- **Affected module:** `Indexador.planificarFusion` boundary dedup (lines 296–311) / publish loop (137–139).
- **Evidence (independent test in sandbox):** generated 1×1 MiB repo (`8,306` records), ran `purgar --antes 2040-01-01` (8,306 marked), `pack` → 1 file of 64 bytes/0 records; `INDEX` logged `0 registros activos -> 0 runs`, exited 0, but **no `.idx` files were created**; subsequent `verificar` failed: `ERROR: Fallo una tarea de verif: java.io.IOException: No existe el indice por id. Ejecute 'index'.` (exit 1). Root cause: with `k=0`, `limBruto[0]` and `limBruto[particiones]` are equal zero-length rows, dedup skips the final row, `limites.size()-1 = 0` tasks created.
- **Impact:** repository with all records deleted/packed cannot build indices; `PACK` reports success while queries/verifier fail; data itself is intact.
- **Recommended correction:** ensure at least one partition row is always present (e.g., if `limites.size()==1` add final boundary row; or special-case `k==0` to emit one empty partition per field); add E2E scenario for all-records-purged repository.

**M2 — Concurrency isolation gaps: cross-process writers and reader during index publication**
- **Affected modules:** `Compactador` (journal existence check at start lines 50–51, then Phase A writes `.tmp` at 151/166), `Indexador` publication (delete old index files then move new ones lines 137–139), `OperacionManager` (lock only in-process lines 97–98), `ServicioConsultas`/`Indice.abrir`.
- **Evidence:** code review. (a) Two independent CLI processes can start `pack` simultaneously: both pass journal check before journal exists, both write the same `FXXXX.dat.tmp` paths concurrently → possible corrupted temp files / undefined outcome. Similarly simultaneous `index`/`purgar` CLI processes have no lock. (b) While `INDEX` publishes, a concurrent GET/query thread can call `Indice.abrir` between deleting old partitions and moving all new partitions; `Metadata.particionesIndice` counts only contiguous existing files and `Indice.abrir` accepts the partial set (generation already matches new index headers), which can produce incomplete results silently. Not reproduced under load, but the interleaving is possible; API serializes mutating operations but not reads.
- **Impact:** risk of data/index corruption or wrong query results if multiple processes or concurrent readers during INDEX/PACK are used. Normal single-process demo with API operations (mutations serialized) is unaffected.
- **Recommended correction:** add an inter-process lock file with `FileLock` around mutating operations; publish indices atomically (e.g., build into generation-tagged directory/file prefix and switch an atomically written manifest pointer, or move new files into a staging dir then swap pointer) and/or make readers retry on transient inconsistency; document single-writer requirement.

**M3 — Concurrent query server (`ServidorConsultas`) fails after logical purge before PACK (reproduced)**
- **Affected module:** `ServidorConsultas.servir` (returns index postings incl. tombstones; lines 166–177) and `comprobar` (rejects `marca!=ACTIVO`, lines 346–347).
- **Evidence (independent test in sandbox):** 2×2 MiB repo, `index`, `purgar --parametro 7` (3,345 marked), then `servidor --clientes 4 --consultas 30 --hilos 4` → errors such as `cliente 4 estacion=101 apunta a un registro eliminado`, `cliente 3 fecha=1743933604000 apunta a un registro eliminado`, `RESULTADO PARCIAL: CON ERRORES`, exit 2. Same server after `PACK` in E2E passes 960/960 with 0 errors. UI/API queries filter tombstones (`ServicioConsultas` reads record mark and skips eliminated, reports `omitidosEliminados`).
- **Impact:** inconsistent read semantics across access paths; concurrency demo fails if run in the natural state after deletion but before compaction; must run only after PACK (documented in E2E but not enforced/clear in CLI).
- **Recommended correction:** filter active records in `ServidorConsultas` (read mark and skip deleted, tracking total active) or restrict/validate that indices are tombstone-free (post-PACK) with a clear error; align CLI/API/UI semantics.

**M4 — No authentication/authorization or TLS on destructive HTTP operations**
- **Affected modules:** `ServidorWeb.postOperacion` (lines 185–226) accepts destructive POSTs (`generar`, `purgar`, `pack`, `benchmark`) with only JSON `"confirmar": true`; `--host 0.0.0.0` supported, Dockerfile binds `0.0.0.0`; no `AQUADATA_TOKEN`/Host-check in this revision.
- **Evidence:** code inspection; `docs/DESPLIEGUE.md` itself warns to use private network/VPN/proxy; sibling branch added token/Host checks (`rimac-cloud` commits `d878b6b`, `18a7cc2`), confirming this gap.
- **Impact:** unsafe for public/cloud deployment; any network client could delete/compact/regenerate data. Local default (`127.0.0.1`) is acceptable for local demo.
- **Recommended correction:** require a token header configured via environment for non-loopback bind, reject non-local Host headers when unauthenticated (DNS rebinding protection), or document mandatory reverse proxy/VPN; add TLS at proxy; add API tests for 401/403 and 400 missing confirm.

**M5 — "Parametrizable record structure" project decision only partially implemented**
- **Affected modules:** `Formato.java` fixed offsets/version/field list (`OFF_CARGA=38`, `CAMPOS`, etc.), `Dominio.java` static `PARAMETROS`/`CUENCAS` arrays, `Metadata.ESQUEMA`, `Main.java` CLI options.
- **Evidence:** code inspection; CLI only configures file count, MB per file, seed, threads (`--archivos`, `--mb`, `--semilla`, `--hilos`), not record types/fields/parameters/thresholds.
- **Impact:** `SPECS.md` §5 and ROADMAP 1.3 ("Definir el modelo parametrizable…") and RF-03 are only met at documentation/design level; if the professor expects runtime-configurable schema, gap.
- **Recommended correction:** clarify requirement; if needed, externalize schema/parameter catalog to a config file loaded at generate/index/query time with validation and migration path; otherwise explicitly mark as fixed v2 schema design and adjust roadmap claim.

### LOW

**L1 — `Verificador` record sampling misses small files with default `paso`**
- `Verificador.java` line 74: `if (activos % pasoFinal != 0) continue;`. If a file has fewer active records than `pasoFinal` (default 2000 from CLI/UI), zero per-record samples are taken from that file. Index→data direction still samples up to 400 entries per field and entry counts are compared, so gross corruption is still caught; however per-record presence in all 5 indices may be unsampled for small repositories. Correction: use a per-file sample counter (`cada cuantos`) or `Math.min(pasoFinal, max(1, activos/paso))`-style adaptive step; E2E already computes adaptive step for the main test.

**L2 — Deployment files unverified in this environment**
- `Dockerfile` build not run (Docker daemon not running); `deploy/aquadata.service` uses `${AQUADATA_DIR}`/`${AQUADATA_RESULTADOS}` in `ReadWritePaths=` which should be validated under systemd; `deploy/docker-compose.yml` untested. `docs/DESPLIEGUE.md` honestly states Docker build was not verified. Correction: validate Docker build/run and systemd unit in a Linux VM before presentation; capture logs.

**L3 — Style/robustness deviations from `CODESTYLE.md`**
- `CODESTYLE.md` §1/§3 requires English identifiers/comments for new code, but new classes/methods/fields/comments are mostly Spanish (e.g., `Dominio`, `MotorOperaciones`, `OperacionManager`, `Recuperador`, `ServicioConsultas`, `Registro`); inherited baseline was Spanish, so this is a consistency deviation for newly introduced code. No formatter is configured in the repo; compile is clean.
- Silent/over-broad exception handling: `ServicioConsultas.catalogoOrNull`/`estacionesJson`/`artefactosJson` catch `IOException` and return empty/null; `ServidorWeb.enviarJson` catches `IOException` around response write; `ServicioConsultas` line 490 etc. This can mask storage errors as empty data (`/api/estado` may report `existe=false` on an I/O error). Correction: log errors and return explicit 500 where appropriate.

**L4 — Generated timestamps extend into the future (2038)**
- Independent scan of `datos`: timestamps range 2025-03-01 13:00 UTC → **2038-04-05 01:00 UTC**. Cause `Generador` advances each station visit clock by 1–8 hours (`st.reloj += (1 + rnd.nextInt(8)) * 3600_000L`, line 130) for tens of thousands of visits per file (up to ~25k visits/station). Domain realism/credibility issue for a monitoring log; queries by recent date show future-dated synthetic data. Correction: map each campaign visit to a realistic bounded period (e.g., scale intervals or wrap/regenerate per campaign window starting 2025 and ending before/at current date) and regenerate evidence/tests (tests are relative to sample timestamps so should adapt).

**L5 — `Eliminador.eliminarPorEstacion` loads all postings into memory**
- `Indice.buscarTodos` builds a `ListaLong` of every posting for the station; with ~154M records / 12 stations at 20 GB, ~13M long locations (~104 MB) per call, unbounded relative to available heap on small VMs. Correction: stream postings in batches while marking; include under H2 remediation.

**L6 — UI/frontend maintainability and untested responsive/a11y behavior**
- `web/js/views.js` ~165 KB and `web/css/estilos.css` ~77 KB monolithic; no build/lint configured. Visual desktop screenshots and functional E2E pass; mobile nav/responsive code exists but no independent mobile viewport run or accessibility audit was performed during this audit (subagent earlier reported mock mobile checks; not re-verified here). Correction: optional split/lint, run E2E at mobile viewport and axe/Lighthouse-type checks.

---

## 7. Missing requirements

For the **written LSDFMS assignment** (A1–A15) and available course materials, no core functional requirement is missing after independent verification. The following items remain to close the project according to its own scope/roadmap and to remove identified risks:

1. **Remote/cloud execution (ROADMAP Phase 8, SPECS RF-10, pending professor confirmation):** deploy the audited codebase to the agreed remote environment (or formally integrate the sibling `rimac-cloud` branch's Azure deployment), add authentication/host restrictions before public exposure, and record reproducible remote evidence (host/provider, E2E, benchmark, logs/checksums) in this repository.
2. **Cloud topology decision:** obtain professor confirmation of single VM vs multi-node; implement multi-node protocol only if required.
3. **20 GB scale validation (only if confirmed as a requirement/target):** run larger-scale test; first fix bounded-open-file k-way merge and unbounded station posting load; verify temp-disk capacity and document real limits. Until then, the 20 GB figure is a design reference, not a demonstrated result.
4. **Record structure parametrization (project decision):** if runtime-configurable schema/fields are expected, implement schema configuration; otherwise document explicitly that v2 schema is fixed and only dataset parameters are configurable.
5. **Data authenticity confirmation:** confirm whether synthetic calibrated measurements + referential station catalog are acceptable for the "real case" requirement, or whether official ANA/OEFA/SEDAPAL data must be ingested.
6. **Defect remediation before a production/cloud demo:** M1 (empty-repo INDEX), M2 (lock/atomic index publish), M3 (server tombstones), M4 (auth) — not required for the happy-path academic demo but required for robustness/safe remote operation.

Not missing/not required: MPI/multi-process distributed memory, GPU/CUDA, QR/matrix exercises, unsupervised learning assignment, 8-process exam DAG, cluster network-share example — these are separate course topics/exercises with no evidence they are LSDFMS project requirements.

---

## 8. Questions requiring professor confirmation

1. **Cloud requirement and topology:** Is cloud execution required for the LSDFMS project? If yes, is **one cloud VM running multiple threads** (Option A) sufficient, or are **multiple cloud nodes with distributed processing/message passing** (Option B) required? What evidence is expected (provider console, SSH host details, remote E2E output, public endpoint)?
2. **20 GB volume:** Is 20 GB a minimum requirement for the final delivery or only an example/reference size? If a minimum, what exact volume/records and evidence are expected, and is a synthetic generator acceptable to reach it?
3. **Index structure:** Is a persistent **sorted reference file partitioned by key with binary search in disk** (O(log n), implemented here) acceptable, or is a specific structure required (e.g., B-tree, per-file index files per component `Fk` vs repository-wide key partitions)? The assignment says "estructura de índices" without fixing an algorithm.
4. **Record structure parametrization:** The written assignment requires variable-length records and fields; the project decision mentions "estructura de registro: parametrizable". Is a fixed documented v2 schema (3 variable-length record types, UTF-8 variable strings) with configurable dataset size/seed enough, or must fields/types be configurable at runtime (e.g., via schema file)?
5. **Data source:** Is calibrated synthetic data based on a curated referential Rímac station catalog acceptable as "real case" data, or must official measured data (ANA, OEFA, SEDAPAL, etc.) be used? (The OEFA open dataset explored did not include Rímac stations.)
6. **Synchronized queue server:** Is the concurrent query server with synchronized queue a mandatory part of the final project, or an optional exercise/demo? (It is implemented and verified post-PACK.)
7. **Deliverable format/date:** The assignment's 50% presentation date field is blank in the provided copy; what are the exact final delivery date, format, and whether a slide deck/demo script is expected?

---

## 9. Final acceptance checklist (before academic presentation)

- [ ] Confirm with professor the answers to §8 (especially cloud requirement/topology, 20 GB meaning, index structure, schema parametrization, data source).
- [ ] Decide cloud deliverable: either deploy and verify the audited revision securely (token/auth + proxy/VPN + successful remote E2E) or formally integrate/present sibling branch `rimac-cloud` and document that it is the cloud implementation.
- [ ] Fix M1 (empty-active-record INDEX) and add/execute an all-records-purged edge scenario if time permits.
- [ ] Fix or explicitly constrain M2 (single-writer operation, atomic index publish / lock file) for the demo environment.
- [ ] Run `ServidorConsultas` demo only after `PACK` (or fix tombstone filtering first) — current verified artifact is post-PACK.
- [ ] Do not expose `servidor-web --host 0.0.0.0` on a public network without token/auth/reverse proxy (M4).
- [ ] Decide/implement schema parametrization or document fixed v2 schema (M5).
- [ ] Validate `Dockerfile`/systemd unit on Linux/VM if cloud deployment will be shown (L2).
- [ ] If 20 GB is required, address FD-bounded merge and run a larger-scale test (H2); otherwise present measured 289–320 MiB / 2.7M records results honestly and cite the 20 GB limitation.
- [ ] Consider fixing generator timestamp window (future dates to 2038) and regenerating evidence if dates will be scrutinized (L4).
- [ ] Reproduce final E2E locally on presentation machine:
  - `compilar.bat` (or `javac --release 17 -encoding UTF-8 -d out src/lsdfms/*.java`)
  - `java -cp out lsdfms.Main e2e --dir datos_e2e --salida resultados\e2e_aquadata.txt --archivos 5 --mb 16 --clientes 8 --consultas 120 --hilos 8`
  - `node herramientas\e2e_web.mjs` (Node 22+, Chrome/Edge)
  - `java -cp out lsdfms.Main benchmark --dir datos --hilos 1,2,4,8 --repeticiones 3` (on suitable dataset)
  - Verify SHA-256 of artifacts against `docs/EVIDENCIAS.md` (checksums verified in this audit).
- [ ] Prepare live demo script: show `web.bat` → Procesamiento (Generar → INDEX with logs/thread names → Mediciones queries all fields → Purgar with confirmation → PACK with confirmation → Verificar → Monitoreo/Reportes); optionally show CLI `pack --fallo mid` + `recuperar` on a scratch copy.
- [ ] Rehearse explanation of: external sort two-phase parallel INDEX, per-file parallel PACK with journal/roll-forward, serial-vs-parallel equivalence digest, speedup/I/O Amdahl analysis, thread log evidence, and the limits disclosed in this audit.
- [ ] Note presentation environment encoding: PowerShell 5 console displayed UTF-8 docs with replacement/mojibake characters in this audit due codepage, not file corruption (API/JSON/files are UTF-8). Use UTF-8 terminal/browser.

---

## 10. Evidence inventory

### 10.1 Source materials inspected (professor / course)

| File | Location | Purpose / extracted evidence |
|---|---|---|
| `TRABAJO DE APLICACIÓN - Indexación y Compactación de Datos a Gran Escala.docx` | `drive-download-20261216T021135Z-1-001/` | Main assignment; text extracted: VISIÓN GENERAL, DEFINICIÓN DEL PROBLEMA, group modality, blank date |
| `NOTAS DE CLASE PROG_ CONCURRENTE PARALELA.docx` | same | Class notes: QR serial/parallel example, task dependency example, functions (946 paragraphs, 25,584 chars extracted) |
| `SILABO 2026-2 P2018y2023-C08-20W0805-PROGRAMACION CONCURRENTE Y PARALELA (1).docx` | same | Syllabus: units I–IV, topics (tasks, dependencies, memory models, Pthreads, OpenMP, load balancing, evaluation, GitHub repo `FISI-SM/parallelProgramming-repo`) |
| `EP - PCP.docx` | same | Separate exam 15/10/2026: task-oriented 8-process dependency exercise + data-oriented multi-node load balancing exercise (not LSDFMS requirements) |
| `TRABAJO DE APLICACION 1.docx` | same | Separate unsupervised learning assignment 17/09/2026 with its own restrictions (not LSDFMS requirements) |
| `Create_RAF.java`, `Demo_RAF2.java`, `DataIndex.java`, `SynchronizedQueue.java`, `ClusterComputing_1.java`, `MultiThreading_UbiGeo_1/2/3.java`, `SO_Tools.java`, `PP_Library.java`, `Global.java`, `Demo_OPENMP.cpp`, `Demo_PCP1.java`, `Copia de Proceso_ArchivoDirecto.java`, data files `UbiGeo.txt`, `CCPP.txt`, `Configuracion.txt`, `PPCCPP.DAT`, `DATA.TXT` | same | Read/method inventories; classified reused/adapted/not integrated in §2.3–2.4 |
| `indicaciones_profesor_proyecto_actualizado.md` | repo root | Professor class-transcript summary; cited for requirements interpretation (§§1–18) |
| `TRABAJO DE APLICACIÓN…md`, `DataIndex.java` | repo root | Course reference duplicates; git-ignored, preserved |

### 10.2 Project documentation inspected

`aquadata_adaptation_docs/SPECS.md`, `README.md`, `CODESTYLE.md`, `ROADMAP.md`; root `README.md`; `proyecto-simulador/README.md`; `proyecto-simulador/docs/`: `AUDITORIA_INICIAL.md`, `MODELO_DATOS.md`, `CONTRATO_API.md`, `DESPLIEGUE.md`, `EVIDENCIAS.md` (checksums), `INFORME_FINAL.md`, `INFORME_AVANCE.md` (legacy v1 report); `web/README.md`.

### 10.3 Existing artifacts inspected/verified (SHA-256 recomputed 2026-12-16)

| Artifact | Size (bytes) | SHA-256 / result |
|---|---|---|
| `resultados/e2e_aquadata.txt` | 5,898 | `59acc1c7651701840084868160f2e8af66de04ed9e9ab8d83c0400700b0ad09c`; **PASS**; 5×16 MiB, 683,845 records; serial 980 ms vs parallel 675 ms (1.45×); 960/960 server responses 0 errors; verifier 0 errors |
| `resultados/e2e_web.txt` | 6,039 | `03a4632180e529b2e339436663f514a4dcfefe00d64225f1acc477b187b20b82`; **PASS**; 34 OK / 0 FAIL |
| `resultados/benchmark.csv` | 289 | `0c6de897bf46179ac19a7af3bdf5aa7956b9a02d2481115f506fd695ad925ea6`; table §5.2 |
| `resultados/historial.jsonl` | 10,139 | `a17e334400280056f1594e472340f9d088ad9939567da4e15fdfa952b971288f`; 25 real operation records |
| `resultados/legacy_v1/baseline_e2e_inicial.txt` | 3,027 | `801028b8111f3b421cddb6201b432989e70952a0c7da316a5bb4bd1e3c00b28c`; baseline v1 PASS |
| `resultados/capturas/*.png` (9 images) | 176–445 KB each | SHA-256 listed in `docs/EVIDENCIAS.md`; desktop polished screenshots of final repo (Inicio, Mediciones, Puntos, Archivos, Índices, Procesamiento, Monitoreo, Reportes, Configuración) |
| `resultados/ui_e2e_*.png` (13 images) | varies | UI E2E screenshots generated by `e2e_web.mjs` (empty/confirm/query/pack etc.) |
| `proyecto-simulador/datos/` (ignored generated repository, present) | ~303 MB data + ~197 MB indices | Read-only scan: 5 files, 2,457,788 records, 0 eliminated, 5 index families (8/8/8/8/3 partitions, 2,457,788 entries each); metadata gen 5; `verificar` 0 errors |
| `docs/EVIDENCIAS.md` | 6,370 | Declared checksums match recomputed hashes above |

### 10.4 Independent audit executions (sandbox / read-only; not committed, evidence in this report)

- `javac --release 17 -encoding UTF-8 -d out src\lsdfms\*.java` in `%TEMP%\audit_sandbox`: **exit 0**.
- `java -cp out lsdfms.Main e2e --dir datos_e2e --salida resultados/e2e_aquadata.txt --archivos 5 --mb 8 --clientes 6 --consultas 40 --hilos 4`: **PASS**, 343,209 → 310,425 records, 32,784 marked, 40.0 → 36.2 MiB, serial 765 ms vs parallel 445 ms (1.72×), digest identical, 240/240 responses 0 errors, metadata recovery pass.
- `node herramientas/e2e_web.mjs --puerto 8129 --cdp-puerto 9345` in sandbox: **PASS**, 34 OK / 0 FAIL, 0 console errors, 0 external requests; final 3 files, 94,866 active records, 5/5 indices.
- `java -cp out lsdfms.Main benchmark --dir datos_e2e --hilos 1,2,4 --repeticiones 2` in sandbox: INDEX 253/215/212 ms (1.18×/1.19×), PACK 78/59/59 ms (1.32×/1.32×) on 36.2 MiB / 310,425 records.
- Read-only persisted-data verification: `meta` + `verificar --hilos 8` on `proyecto-simulador/datos` (with `--resultados` pointing to temp dir): `VERIFICAR: CORRECTO`, 1,226 samples × 5 fields = 6,130 refs, 2,005 index entries, 0 errors, 1,929 ms; 0 repo files modified.
- Python binary scan of `proyecto-simulador/datos/F001..F005.dat`: results summarized in §4.1 (2,457,788 records; types; lengths; timestamps 2025-03-01→2038-04-05; params; basins; no corruption/trailing bytes).
- Edge cases in sandbox:
  - Missing indices (`edge_noindex`): CLI `buscar` → `ERROR: No existe el indice por id. Ejecute 'index'.` exit 1; `verificar` → error exit 1; HTTP `/api/consultas?campo=id&clave=10000000008` → **HTTP 409**.
  - Truncated `F003.dat` (`edge_bad`): `verificar` → `ERROR: Fallo una tarea de verif: java.io.IOException: Registro truncado en offset 7631865` exit 1; `pack` → `ERROR: Fallo una tarea de pack: java.io.IOException: Archivo truncado: F003.dat (finDatos 7632457 > tamano 7631957)` exit 1; no journal; F001 SHA-256 unchanged; `recuperar` cleaned 3 tmp files, exit 0.
  - Corrupted `metadata.cat` (`edge_meta`): CLI `recuperar` → catalog reconstructed, F001 SHA-256 unchanged, exit 0; `verificar` → `CORRECTO`, exit 0.
  - Invalid CLI args: `buscar --id abc` exit 1; `generar --mb 0` → `ERROR: mb debe ser >= 1` exit 1.
  - Empty active repository (`edge_empty`): generated 1×1 MiB (8,306 records), purged all (`--antes 2040-01-01`), `pack` → 1 file 64 bytes, then `index` reported `0 registros activos -> 0 runs`, exit 0, **but no `.idx` files created**; `verificar` failed `No existe el indice por id` (exit 1) — defect M1.
  - Server after purge-before-PACK (`edge_server`): 2×2 MiB, index, purge Plomo (3,345 marked), server 4 clients ×30 queries ×4 threads → 10 error lines `apunta a un registro eliminado`, `RESULTADO PARCIAL: CON ERRORES`, exit 2 — defect M3.
- Cloud / sibling repo: read-only HTTP `GET http://4.155.211.134:8080/health` → **HTTP 200** `{"ok":true,"aplicacion":"AquaData LSDFMS",...}` (sibling `rimac-cloud` deployment); audit did not deploy anything and did not access sibling SSH/credentials. Google Drive URL → sign-in page (not accessible).

---

## Final answers

**QUESTION 1 — IS THE PROJECT FINISHED?**

**PARTIALLY.** The core academic LSDFMS project is implemented, integrated, and independently verified: `INDEX()` (parallel external sort over 5 persistent indices), `PACK()` (parallel, journaled, recoverable, physically removes marked records), metadata persistence/recovery, explicit parallel engine, concurrent query server, CLI, HTTP API, 9-module web UI with real data, and repeatable E2E artifacts (E2E motor PASS, UI E2E 34/34 PASS, benchmark real). Fases 0–7 and 9 of `ROADMAP.md` are effectively complete. However, the project is **not fully finished** against its own `ROADMAP.md`/`SPECS.md`: Phase 8 remote/cloud execution is not performed for revision `ab69c7e` (6 unchecked roadmap items including cloud topology decision), the 20 GB reference volume is unverified with a concrete file-descriptor scalability risk in the k-way merge, and independent audit found real defects (empty-repository INDEX produces no indices; ServidorConsultas fails after logical purge before PACK; cross-process/read-publish concurrency gaps; no HTTP auth for remote exposure; schema parametrization only partial). The sibling repo branch `rimac-cloud` contains separate Azure cloud evidence, but it is a divergent implementation not merged into this revision.

**QUESTION 2 — DOES THE PROJECT COMPLY WITH THE PROFESSOR'S REQUIREMENTS?**

**YES — for the confirmed documented requirements** of the main written assignment and available course materials. All 15 LSDFMS requirements from `TRABAJO DE APLICACIÓN - Indexación y Compactación de Datos a Gran Escala.docx` are implemented and verified: multi-component `F1..Fn` direct-access repository, variable-length records and fields, metadata repository, five ordered index reference structures, genuine `INDEX()` and `PACK()` (physical removal), parallel optimization with explicit threads/synchronization and measured speedups/equivalence, and a real-case application. Course concepts (explicit threads, task creation/termination, phase dependencies, mutual exclusion, producer-consumer queues, data/task decomposition, performance measurement, equivalence) are demonstrated; professor examples were appropriately reused/adapted/reimplemented; separate exercises (`EP - PCP.docx`, `TRABAJO DE APLICACION 1.docx`, QR/matrix labs) are correctly not treated as LSDFMS requirements. **Caveats requiring professor confirmation:** cloud execution/topology, whether 20 GB is a minimum requirement, expected index structure, runtime schema parametrization, official vs representative-synthetic data, and optional synchronized-queue scope are not established by the available written/course materials. If the professor's additional oral instruction requires cloud/multi-node or official-scale data, compliance becomes **PARTIAL** until those items are closed.

### Prioritized list of remaining work

**Priority 0 (confirmation/blocking decisions)**
1. Ask professor the §8 questions and record the answers (especially cloud requirement/topology and 20 GB meaning).
2. If cloud is required: integrate or deploy securely and record remote evidence in this repo (token/auth + host restriction, VM/Docker verification, remote E2E/benchmark/checksums) — or formally adopt/integrate sibling `rimac-cloud` branch as the cloud deliverable.

**Priority 1 (high, scale/correctness)**
3. Fix H2 scalability before any 20 GB claim: bound simultaneous open readers in the k-way merge (multi-pass/hierarchical merge or reader pool), stream `eliminarPorEstacion` postings, estimate/verify temp disk; run a larger-scale test if 20 GB is required.
4. Fix M1 (empty-active-record INDEX boundary: always emit at least one empty partition; add edge test).
5. Fix M2 (inter-process lock; atomic index publication/reader isolation); document single-writer constraint in the meantime.
6. Fix M3 (filter active records in `ServidorConsultas` or enforce/check post-PACK state with a clear message).
7. Fix M4 (token/Host checks or mandatory reverse proxy/VPN) before any non-loopback exposure.

**Priority 2 (project-decision/quality)**
8. Clarify/implement schema parametrization (M5) or document fixed v2 schema and align `ROADMAP.md`.
9. Validate `Dockerfile`/systemd/compose in Linux/VM (L2); capture build/run evidence.
10. Address generator future timestamps (L4) if data will be scrutinized; regenerate artifacts only after code changes.
11. Fix verifier small-file sampling (L1) and swallowed exceptions/style deviations (L3); run mobile/a11y check (L6).
12. Update README/INFORME/ROADMAP with audit findings and final decision; regenerate final E2E/benchmark artifacts and checksums after any fixes.
