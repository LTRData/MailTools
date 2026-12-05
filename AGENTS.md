# MailTools agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Independent SMTP, POP3, attachment extraction and DMARC reporting command-line utilities.

- Preserve per-tool CLI syntax, protocol behavior, encoding, stdout/stderr and exit conventions. Keep mailout's simple MailMessage parser distinct from smtpsend's direct SMTP transport; do not claim arbitrary MIME preservation.
- Verify SMTP/POP3 protocol changes against the relevant RFC sections, including response parsing, multiline framing, dot transparency, TLS upgrade and shutdown semantics. Distinguish envelope addresses from headers and server acceptance from successful local cleanup.
- Preserve TLS certificate validation by default and the distinction between STARTTLS/STLS and implicit TLS. Never silently enable /UNSAFE, weaken authentication, or expose credentials or message contents in diagnostics or fixtures. Do not imply support for SMTP AUTH or OAuth where it is absent.
- pop3recv deletes retrieved server messages by default; /KEEP retains them. Preserve explicit file/server deletion semantics and POP3 transaction completion. Use a disposable mailbox or mock server, never a real mailbox, for testing deletion and error paths.
- emlextr uses deliberately checked-in generated Interop.ADODB.dll and Interop.CDO.dll references for both modern .NET and Framework. Preserve these import assemblies; do not regenerate or replace them with COMReference merely because a newer SDK is installed. Actual COM components are required on Windows.
- Treat message and attachment filenames, compressed reports, XML and DNS data as untrusted. Review output-path confinement, collisions, bounds, decompression and error handling. Use synthetic messages and reports and controlled local network fixtures.
- Preserve each framework list and conditional dependencies, existing style and warning policy. Record actual test coverage, versions and native prerequisites. Do not change publishing, signing, versions or merge PRs without authorization.
