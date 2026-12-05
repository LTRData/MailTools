# MailTools architecture

Independent SMTP, POP3, attachment extraction and DMARC reporting command-line utilities.

| Project | Responsibility |
| --- | --- |
| mailout | Simple header/body parsing and sending via System.Net.Mail.SmtpClient |
| smtpsend | Direct SMTP session, envelope and message transport |
| pop3recv | POP3 retrieval to numbered message files, default server deletion unless /KEEP |
| pop3mgr | Interactive POP3 mailbox/session management |
| emlextr | Windows CDO/ADODB COM-backed attachment extraction |
| dnsreport | DMARC aggregate report reading, compressed input and reverse DNS summary |

These tools share build conventions, not a mail-processing framework. mailout constructs a MailMessage and is not a full MIME parser; smtpsend sends text line by line and has no SMTP AUTH implementation. Both POP3 tools support legacy USER/PASS/APOP, not OAuth. Direct clients support explicit TLS upgrades and implicit TLS; /UNSAFE is an explicit certificate-validation exception, not a recommended default. Preserve protocol framing and error semantics and avoid creating incompatible shared abstractions merely to reduce duplication.

POP3 retrieval writes decoded text files, not byte-for-byte raw message copies, and does not maintain UIDL download history. Server deletion and local file removal are consequential actions; successful QUIT commits POP3 deletions. Distinguish successful server acceptance, local persistence and cleanup. emlextr's generated interop assemblies are part of the intentional build arrangement; registered COM components are separate runtime dependencies. Treat attachment-provided names as a path boundary and preserve the documented extraction-count exit code.

dnsreport reads XML and supported compressed report variants and performs reverse DNS lookups; keep input parsing and presentation distinct from network resolution. Reuse shared codecs/parsers where appropriate rather than reproducing algorithms here.
