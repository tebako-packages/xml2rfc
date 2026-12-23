# xml2rfc feedstock

Feedstock for **xml2rfc** — the IETF RFC/XML authoring renderer, packaged
as a tebako `kind: app` payload. The first python payload of the v2
ecosystem, and the hermetic answer for metanorma's ietf flavor path: no
host python needed anywhere.

**Status: live.** Releases (`3.34.0` and up) publish the per-triplet
payload images with `SHA256SUMS`, and this repo's `tpkg-registry.yaml`
serves resolution.

## Design decisions

1. **Per-triplet, never universal.** The closure carries lxml (C
   extension; manylinux/musllinux/macOS wheels) plus markupsafe/pyyaml
   optional C speedups — a universal image cannot serve that matrix.
2. **ABI-line runtime edge.** Every entrypoint's `runtime_requirement` is
   `engine: python, constraint: ~> 3.14.0, abi: <staging platform tag>` —
   spec 05 §5's native-extension law (wrong line = named error, never a
   segfault). The abi string flows VERBATIM from the runtime package's
   own `.abi` sidecar (e.g. `cpython-314-darwin.so` — suffix included,
   the factory is the single owner; tools/build fails named when the
   sidecar is absent/empty). Upstream's pure-language range
   (`requires_python >= 3.10`, classifiers covering 3.14) is documented
   in `Tebakofile`, not used as the edge constraint. The staging/exec
   line is python **3.14.7** — the one line every leg rides, so the ABI
   edge stays uniform across the matrix (the factory's windows-ucrt64
   runtime exists only on the 3.14 line; the source factory ships no
   3.13 windows-msys asset).
3. **pipstage build.** `tools/build` stages the pinned PyPI closure with
   `pip install --target` run by a tebako python runtime's OWN interpreter
   (dogfood) — never the runner's python, never the user's machine. The
   locked closure (`closure/<version>-<triplet>.txt`, hashes included) is
   generated per triplet (metanorma's gen_closure pattern). The imager is
   **`tfs mkimage`** (default limnifs — the format the runtime factory
   itself ships); tebako-pkg v2.2.0 is trailer surgery only, so the
   "press" step of the ruby feedstocks has no instance here.
4. **Release channel (the factory's shard model).** Staging + CI test
   legs consume the pinned tebako-runtime-python RELEASE —
   `tools/stage_runtime`'s release channel enumerates the pinned tag's
   per-package manifest shards (`gh release view --json assets`), fetches
   the assets each shard names (exe + env image + the windows `.dll`
   facet, each with its `.sha256` sidecar), verifies every staged byte
   three ways (sidecar ↔ staged bytes ↔ the shard's own digest fields +
   the filename identity), and derives the TRIMMED `manifest.json` +
   `SHA256SUMS.txt` consumer-side into a `file://` runtime MIRROR (spec
   05 §2's download-base shape) — a partial mirror never advertises bytes
   it does not carry. Resolution rides `TEBAKO_RUNTIME_MIRROR` + the
   config.yaml `runtimes:` pin (spec 04 §2's `kind: runtime` registry
   entries remain planned). The pin is `Tebakofile`'s `build.runtime`
   block (`channel: release` + `release:` tag). The `run-artifacts`
   channel remains selectable by env override for pre-publish factory
   proof builds ONLY — workflow run artifacts are NOT a durable registry
   (retention-days: 1) and no release line ever references them.
5. **Spec 32 spawn form.** The console script dispatches through the
   provider's own spec-17 dispatch (tebako v2.2.0, NORMATIVE) — no
   host-tier exe materialization, no POSIX-only shell shim. The in-image
   `/bin/xml2rfc` stub derives site-packages from its OWN location (the
   mount point is the dispatcher's choice), then installs the lxml VFS
   compat layer (deviation A below) before importing xml2rfc.
6. **Platforms = the factory's POSIX six + windows-ucrt.**
   x86_64/aarch64 × linux-gnu/linux-musl/macos, plus x86_64-windows-ucrt.
   The windows leg rides the factory's v0.2.1 materialize tier
   (`windows_boot: materialize` on the msys env image — the driver
   extracts the mounted+verified images into the exec cache and rewires
   the runtime root), so a windows payload boots on its own platform; the
   leg is the proof.
7. **Payload checks (spec 26).** `version` (exit 0) + `render-txt`
   (fixture mini.xml → mini.txt), carried in the manifest.

## Deviations (each with its owner and removal condition)

A. **lxml VFS compat layer (`templates/lib/python/site-packages/tebako_lxml_vfs.py`).**
   libxml2 ≥ 2.13 loads file-path sources through its fd-based input
   layer (`xmlIO.c xmlInputFromFd`), which `dup(2)`s the descriptor it
   was handed. libtfs-preload (tebako v2.2.0) interposes
   open/read/lseek/close but NOT `dup`, so a memfs fd (TEBAKO_FD_FLAG)
   fails `dup` with EBADF and every `lxml.etree.{parse,ElementTree,
   RelaxNG,XMLSchema}` of an in-image path died "Bad file descriptor"
   before any read (pinned by disassembly of the wheel's
   `xmlInputFromFd`: `dup` → -1 → `_xmlIOErr(errno)`; dyld's interpose
   log proves `read`/`open`/`fopen` WERE interposed in the dlopen'd
   wheel). The layer routes file-path loads through python's own
   (interposed) IO — parse/ElementTree get streams with base_url
   preserved; RelaxNG/XMLSchema grammars are materialized WITH their
   transitive `<include>`/`<externalRef>` closure to a host temp dir and
   compiled from there, because libxml2 resolves schema includes through
   its own global input callbacks (no lxml hook). Authored payload
   content, not an upstream patch. **Owner: the product —
   libtfs-preload needs a `dup`/`dup2` interpose + a tfs-engine fd clone
   (tebako repo). Remove this layer when the runtime line carrying that
   fix is the feedstock's floor.**

## The SBOM lane (the metanorma#168 feedstock template)

Every leg emits `xml2rfc-<version>-<asset-platform>.cdx.json`
(CycloneDX 1.6) into its dist artifact, and the publish job ships it
beside the payload with the same trust treatment as every other served
name. tebako#1124's standing rules bind: components carry **purl +
sha256**.

- **Generation (per leg, tools/build).** The pinned CLI's `sbom` verb
  (tebako#1120) in COMPLETE mode: `tebako sbom <image.tfs> --closure
  closure/<version>-<triplet>.txt --ecosystem pypi --triplet <triplet>`.
  All seven legs — including windows-ucrt — stage from a hashed wheel
  closure, so every leg has an input of record. Deterministic: the
  serial derives from the document's identity content and the timestamp
  reads `SOURCE_DATE_EPOCH` pinned at the feedstock commit (the product
  release's own `sbom_epoch` convention, spec 13 §5a); two runs on
  unchanged inputs are byte-identical. **Activation is the pin, never a
  workflow edit**: an older tools pin probes out and the step skips
  LOUDLY until the automated pin roll brings a release carrying the
  verb (the current v2.8.108 pin does).
- **The input of record is the hashed closure TEXT
  (`closure/<version>-<triplet>.txt`)** — the sha256-pinned wheel lock
  the leg itself stages from (the verb's grammar is `<artifact>
  <sha256>` / `<sha256> <artifact>` rows; the sha256sum spelling here
  parses directly). The ecosystem word is **pypi** (PEP 427 wheel
  names).
- **Signing (the offline GPG lane).** The publish job produces a
  detached `.cdx.json.asc` with the SAME CI signing subkey material
  `tebako publish --sign` consumes (`TEBAKO_CI_SIGNING_KEY`, the
  recipe's `signing.keyid`) — gpg is the detached-sign instrument for
  files the CLI does not itself sign. Declared-signing + absent secret
  fails closed before any upload; skip-if-current like the CLI's own
  uploads. The SBOM joins the SLSA L3 attestation subjects.
- **The registry sidecar.** Each platform entry gains the additive
  `sbom: {artifact, sha256}` pin, re-rendered from the release's OWN
  served digests by `tools/render_sbom_sidecars.rb` at every publish —
  the L3 mirror-by-value rule, because the CLI's registry upsert
  round-trips its serde model and drops unknown keys. Pre-SBOM readers
  ignore the key (the registry evolution law).
- **The smoke (report-only, never fails).** The publish job runs
  osv-scanner over every staged SBOM — tebako#1124's universal
  acceptance proof (parse OK / findings reported). osv-scanner is
  pinned in Tebakofile's `sbom:` block, sha256-verified at fetch and
  cross-checked against the release's own `osv-scanner_SHA256SUMS`.

## Layout (tebako-packages/index `templates/feedstock/` + conventions)

- `Tebakofile` — upstream pin, pipstage runtime block, native members,
  platforms, the tools sha256 pin block, the ci host/container pins.
- `manifests/payload.yaml` — the spec 03 manifest template (`@@…@@`
  filled by tools/build).
- `fixtures/check/render-txt/mini.xml` — the render check's document.
- `closure/` — generated locked closures per (version × triplet).
- `templates/` — the payload's own authored content: `bin/xml2rfc` (the
  spec-32 console stub) + `lib/python/site-packages/tebako_lxml_vfs.py`
  (deviation A).
- `tools/` — pins.rb (recipe → CI env/matrix/payload-args) /
  stage_runtime / gen_closure / build / boot_smoke.
- `.github/workflows/build-payload.yml` — plan (matrix from the recipe)
  → seven per-triplet legs (musl legs docker-run the digest-pinned
  tpkg-builder image per step; gnu legs host-native; macos + windows
  runner-native)
  → the release job (gated: owner dispatch with `publish: true` on a tag
  ref — NEVER automatic).
- `tpkg-registry.yaml` — this package's registry, published at the
  default-branch root per the conventions; filled at first release.
