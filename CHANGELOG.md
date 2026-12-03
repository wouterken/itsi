## [Unreleased]
- Allow Prism 2.x: the `itsi-server` gem now accepts `prism >= 1.4, < 3.0` (was `~> 1.4`), so Itsi can coexist in a bundle with Prism-2-only gems such as recent Solargraph releases instead of being backtracked to ancient Itsi versions.
- Fix the typed-endpoint handler source-extraction fallback, which counted zero required arguments because it compared `[kind, name]` pairs from `Proc#parameters` against `:req`.
- Drop the `ruby-lsp` dependency (server gem development dependency and the root `tools` group); current releases pin `prism < 2.0` and would hold the development bundle back to Prism 1.x. Editors can still install ruby-lsp outside the bundle.

## [0.2.27] - 2026-06-18
- Add `HTTP-01` ACME validation support alongside `TLS-ALPN-01`, including fallback-friendly deployments behind proxies and CDNs when an HTTP listener is reachable.
- Add runtime TLS domain registration APIs so Ruby code can enroll and remove ACME-managed domains without restarting Itsi.
- Expand ACME coverage with Pebble-backed end-to-end tests for direct issuance, HTTP fallback, and dynamic runtime issuance flows.
- Tighten scheduler compatibility around real Ruby fiber-scheduler hooks including DNS resolution, sleeps/timeouts, nested scheduling, and process waiting.
- Refresh release documentation for native gem packaging, ACME behavior, and local ACME testing.

## [0.2.26] - 2026-05-13
- Restore synchronized release source after the unsynchronized `0.2.24` / `0.2.25` pushes.
- Restore the multi-platform native gem packaging workflow so the next release can ship prebuilt binaries again.

## [0.2.25] - 2026-04-21
- Fix Rack `HTTP_COOKIE` construction when clients send duplicate `Cookie` request headers.

## [0.2.24] - 2026-04-18
- Move TLS handshakes out of the listener accept loop so a slow or incomplete TLS client cannot block later HTTPS accepts.
- Keep malformed proxy-style requests isolated to their connection task instead of disrupting the listener.

## [0.2.23] - 2026-04-18
- Return a normal `404` for unmatched proxy-style requests such as `CONNECT` instead of panicking the HTTP listener.

## [0.2.21] - 2026-02-16
- Fix Ruby 2.7 startup NameError in static_assets redirect schema load path

## [0.2.21-rc1] - 2026-01-08
- Removed Rust `target-cpu=native` to avoid illegal instruction on older CPUs.

## [0.2.20] - 2025-09-01
- Ensured Itsi server can run within a read-only file-system

## [0.2.19] - 2025-08-09
- Fixed shutdown hook incorrectly being skipped
- Documentation fixes
- Fixed stuck graceful shutdown scenario

## [0.2.18] - 2025-06-20
- Fixing error in auto-reload on Linux when reuse_port is false
- Fix breaking of auto-reload on config file errors
- include directive is relative (equivalent to require_relative)
- Fixing preload gem group logic
- Fix errors in interrupt handling during some debug flows

## [0.2.17] - 2025-05-31
- Enabled vectorized writes in IoSteam
- Replaced all usage of heap-allocated BoxBody with HttpBody enums
- Add 5 threads as default for rack/handler
- Reserve header size ahead of time in rack interface
- Avoid intermediate array allocation when populating Rack env headers.
- Rewrite synchronous thread worker to avoid excessive GVL acquisition
- Revert to default write_ev behaviour for http1
- Switch to service_fn from service struct to avoid one additional pinned future
- Worker pinning accepts ruby workers too
- Fixed ordering incomaptibility in etag forwarding from static file server
- Added embedded benchmark suite

## [0.2.16] - 2025-05-02
- Optimized static error responses
- Optimized rate limit middleware
- Made default static serve command use more efficient defaults
- Reduced cloning in main accept-loop
- Fixed ability to set nodelay to false.
- Added send_buffer_size option.
- Worker pinning accepts ruby workers too
- Fixed ordering incomaptibility in etag forwarding from static file server

## [0.2.14] - 2025-04-30
- Support new-line separated headers for Rack 2 backward compatibility.

## [0.2.12] - 2025-04-29
- Max Rust edition is now "2021"
- Removed invalid rbs files causing RI doc generation failure
- Fixed header clobbering in Rack
- Added new `ruby_thread_request_backlog_size` option

## [0.2.3] - 2025-04-22

- Public release!
- https://itsi.fyi

## [0.1.0] - 2025-02-28

- Initial release
