# Changelog

## 8.0.0 (2026-11-13)

FIDL checks without a deployment, the model as JSON, a public edition on GitHub, smaller DataCache servers, and a new error for elements without a size.

New:

* --check --fidl checks FIDL files without a deployment, each loaded on
  its own as a deployment loads it (SI-497).
* --emit-json writes the model of --fdepl and --fidl files as one JSON
  document, with the parsed @details ids and enumerator values; the
  macchiato[model] extra has its Pydantic models and the JSON Schema
  (SI-497).
* --emit-spec --gen=<generator> --output=<dir> writes the deployment
  specifications that generator reads, so they no longer have to be
  unpacked from the jar (SI-633).
* --semdiff loads each FIDL as a deployment loads it, so classpath:
  imports resolve (SI-497).
* Public edition: every release also builds a jar and wheel with only
  c-gen3 and py-gen3 and their two specifications (PlatformSpec,
  FPCGenSpec). Final releases of it are published on GitHub
  (SI-637, SI-623).

Validation:

* New error wire.size-missing: an array, String or ByteBuffer, or a named
  array type, without @details: size fails every run, --check without
  --gen included (SI-536).
* The legacy C naming rules warn about FIDL names that give a reserved C
  identifier (SI-649).

Flash size (SI-648):

* Legacy C and C Gen3 servers of an interface deployed with
  Gen_DataCache_Bindings answer every get_ and set_ through one shared
  handler and a table indexed by function id: about 79 KB less flash in
  the Gen2 OBC firmware and about 27 KB less in obc-ii-app. Per-method
  enabling and ArmAndFire work as before. Servers of other interfaces are
  unchanged.

Fixes:

* Generated legacy C passes the SonarQube C rules of the OBC I quality
  profile; the generated code behaves as before (SI-649).
* --emit-spec with --fidl or --release-tags exits with 2 instead of
  ignoring them.
* The GitHub mirror publishes the repackaged JRE wheels (.postN) and
  their licence notices (SI-623).

Generator changes:

* C Gen (4.0 -> 5.0), C Gen3 (4.0 -> 5.0): breaking, see Compatibility.
* MicroPython (0.15 -> 0.16).

Compatibility (breaking):

* Validation: a FIDL with an array, String or ByteBuffer without a size
  now fails --check and generation with exit 1; add @details: size.
  None of the 13 product FIDL repositories surveyed is affected; one
  field in aocs is (fp/svc_bringup.fidl:690).
* C Gen: handler typedefs take const ReqContext_t * and
  const RespContext_t *; a hand-written handler must declare its context
  const. The deprecated <iface>_getServerProtocolDescriptor() and
  <iface>_getClientProtocolDescriptor() are removed; use
  FP_<iface>ProtocolServerInfo and FP_<iface>ProtocolClientInfo. A
  DataCache server's ProtocolServer.h and ServerApp.c lose the
  per-method API.
* C Gen3: a DataCache server's serdes_server.h loses the handler table
  and the response functions, and its user file loses the per-method
  handlers. Older registration calls still compile; they enable their
  method. In obc-ii-app, delete the ten
  (void) &fp_data_cache_*_req_user_handler; lines in the #else branches
  of the registration section. Generation stops when a DataCache server
  method sets ServerUseExternalResponseBuffer = false or
  AutoServerResponseGenerationEnabled = false, which were ignored before.
* Options: --merge and --obc-version belong to the generators that use
  them; with another generator they are reported as unknown options and
  ignored (SI-637).

Licence and documentation:

* macchiato is licensed under MIT. The user guide covers c-gen3 and
  py-gen3, and installs from the release wheels (SI-623).

CI:

* The Maven jobs run on the Corretto 17 Debian image, which fixes a
  Brotli decoder vulnerability in the CI images (SI-624); the Windows
  jobs run in containers.

