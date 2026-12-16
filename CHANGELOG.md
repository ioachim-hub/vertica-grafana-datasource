# Changelog

## 3.2.11 (2026-12-16)

- Based on upstream Vertica datasource `v3.2.1`.
- Upgrade `google.golang.org/grpc` to v1.85.1 (memory kept by rejected RPCs).
- Upgrade the OpenTelemetry modules to v1.48.0, `jaegerremote` to v0.39.0 (memory exhaustion from oversized sampling responses) and `otelhttptrace` to v0.73.0 (sensitive response headers in spans).

## 3.2.10 (2026-12-16)

- Based on upstream Vertica datasource `v3.2.1`.
- Upgrade the bundled `semver` to fix CVE-2026-137201 (quadratic CPU when parsing version ranges). The plugin only compares Grafana's own version, so it was not exposed. `semver` is now a declared dependency instead of one picked up from build tools.

## 3.2.9 (2026-12-09)

- Based on upstream Vertica datasource `v3.2.1`.
- Build with Go 1.26.12 to fix CVE-2026-97053 (HTTPS proxy HTTP/2 connection pooling), CVE-2026-97047 (quadratic HTTP/2 trailer CPU) and CVE-2026-97044 (IDNA Punycode CPU) in `net/http`.
- Upgrade `golang.org/x/net` to v0.64.0 for the matching `idna` and `http2` trailer fixes.

## 3.2.8 (2026-11-17)

- Based on upstream Vertica datasource `v3.2.1`.
- Build with Go 1.26.11 to fix CVE-2026-97054 (GO-2026-6859), an HTTP/1 server crash from a `net/http` MaxBytesReader header race.

## 3.2.7 (2026-11-10)

- Based on upstream Vertica datasource `v3.2.1`.
- Build with Go 1.26.10 to fix CVE-2026-111943 in system root certificate handling.
- Upgrade `golang.org/x/net` to v0.62.0 to fix CVE-2026-97045 and CVE-2026-78661 in the HTML parser.
- Upgrade `github.com/klauspost/compress` to v1.20.2 to fix GO-2026-6865.

## 3.2.6 (2026-10-13)

- Based on upstream Vertica datasource `v3.2.1`.
- Fix query decoding failing with `cannot unmarshal number into Go struct field queryModel.datasourceId of type string` by dropping the unused `datasourceId` field (Grafana sends it as a number).
- Bump `grafana-plugin-sdk-go` to v0.297.0, `google.golang.org/grpc` to v1.84.0 and refresh related Go dependencies.

## 3.2.5 (2026-10-12)

- Based on upstream Vertica datasource `v3.2.1`.
- Build with Go 1.26.9 to include the October 8 standard library and toolchain security fixes.
- Upgrade `golang.org/x/net` to v0.60.0 to fix the reported HTTP/2 flow-control, SETTINGS, response-header, trailer, and HPACK vulnerabilities.

## 3.2.4 (2026-10-07)

- Based on upstream Vertica datasource `v3.2.1`.
- Built with Go 1.26.8 to fix standard library vulnerabilities GO-2026-6090 and GO-2026-5972.
- Bumped `google.golang.org/grpc` to v1.83.2 (GO-2026-6443, GO-2026-6348) and OpenTelemetry to v1.47.0 (GO-2026-6505).
- Bumped `grafana-plugin-sdk-go` to v0.296.5 and refreshed other Go dependencies.

## 3.2.3 (2026-07-30)

- Based on upstream Vertica datasource `v3.2.1`.
- Rejected restored datasource credentials containing invalid UTF-8 before building connection strings.
- Sanitized backend errors and health messages before Grafana protobuf serialization.
- Encoded binary query results as hexadecimal and repaired malformed textual results.

## 3.2.2 (2026-07-30)

- Based on upstream Vertica datasource `v3.2.1`.
- Fixed reachable Go vulnerabilities.
- Refreshed vulnerable frontend production dependencies.
- Updated supported GitHub Actions and aligned tool versions.
- Added reproducible unsigned Linux AMD64 release packaging.
