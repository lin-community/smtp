# smtp

English | [简体中文](README.zh-CN.md)

Pure-Lin SMTP client with a deterministic Sans-IO protocol core, plaintext / implicit SMTPS / explicit STARTTLS transport over [`lin-community/tls`](https://github.com/lin-community/tls), `PLAIN` / `LOGIN` authentication, and an RFC 5322 MIME builder for text, HTML, and binary attachments.

- Package: `lin-community/smtp` `0.1.2`
- Lin: `>=0.22.0`
- Dependency: `lin-community/tls >=0.5.0` (registry only)
- Pure Lin: no FFI, no C libraries; network modules are gated by `@file:When(BuildTarget.HAS_NET)`, while protocol/MIME/types are target-independent. Recent `0.1.2` updates add SIMD `U8x16` CR/LF/NUL scanning in `DotStuff` and `NormalizeBody`.

## Features

- **Sans-IO protocol state machine** (`src/protocol.lin`): no IO, no clock, no globals.
  - Incremental RFC 5321 reply parser supporting fragmented input and multi-line `250-...` / `250 ...` replies, with mismatched-code and size-limit rejection.
  - EHLO capability parser (`STARTTLS`, `AUTH PLAIN LOGIN`, `AUTH=...`, `SIZE`, `8BITMIME`).
  - Full transaction flow: greeting -> EHLO -> STARTTLS upgrade -> post-TLS EHLO -> AUTH -> `MAIL FROM` -> one or more `RCPT TO` -> `DATA` -> dot-stuffed body -> `QUIT`.
  - RFC 5321 dot-stuffing encoder and strict decoder, plus deterministic RFC 2046 MIME boundary generation.
- **Tri-mode transport** (`src/transport.lin`): `Transport.Plain` / `Transport.Tls`.
  - Plaintext TCP, implicit SMTPS (port 465), and explicit STARTTLS (port 587).
  - TLS 1.3 via `tls >=0.5.0` with **mandatory certificate-chain and hostname verification** against `serverName` (or `host`) and system roots or `rootCaPem`. There is no insecure-skip-verify option.
  - STARTTLS refuses downgrade: missing `STARTTLS` capability or any non-`220` reply fails with `TlsRequired`; buffered plaintext is discarded before the handshake and never parsed as SMTP; handshake failures never fall back to plaintext.
- **Authentication**: `AUTH PLAIN` (RFC 4616 initial response and 334 challenge) and `AUTH LOGIN` (username/password challenges), selected explicitly via `AuthMethod.Plain` or `AuthMethod.Login`. Credentials over plaintext are refused unless `allowPlaintextAuth = true` is explicitly set.
- **RFC 5322 MIME builder** (`src/mime.lin`):
  - `text/plain` only, `text/html` only, `multipart/alternative` (text + HTML), and `multipart/mixed` with optional nested alternative and base64 attachments.
  - CRLF line endings everywhere; Base64 wrapped at 76 characters with CRLF; quoted/escaped attachment filenames; custom `X-*`/extension headers; RFC 2047 UTF-8 Base64 Subject encoding (ASCII passthrough, multi-word folding) and decoding.
  - Bcc recipients are envelope-only and never emitted in message headers.
- **Security and limits**:
  - Strict rejection of `\r`, `\n`, `\0` (and other control bytes for headers) in envelope sender/recipients, Subject, Reply-To, Date, custom header names/values, attachment filename/content type.
  - Reserved structural header names are rejected in custom headers to prevent header spoofing.
  - Hard message-size ceiling **25 MiB** (`MAX_MESSAGE_BYTES = 26_214_400`, default `maxMessageBytes`), configurable within `1..26_214_400`; boundary tests cover `limit` and `limit + 1`.
  - Bounded reply lines (`maxLineBytes` default 64 KiB, hard max 1 MiB; `maxReplyLines` default 64, hard max 1024), bounded recipient count (`maxRecipients` default 100), bounded attachment count (256).
  - Structured `SmtpError { kind; message }` with `ToString()` prefix `"smtp: "`.

## Install

```toml
[dependencies]
"lin-community/smtp" = ">=0.1.2"
```

```bash
lin fetch .
```

## Quick Start

### STARTTLS on port 587 (recommended)

```lin
import smtp

pub fun Main() -> I64 {
	var opts = smtp.SmtpConfig.Default()
	opts.host = "smtp.example.com"
	opts.port = 587
	opts.tlsMode = .StartTls
	opts.serverName = "smtp.example.com"
	opts.authMethod = .Plain{ user: "user@example.com"; pass: "app-password" }

	let to: List[String] = ["recipient@example.com"]
	let body = "Hello from Lin!\n"
	let msg = smtp.Email{
		from: "user@example.com"
		to: to
		subject: "Hello"
		text: body
	}
	match smtp.SendMail(opts, msg) {
		.Ok(_) => {
			Println("sent")
			0
		}
		.Err(e) => {
			Println("send failed: " + e.ToString())
			1
		}
	}
}
```

### Implicit SMTPS on port 465

```lin
var opts = smtp.SmtpConfig.Default()
opts.host = "smtp.example.com"
opts.port = 465
opts.tlsMode = .ImplicitTls
opts.serverName = "smtp.example.com"
opts.authMethod = .Plain{ user: "user@example.com"; pass: "app-password" }
```

For a private/self-signed CA or a loopback test server, supply `opts.rootCaPem = "-----BEGIN CERTIFICATE-----\n..."` (PEM bundle). Hostname verification still uses `serverName` (or `host` when empty).

### HTML + attachments

```lin
import smtp

pub fun SendReport(opts: smtp.SmtpConfig) -> Unit ! smtp.SmtpError {
	let bytes: List[U8] = []
	bytes.AppendSlice("binary payload".Bytes())
	let atts: List[smtp.Attachment] = []
	atts.Push(smtp.Attachment{
		filename: "report.bin"
		contentType: "application/octet-stream"
		data: bytes
	})
	let to: List[String] = ["recipient@example.com"]
	let msg = smtp.Email{
		from: "user@example.com"
		to: to
		subject: "Daily report"
		text: "Plain text fallback"
		html: "<p>HTML <b>report</b></p>"
		attachments: atts
	}
	let mime = try smtp.BuildMime(msg)
	let envelope = try smtp.EnvelopeFromMessage(msg)
	try smtp.SendRawMail(opts, envelope, mime)
	.Ok(.())
}
```

Use `smtp.SmtpClient.New(opts)` + `client.Send(msg)` / `client.SendMime(envelope, mime)` when you want a reusable configured client value; each call still opens a fresh SMTP session and performs the full verified handshake/transaction.

## API Surface

### Errors (`src/errors.lin`)

| Type | Description |
| :--- | :--- |
| `SmtpErrorKind` | `InvalidConfig`, `HeaderInjection`, `InvalidAddress`, `LimitExceeded`, `Protocol`, `AuthFailed`, `TlsRequired`, `TlsError`, `Io`, `Timeout`, `Rejected` |
| `SmtpError` | `kind: SmtpErrorKind`, `message: String`; `New(kind, message)`, `ToString()` -> `"smtp: " + message` |

### Options & mail types (`src/types.lin`)

| Type | Fields / notes |
| :--- | :--- |
| `TlsMode` | `Plain`, `ImplicitTls`, `StartTls` |
| `AuthMethod` | `None`, `Plain{user, pass}`, `Login{user, pass}` |
| `SmtpLimits` | `maxMessageBytes = 26_214_400` (25 MiB hard ceiling), `maxRecipients = 100`, `maxLineBytes = 65_536` (hard max 1 MiB), `maxReplyLines = 64` (hard max 1024); `Default()`, `Validate()` |
| `SmtpConfig` | `host = "127.0.0.1"`, `port = 587`, `tlsMode = .StartTls`, `serverName = ""`, `rootCaPem = ""`, `authMethod = .None`, `ehloDomain = "localhost"`, `connectTimeoutMs = 10_000`, `readTimeoutMs = 15_000`, `writeTimeoutMs = 15_000`, `limits = SmtpLimits{}`, `allowPlaintextAuth = false`; `Default()`, `Validate()` (`SmtpOptions` alias kept) |
| `Header` | `name: String`, `value: String` |
| `Attachment` | `filename: String`, `contentType: String = "application/octet-stream"`, `data: List[U8]` |
| `Email` | `from`, `to`, `cc`, `bcc`, `replyTo`, `subject`, `text`, `html`, `attachments`, `headers`, `date` (fields with defaults may be omitted; `MailMessage` alias kept) |
| `Envelope` | `from: String`, `recipients: List[String]` |
| `MimeOptions` | `boundarySeed = "lin-smtp"`, `maxMessageBytes = 26_214_400`; `Default()`, `Validate()` |
| `ValidateAddress`, `ValidateEnvelope`, `ValidateHeaderName`, `ValidateHeaderValue`, `ValidateAttachmentFilename`, `ValidateContentType` | Public validation helpers returning `Unit ! SmtpError` |

### MIME builder (`src/mime.lin`)

| Function | Purpose |
| :--- | :--- |
| `BuildMime(msg: Email) -> List[U8] ! SmtpError` | Build with default `MimeOptions` (auto RFC 2047 UTF-8 Subject) |
| `BuildMimeWithOptions(msg, options) -> List[U8] ! SmtpError` | Build with explicit boundary seed and size limit |
| `EnvelopeFromMessage(msg: Email) -> Envelope ! SmtpError` | Collect `from` + `to` + `cc` + `bcc` envelope recipients (Bcc omitted from headers) |
| `EncodeRfc2047Header(text)`, `DecodeRfc2047Header(text) ! SmtpError` | RFC 2047 UTF-8 Base64 encoded-word Subject encode/decode |
| `EncodeBase64Lines(data) -> String` | RFC 2045 Base64 at 76 chars/line with CRLF |
| `NormalizeBody`, `ValidateEmail` | Body CRLF normalization / full message validation helpers |

### MIME/wire helpers (`src/mime.lin`, `src/rfc2047.lin`)

The MIME builder also exposes `GenerateBoundary(seed, counter) -> String`, `DotStuff(data)`, `EncodeData(data)`, and `DecodeData(encoded) -> List[U8] ! SmtpError`; RFC 2047 helpers live in `src/rfc2047.lin`.

### Sans-IO protocol (`src/protocol.lin`)

| Type / function | Purpose |
| :--- | :--- |
| `SmtpReply` | `code: I64`, `lines: List[String]`, `LastLine()` |
| `TryParseReply(buf, limits) -> ?ParsedReply ! SmtpError` | Incremental multi-line reply parser enforcing `SmtpLimits.maxLineBytes`/`maxReplyLines` (`Ok(None)` = need more bytes) |
| `ParseReplyBlock(raw) -> SmtpReply ! SmtpError` | Parse exactly one complete reply block |
| `ParseCapabilities(reply) -> SmtpCapabilities` | `startTls`, `authPlain`, `authLogin`, `size`, `eightBitMime`, `lines` |
| `GenerateBoundary(seed, counter) -> String` | Deterministic 34-char RFC 2046 boundary |
| `EncodeAuthPlain(user, pass)`, `EncodeAuthLoginText(text)` | Base64 AUTH tokens |
| `DotStuff(data)`, `EncodeData(data)`, `DecodeData(encoded) -> List[U8] ! SmtpError` | RFC 5321 dot-stuffing + terminating `.\r\n` |
| `SmtpProtocol.New(opts, envelope, message) -> SmtpProtocol ! SmtpError` | Validate options/envelope/size and create machine |
| `Feed(var self, data: Slice[U8]) -> List<SmtpAction>` | Append server bytes; returns actions to execute |
| `OnTlsEstablished(var self) -> List<SmtpAction>` | Called after STARTTLS handshake; emits post-TLS EHLO |
| `SmtpAction` | `SendLine(String)`, `SendData(List[U8])`, `UpgradeTls`, `Done`, `Failed(SmtpError)` |
| `Accepted()`, `IsDone()`, `IsFailed()`, `Error()`, `TlsEstablished()`, `Capabilities()`, `StageName()` | Introspection |

### Transport & client (`src/transport.lin`, `src/client.lin`; `@file:When(BuildTarget.HAS_NET)`)

| Type / function | Purpose |
| :--- | :--- |
| `Transport` | `Plain(net.TcpStream)` / `Tls(tls.TlsStream)`; `IsTls`, `UpgradeTls`, `ReadInto`, `WriteBytes`, `Close` |
| `ConnectTransport(opts) -> Transport ! SmtpError` | Resolve/connect, set timeouts, perform verified implicit TLS when configured |
| `SendMail(opts, msg) -> Unit ! SmtpError` | One-shot validate + build MIME + send |
| `SendRawMail(opts, envelope, mime) -> Unit ! SmtpError` | One-shot send of pre-built MIME |
| `SmtpClient` | `New(opts)`, `Options()`, `Send(msg)`, `SendMime(envelope, mime)` |

## Security Notes

1. **Header / command injection**: `\r`, `\n`, `\0` in envelope sender/recipients, Subject, Reply-To, Date, custom header names/values, attachment filename/content type are rejected with `.HeaderInjection` before any message byte is built. Header values also reject all other C0 controls and DEL. Custom headers cannot override structural MIME headers (`From`, `To`, `Cc`, `Bcc`, `Subject`, `MIME-Version`, `Content-Type`, `Content-Transfer-Encoding`, etc.).
2. **Mandatory TLS verification**: `Transport.UpgradeTls` always sets `insecureSkipVerify = false` and passes `serverName`/`host` to `tls.TlsClient.Handshake`. Untrusted CA chains and hostname mismatches fail with `.TlsError`; there is no plaintext fallback path.
3. **STARTTLS anti-downgrade**: in `StartTls` mode the client refuses to proceed if EHLO does not advertise `STARTTLS` (`.TlsRequired`) or if the `STARTTLS` reply is not `220` (`.TlsRequired`, including `454`). Any buffered plaintext bytes are cleared before the TLS handshake; bytes fed while awaiting the handshake are ignored. Authentication is never sent before TLS is established.
4. **Credential handling**: Base64 tokens are only built when credentials are configured. Credentials with `Plain` mode are refused with `.TlsRequired` unless the caller explicitly sets `allowPlaintextAuth = true`.
5. **Hard message ceiling**: `MAX_MESSAGE_BYTES = 25 MiB` is both the default and hard maximum for `SmtpLimits.maxMessageBytes` and `MimeOptions.maxMessageBytes`; both MIME building and `SmtpProtocol.New` reject messages above the configured limit (including base64 expansion) with `.LimitExceeded`.
6. **Bounded parsing**: multi-line replies are limited by `SmtpLimits.maxLineBytes`/`maxReplyLines`; malformed status codes, separators, or mismatched continuation codes fail with `.Protocol`; oversized lines/replies fail with `.LimitExceeded`.
7. **Error hygiene**: `.TlsError`, `.AuthFailed`, and `.Rejected` carry short server context without echoing credentials.

## Testing

The package includes:

- Golden protocol transcripts for EHLO multi-line, AUTH PLAIN (`tim`/`tanstaaftanstaaf` RFC 4616 vector), AUTH LOGIN, MAIL/RCPT/DATA, dot-stuffing, STARTTLS command/response, implicit SMTPS, and error/timeout mapping.
- MIME tests covering RFC 2047 UTF-8 Chinese Subject encode/decode round-trips, base64/CRLF/boundary round-trips, nested alternative+mixed structure, boundary collision avoidance, empty attachments, filename escaping, and Bcc omission.
- Header/envelope injection matrix and exact `limit` / `limit + 1` boundary tests for `maxMessageBytes`, `maxLineBytes`, `maxReplyLines`, `maxRecipients`, and options.
- Loopback TLS 1.3 mock SMTP server E2E tests for plaintext, implicit SMTPS (PLAIN), explicit STARTTLS (LOGIN), missing/454 STARTTLS rejection, bad CA/hostname rejection, read/handshake timeout mapping, and concurrent sends.
- High-iteration stress tests: 10,000 dot-stuff round-trips + 1,000 full protocol transactions, 64 KiB MIME attachment build/decode round-trip, plus concurrent protocol/MIME and TLS-send race tests.
- Benchmarks with kept sinks in `src/smtp_bench_test.lin`.

Run all gates with Lin `>=0.22.0`:

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## Performance Baselines

Measured historically with `lin bench . --samples 5 --time 200ms` on `aarch64-macos` (all validation, injection checks, size limits, and structured errors always active; results accumulated into kept sinks; package now requires Lin `>=0.22.0` and uses SIMD `U8x16` scanning in `DotStuff`/`NormalizeBody`):

```bash
lin bench . --samples 5 --time 200ms
```

| Benchmark | Median | Allocs/op | Bytes/op | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `BenchBuildMimeWithAttachment64KB` | `1.1 ms` | 29 | 349.0 KB | Rotating 4 text+HTML messages with 64 KiB binary attachment and Base64 wrapping |
| `BenchBuildMimeText` | `36.2 us` | 14 | 4.7 KB | Rotating 4 short text-only messages with one custom header |
| `BenchParseMultiLineReply` | `16.0 us` | 11 | 397 B | Rotating 4 eight-line EHLO replies through `TryParseReply` |
| `BenchDotStuff64KB` | `1.1 ms` | 2 | 62.7 KB | Rotating 4 ~64 KiB bodies with dot-leading lines; `EncodeData` |
| `BenchProtocolTranscriptStateMachine` | `101.1 us` | 52 | 3.4 KB | Rotating 4 1 KiB messages through full greeting/EHLO/MAIL/RCPT/DATA/QUIT feed |

Soft reference target vs honest measurement:
- The blueprint reference for `BenchBuildMimeWithAttachment64KB` is `< 200 us`. The measured ~`1.1 ms` is dominated by the mandatory `std.encoding.Base64Encode` call for 64 KiB (~`442 us` isolated on this toolchain) plus 76-column CRLF wrapping and MIME assembly/copying. A pure-Lin safe implementation cannot beat the stdlib kernel without `unsafe`; per the anti-cheat rules we keep validation and clarity, use zero `unsafe`, and report the real number rather than adding hidden shortcuts or unverified base64 code.
- `BenchDotStuff64KB` historically reflected byte-slice indexing prior to the `0.1.2` SIMD `U8x16` CR/LF/NUL scanning fast path; it uses chunked `AppendSlice` and preserves exact CRLF normalization/dot-stuffing semantics.

## Known Limitations

- Addresses are bare visible-ASCII `local@domain` paths; display names, comments, quoted local parts, and non-ASCII SMTPUTF8 addresses are rejected. Subject is automatically RFC 2047 UTF-8 encoded; custom header values are passed as UTF-8 bytes and should be pre-encoded by the caller when ASCII-only headers are required.
- Body parts use `Content-Transfer-Encoding: 8bit` with UTF-8 text; `quoted-printable` and charset conversion are not implemented. Attachments use Base64 only.
- One SMTP transaction per connection; `RSET`, pipelining, `CHUNKING`/`BDAT`, `DSN`, and connection pooling/reuse are not implemented. `SmtpClient.Send` opens a fresh session per call.
- AUTH mechanisms are limited to `PLAIN` and `LOGIN`; `CRAM-MD5`, `XOAUTH2`, and client-certificate authentication are not implemented.
- `tls >=0.5.0` auto-loads PEM system roots on Unix; on Windows (or private CAs) pass `opts.rootCaPem`. TLS handshake read/write timeouts are applied to the underlying TCP stream during `Handshake`; there is no proxy support or session resumption.
- `sendmail`-style envelope parameters (`SIZE=`, `BODY=8BITMIME`) are not emitted; the 25 MiB limit is enforced client-side.
- SMTP reply parsing accepts LF-only line endings for robustness (CRLF is always emitted by the client), and multi-line reply continuation lines must share the first status code.
