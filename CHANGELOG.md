# Changelog

## 8.0.1 (2026-11-18)

Security fixes: the hosted API moves to Spring Boot 4.1, the jar takes the log4j 1.2 API from reload4j, and every build dependency has one fixed version.

Security:

* The jar takes the log4j 1.2 API from reload4j 1.2.26 instead of
  log4j 1.2.17, which is end of life with unfixed CVEs. The API and the
  logging output are unchanged (SI-718, SI-719, SI-720, SI-721).
* Hosted API (macchiato-web): Spring Boot 4.1.2, with Spring Framework
  7.0.10 and Tomcat 11.0.27, replaces Spring Boot 3.3.5, whose Spring
  Framework is end of life and whose Tomcat carries seven critical
  advisories. The HTTP contract is unchanged (SI-710, SI-712, SI-713,
  SI-714, SI-715, SI-716, SI-717, SI-722, SI-723, SI-724).
* Hosted API: the image's JVM runs with -XX:-UseBASE64Intrinsics, which
  closes Java4Shell (CVE-2026-114938) until a fixed Temurin 17 is
  released (SI-734). The bundled macchiato-jre runtime (Temurin
  17.0.20.1) is in the affected range, but the command line decodes no
  untrusted Base64; it moves to a fixed Temurin 17 when one is released.
* The unused 2021 sandbox prototype, which evaluated its input, is
  removed from the repository (SI-725, SI-726, SI-727, SI-728, SI-729).

Build:

* Every dependency, of the project and of the build plugins, has one
  fixed version, so the same commit always builds with the same
  dependencies. CI fails a build that resolves a version range (SI-730).
* A release whose runtime wheel is unchanged no longer fails because the
  Windows launchers carry their build time in their headers (SI-737).

Generator changes: none. No generator changed since 8.0.0, so generated
output is the same.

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
