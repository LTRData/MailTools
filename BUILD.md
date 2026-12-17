# Building and verifying MailTools

Use a .NET SDK that supports net11.0 and an IDE/MSBuild that understands MailTools.slnx. All six projects declare net10.0 and net11.0. Legacy targets differ: mailout net46/netstandard2.0; smtpsend net35/net40/netstandard2.0; pop3recv and pop3mgr net20/net40/netstandard2.0; emlextr net35/net40; dnsreport netstandard2.1. Install appropriate Framework reference assemblies and runnable runtime; .NET Standard is not a standalone runtime.

```sh
dotnet build mailout/mailout.csproj -c Release -f net10.0
dotnet build pop3recv/pop3recv.csproj -c Release -f net10.0
dotnet build dnsreport/dnsreport.csproj -c Release -f net10.0
```

Shared Directory.Build.props sets root Release/<framework>/ or Debug/<framework>/ outputs. mailout uses a floating LTRData.Extensions reference; record the resolved version. The other tools have their own runtime dependencies. emlextr requires Windows and registered CDO/ADODB COM components of compatible architecture. The checked-in managed interop assemblies supply type information, not native runtime implementations. Preserve their current explicit references for both Framework and modern builds.

No automated test suite is checked in. Verify SMTP/POP3 behavior against a controlled test server with synthetic messages and dummy credentials, including TLS upgrade, implicit TLS, certificate failures, multiline replies, server errors and connection termination. For retrieval, check /KEEP and deletion/QUIT paths on a disposable mailbox; never test default deletion against a real mailbox. Test local file deletion only on temporary fixtures. For emlextr use synthetic attachments in a disposable output directory and verify actual paths and bytes on Windows. For dnsreport use independent XML/compressed fixtures and controlled DNS behavior, including malformed and empty inputs. Verify CLI output, errors and exit semantics. Record commands, resolved packages, OS/runtime, COM and network coverage, and unavailable configurations. A successful build is not protocol or COM runtime validation.
