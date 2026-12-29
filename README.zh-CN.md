# smtp

[English](README.md) | 简体中文

纯 Lin 实现的 SMTP 客户端：内置确定性 Sans-IO 协议核心、基于 [`lin-community/tls`](https://github.com/lin-community/tls) 的明文 / 隐式 SMTPS / 显式 STARTTLS 传输、`PLAIN` / `LOGIN` 认证，以及支持文本、HTML 与二进制附件的 RFC 5322 MIME 构建器。

- 包名：`lin-community/smtp` `0.1.4`
- Lin 版本：`>=0.22.0`
- 依赖：`lin-community/tls >=0.5.0`（仅官方 registry 依赖）
- 纯 Lin 且 `0 unsafe`：零 FFI、零 C 库、零 `unsafe` 块；网络模块以 `@file:When(BuildTarget.HAS_NET)` 隔离，协议 / MIME / 类型层完全目标无关。`0.1.4` 采用 100% 安全的 `@NoGC` 多行跨段点填充、CRLF 正文零拷贝直通、栈缓冲区边界/命令格式化以及零拷贝 `SmtpProtocol.Feed` 回复解析。

## 特性

- **Sans-IO 协议状态机**（`src/protocol.lin`）：无 IO、无系统时钟、无全局变量。
  - 增量式 RFC 5321 回复解析器，支持分片输入与多行 `250-...` / `250 ...` 回复，拒绝状态码不一致与超限回复。
  - EHLO 能力解析（`STARTTLS`、`AUTH PLAIN LOGIN`、`AUTH=...`、`SIZE`、`8BITMIME`）。
  - 完整事务流程：greeting -> EHLO -> STARTTLS 升级 -> TLS 后 EHLO -> AUTH -> `MAIL FROM` -> 一个或多个 `RCPT TO` -> `DATA` -> 点填充正文 -> `QUIT`。
  - RFC 5321 点填充编码器与严格解码器，以及确定性 RFC 2046 MIME 边界生成。
- **三模式传输层**（`src/transport.lin`）：`Transport.Plain` / `Transport.Tls`。
  - 支持明文 TCP、隐式 SMTPS（465 端口）与显式 STARTTLS（587 端口）。
  - 基于 `tls >=0.5.0` 的 TLS 1.3，**强制校验证书链与主机名**（`serverName` 或 `host`，系统根证书或 `rootCaPem`）；不提供跳过校验选项。
  - STARTTLS 拒绝降级：未宣告 `STARTTLS` 能力或回复非 `220` 均返回 `TlsRequired`；握手前清空缓冲明文并绝不按 SMTP 解析；TLS 握手失败绝不回退明文。
- **认证**：`AUTH PLAIN`（RFC 4616 初始响应与 334 挑战）与 `AUTH LOGIN`（用户名/密码挑战）；通过 `AuthMethod.Plain` 或 `AuthMethod.Login` 显式选择。除非显式设置 `allowPlaintextAuth = true`，否则拒绝在明文模式下发送凭据。
- **RFC 5322 MIME 构建器**（`src/mime.lin`）：
  - 支持仅 `text/plain`、仅 `text/html`、`multipart/alternative`（文本 + HTML），以及可嵌套 alternative 与 Base64 附件的 `multipart/mixed`。
  - 全文 CRLF 行尾；Base64 每 76 字符以 CRLF 折行；附件文件名引号/反斜杠转义；支持自定义 `X-*`/扩展头；RFC 2047 UTF-8 Base64 Subject 编码（ASCII 直通、多词折行）与解码。
  - Bcc 仅进入信封收件人，绝不写入邮件头。
- **安全与限额**：
  - 严格拒绝信封发件人/收件人、Subject、Reply-To、Date、自定义头名称/值、附件文件名/类型中的 `\r`、`\n`、`\0`（邮件头还会拒绝其他控制字节）。
  - 自定义头不得覆盖结构化 MIME 保留头（From/To/Cc/Bcc/Subject/MIME-Version/Content-* 等），防止邮件头伪造。
  - 单邮件硬上限 **25 MiB**（`MAX_MESSAGE_BYTES = 26_214_400`，默认 `maxMessageBytes`），可在 `1..26_214_400` 内配置；对 `limit` 与 `limit + 1` 双侧边界都有测试。
  - 有界回复行（`maxLineBytes` 默认 64 KiB，硬上限 1 MiB；`maxReplyLines` 默认 64，硬上限 1024）、有界收件人数（`maxRecipients` 默认 100）与附件数（256）。
  - 结构化 `SmtpError { kind; message }`，`ToString()` 稳定前缀为 `"smtp: "`。

## 安装

```toml
[dependencies]
"lin-community/smtp" = "0.1.4"
```

```bash
lin fetch .
```

## 快速开始

### 587 端口 STARTTLS（推荐）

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

### 465 端口隐式 SMTPS

```lin
var opts = smtp.SmtpConfig.Default()
opts.host = "smtp.example.com"
opts.port = 465
opts.tlsMode = .ImplicitTls
opts.serverName = "smtp.example.com"
opts.authMethod = .Plain{ user: "user@example.com"; pass: "app-password" }
```

自建 CA 或环回测试服务器可通过 `opts.rootCaPem = "-----BEGIN CERTIFICATE-----\n..."` 提供 PEM 根证书；主机名校验仍使用 `serverName`（为空时使用 `host`）。

### HTML + 附件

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

如需复用配置对象，可使用 `smtp.SmtpClient.New(opts)` + `client.Send(msg)` / `client.SendMime(envelope, mime)`；每次调用仍会建立全新连接并完成完整校验握手与事务。

## API 概览

### 错误类型（`src/errors.lin`）

| 类型 | 说明 |
| :--- | :--- |
| `SmtpErrorKind` | `InvalidConfig`、`HeaderInjection`、`InvalidAddress`、`LimitExceeded`、`Protocol`、`AuthFailed`、`TlsRequired`、`TlsError`、`Io`、`Timeout`、`Rejected` |
| `SmtpError` | `kind: SmtpErrorKind`、`message: String`；`New(kind, message)`、`ToString()` -> `"smtp: " + message` |

### 配置与邮件类型（`src/types.lin`）

| 类型 | 字段 / 说明 |
| :--- | :--- |
| `TlsMode` | `Plain`、`ImplicitTls`、`StartTls` |
| `AuthMethod` | `None`、`Plain{user, pass}`、`Login{user, pass}` |
| `SmtpLimits` | `maxMessageBytes = 26_214_400`（25 MiB 硬上限）、`maxRecipients = 100`、`maxLineBytes = 65_536`（硬上限 1 MiB）、`maxReplyLines = 64`（硬上限 1024）；`Default()`、`Validate()` |
| `SmtpConfig` | `host = "127.0.0.1"`、`port = 587`、`tlsMode = .StartTls`、`serverName = ""`、`rootCaPem = ""`、`authMethod = .None`、`ehloDomain = "localhost"`、`connectTimeoutMs = 10_000`、`readTimeoutMs = 15_000`、`writeTimeoutMs = 15_000`、`limits = SmtpLimits{}`、`allowPlaintextAuth = false`；`Default()`、`Validate()`（保留 `SmtpOptions` 别名） |
| `Header` | `name: String`、`value: String` |
| `Attachment` | `filename: String`、`contentType: String = "application/octet-stream"`、`data: List[U8]` |
| `Email` | `from`、`to`、`cc`、`bcc`、`replyTo`、`subject`、`text`、`html`、`attachments`、`headers`、`date`（带默认值的字段可省略；保留 `MailMessage` 别名） |
| `Envelope` | `from: String`、`recipients: List[String]` |
| `MimeOptions` | `boundarySeed = "lin-smtp"`、`maxMessageBytes = 26_214_400`；`Default()`、`Validate()` |
| 校验函数 | `ValidateAddress`、`ValidateEnvelope`、`ValidateHeaderName`、`ValidateHeaderValue`、`ValidateAttachmentFilename`、`ValidateContentType`，均返回 `Unit ! SmtpError` |

### MIME 构建器（`src/mime.lin`）

| 函数 | 用途 |
| :--- | :--- |
| `BuildMime(msg: Email) -> List[U8] ! SmtpError` | 使用默认 `MimeOptions` 构建（自动 RFC 2047 UTF-8 Subject） |
| `BuildMimeWithOptions(msg, options) -> List[U8] ! SmtpError` | 指定边界种子与消息上限构建 |
| `EnvelopeFromMessage(msg: Email) -> Envelope ! SmtpError` | 收集 `from` + `to` + `cc` + `bcc` 信封收件人（Bcc 不写入头） |
| `EncodeRfc2047Header(text)`、`DecodeRfc2047Header(text) ! SmtpError` | RFC 2047 UTF-8 Base64 编码词 Subject 编解码 |
| `EncodeBase64Lines(data) -> String` | RFC 2045 Base64，76 字符/行，CRLF 折行 |
| `NormalizeBody`、`ValidateEmail` | 正文 CRLF 规范化 / 全量消息校验辅助函数 |

### MIME/线协议辅助（`src/mime.lin`、`src/rfc2047.lin`）

MIME 构建模块同时导出 `GenerateBoundary(seed, counter) -> String`、`DotStuff(data)`、`EncodeData(data)` 与 `DecodeData(encoded) -> List[U8] ! SmtpError`；RFC 2047 辅助函数位于 `src/rfc2047.lin`。

### Sans-IO 协议层（`src/protocol.lin`）

| 类型 / 函数 | 用途 |
| :--- | :--- |
| `SmtpReply` | `code: I64`、`lines: List[String]`、`LastLine()` |
| `TryParseReply(buf, limits) -> ?ParsedReply ! SmtpError` | 增量多行回复解析器，强制 `SmtpLimits.maxLineBytes`/`maxReplyLines`（`Ok(None)` 表示需要更多字节） |
| `ParseReplyBlock(raw) -> SmtpReply ! SmtpError` | 解析恰好一个完整回复块 |
| `ParseCapabilities(reply) -> SmtpCapabilities` | `startTls`、`authPlain`、`authLogin`、`size`、`eightBitMime`、`lines` |
| `GenerateBoundary(seed, counter) -> String` | 确定性 34 字符 RFC 2046 边界 |
| `EncodeAuthPlain(user, pass)`、`EncodeAuthLoginText(text)` | Base64 认证令牌 |
| `DotStuff(data)`、`EncodeData(data)`、`DecodeData(encoded) -> List[U8] ! SmtpError` | RFC 5321 点填充 + 终止符 `.\r\n` |
| `SmtpProtocol.New(opts, envelope, message) -> SmtpProtocol ! SmtpError` | 校验配置/信封/大小并创建状态机 |
| `Feed(var self, data: Slice[U8]) -> List<SmtpAction>` | 喂入服务器字节并返回待执行动作 |
| `OnTlsEstablished(var self) -> List<SmtpAction>` | STARTTLS 握手完成后调用，发出 TLS 后 EHLO |
| `SmtpAction` | `SendLine(String)`、`SendData(List[U8])`、`UpgradeTls`、`Done`、`Failed(SmtpError)` |
| 自省方法 | `Accepted()`、`IsDone()`、`IsFailed()`、`Error()`、`TlsEstablished()`、`Capabilities()`、`StageName()` |

### 传输与客户端（`src/transport.lin`、`src/client.lin`；`@file:When(BuildTarget.HAS_NET)`）

| 类型 / 函数 | 用途 |
| :--- | :--- |
| `Transport` | `Plain(net.TcpStream)` / `Tls(tls.TlsStream)`；`IsTls`、`UpgradeTls`、`ReadInto`、`WriteBytes`、`Close` |
| `ConnectTransport(opts) -> Transport ! SmtpError` | 解析/连接、设置超时；隐式 TLS 时立即完成校验握手 |
| `SendMail(opts, msg) -> Unit ! SmtpError` | 一次性校验 + 构建 MIME + 发送 |
| `SendRawMail(opts, envelope, mime) -> Unit ! SmtpError` | 一次性发送已构建 MIME |
| `SmtpClient` | `New(opts)`、`Options()`、`Send(msg)`、`SendMime(envelope, mime)` |

## 安全说明

1. **邮件头 / 命令注入**：信封发件人/收件人、Subject、Reply-To、Date、自定义头名称/值、附件文件名/类型中的 `\r`、`\n`、`\0` 在生成任何消息字节前即以 `.HeaderInjection` 拒绝；邮件头值还拒绝其他 C0 控制字符与 DEL。自定义头不得覆盖结构化 MIME 保留头（`From`、`To`、`Cc`、`Bcc`、`Subject`、`MIME-Version`、`Content-Type`、`Content-Transfer-Encoding` 等）。
2. **强制 TLS 校验**：`Transport.UpgradeTls` 始终设置 `insecureSkipVerify = false`，并向 `tls.TlsClient.Handshake` 传入 `serverName`/`host`。不受信任 CA 链与主机名不匹配均返回 `.TlsError`，不存在明文回退路径。
3. **STARTTLS 防降级**：`StartTls` 模式下若 EHLO 未宣告 `STARTTLS`（`.TlsRequired`）或 `STARTTLS` 回复非 `220`（含 `454`，同为 `.TlsRequired`），客户端立即终止。握手前清空缓冲明文，等待握手期间的输入被忽略；TLS 建立前绝不发送认证信息。
4. **凭据处理**：仅在配置了用户名/密码时生成 Base64 认证令牌；明文模式下默认以 `.TlsRequired` 拒绝凭据，除非调用方显式设置 `allowPlaintextAuth = true`。
5. **消息硬上限**：`MAX_MESSAGE_BYTES = 25 MiB` 同时是 `SmtpLimits.maxMessageBytes` 与 `MimeOptions.maxMessageBytes` 的默认值与硬上限；MIME 构建与 `SmtpProtocol.New` 都会拒绝超限消息（含 Base64 膨胀），返回 `.LimitExceeded`。
6. **有界解析**：多行回复受 `SmtpLimits.maxLineBytes`/`maxReplyLines` 限制；状态码/分隔符非法或续行状态码不一致返回 `.Protocol`；超限行/回复返回 `.LimitExceeded`。
7. **错误信息脱敏**：`.TlsError`、`.AuthFailed`、`.Rejected` 仅携带简短服务器上下文，不回显凭据。

## 测试

包内覆盖：

- Golden 协议转录：EHLO 多行、AUTH PLAIN（RFC 4616 `tim`/`tanstaaftanstaaf` 向量）、AUTH LOGIN、MAIL/RCPT/DATA、点填充、STARTTLS 命令/响应、隐式 SMTPS、错误回复/超时映射。
- MIME：RFC 2047 UTF-8 中文 Subject 编解码往返、Base64/CRLF/边界往返、嵌套 alternative+mixed 结构、边界碰撞规避、空附件、文件名转义、Bcc 不写入头。
- 邮件头/信封注入矩阵，以及 `maxMessageBytes`、`maxLineBytes`、`maxReplyLines`、`maxRecipients` 与配置边界的 `limit` / `limit + 1` 双侧夹逼测试。
- 环回 TLS 1.3 模拟 SMTP 服务器 E2E：明文、隐式 SMTPS（PLAIN）、显式 STARTTLS（LOGIN）、缺失/454 STARTTLS 拒绝、错误 CA/主机名拒绝、读/握手超时映射、并发发送。
- 高迭代压测：10,000 次点填充往返 + 1,000 次完整协议事务、64 KiB MIME 附件构建/解码往返、并发协议/MIME 与 TLS 发送竞争测试。
- `src/smtp_bench_test.lin` 中的基准均消费返回值并 `b.Keep`。

使用 Lin `>=0.22.0` 运行全部门禁：

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## 性能基线

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench . --samples 5 --time 200ms`，所有校验、注入拦截、大小上限与结构化错误始终生效，零 `unsafe`）实测对比：

```bash
lin bench . --samples 5 --time 200ms
```

| 基准 | `0.1.3` 基线 | `0.1.4` 优化后（`0 unsafe`） | 加速比 | Allocs / op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchDotStuff64KB` | `101.7 us` (`565.5 MB/s`) | `60.2 us` (`955.9 MB/s`) | **1.69x** | `2 -> 2` |
| `BenchBuildMimeText` | `2.4 us` (`4.7 KB`) | `1.5 us` (`1.1 KB`) | **1.60x** | `14 -> 7` |
| `BenchProtocolTranscriptStateMachine` | `10.2 us` (`3.5 KB`) | `8.2 us` (`2.4 KB`) | **1.24x** | `53 -> 48` |
| `BenchParseMultiLineReply` | `1.2 us` (`399 B`) | `1.1 us` (`338 B`) | **1.09x** | `11 -> 10` |
| `BenchBuildMimeWithAttachment64KB` | `70.3 us` (`888.6 MB/s`) | `67.9 us` (`919.9 MB/s`) | **1.04x** | `23 -> 13` |

## 已知限制

- 地址仅支持可见 ASCII 裸 `local@domain` 路径；不支持显示名、注释、带引号本地部分及非 ASCII SMTPUTF8 地址。Subject 会自动进行 RFC 2047 UTF-8 编码；自定义头值按 UTF-8 字节透传，如需严格 ASCII 头请调用方预先编码。
- 正文使用 `Content-Transfer-Encoding: 8bit`（UTF-8）；未实现 `quoted-printable` 与字符集转换。附件仅使用 Base64。
- 每个连接仅执行一次 SMTP 事务；未实现 `RSET`、流水线、`CHUNKING`/`BDAT`、`DSN` 与连接池/复用。`SmtpClient.Send` 每次调用都会建立新会话。
- 认证仅支持 `PLAIN` 与 `LOGIN`；未实现 `CRAM-MD5`、`XOAUTH2` 与客户端证书认证。
- `tls >=0.5.0` 在 Unix 自动加载 PEM 系统根证书；Windows 或私有 CA 请传 `opts.rootCaPem`。TLS 握手读写超时在 `Handshake` 期间应用到下层 TCP 流；无代理与会话恢复支持。
- 不发送 `sendmail` 风格信封参数（`SIZE=`、`BODY=8BITMIME`）；25 MiB 上限在客户端强制执行。
- SMTP 回复解析为健壮性接受仅 LF 行尾（客户端始终发送 CRLF）；多行回复续行必须与首行状态码一致。
