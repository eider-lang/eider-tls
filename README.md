# eider-tls

**TLS 1.3 client and server with X.509 certificate checks, for programs written in [Eider](https://github.com/eider-lang/eider-lang).**

[Reference](docs/reference.md) · [Design](docs/design.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. This library has had **no outside review or audit**. It does no revocation checks
> (CRL, OCSP) and does not zero keys in memory. Read [Limits](#limits) before you rely on it.

- **Protocol and parsers in a memory-safe language.** The handshake, the records and the certificate parsing, where memory-safety bugs live
  in other TLS libraries, are Eider. The cryptographic primitives come from an audited libcrypto (AWS-LC by default).
- **You can't forget to check the host name.** A client is made with the name and the roots it trusts. Skipping the check takes a setting
  called `Insecure`.
- **It fails closed.** A critical extension it doesn't know, or a name constraint, makes a certificate unusable. A connection cut short is an
  error, never a clean end.
- **Works over any stream.** A TCP socket, a wrapper or another connection. The result is a stream too, with a deadline on every call.
- **Tested against OpenSSL in both directions,** and with damaged certificates, hostile peers and every bit of a record flipped
  ([what is tested](docs/reference.md#what-is-tested)).

If you want https rather than TLS itself, use [eider-http](https://github.com/eider-lang/eider-http): its `http.secure` is built on this.

## Get started

```sh
eider new secure && cd secure
eider add tls --git https://github.com/eider-lang/eider-tls.git --version 0.14.0
```

It grants tls what it uses: `clock`, `fs`, `io` and `net`. Then `import tls`.

## Examples

### A client

```rust
import std.bytes
import std.net
import std.time
import tls
import tls.config
import tls.suite
import tls.x509

fn main() uses net, io, fs, clock {
    let dl = time.after_ms(10000)
    let addrs = net.lookup_by("example.org".bytes(), "443".bytes(), net.IPV4, net.STREAM, dl).unwrap()

    // the certificate must chain to a system root and be for this name
    let cfg = config.client_config("example.org", x509.system_store().unwrap())
    let mut c = tls.dial(addrs[0], cfg, dl).unwrap()
    print("connected, {suite.name(c.cipher_suite())}")

    c.send_by("GET / HTTP/1.0\r\nHost: example.org\r\n\r\n".bytes(), dl).unwrap()
    let reply = c.recv_by(65536, dl).unwrap()
    print(String.from_bytes(bytes.split(reply, 13)[0]).unwrap())
    let bye = c.close()
}
```

```text
connected, TLS_AES_128_GCM_SHA256
HTTP/1.1 200 OK
```

### A server

It needs a certificate; for a try, make one:

```sh
openssl req -x509 -newkey ed25519 -nodes -keyout key.pem -out cert.pem -days 30 \
  -subj /CN=localhost -addext subjectAltName=DNS:localhost
```

```rust
import std.net
import std.time
import tls
import tls.alert
import tls.config

fn hello(listener: i32, cfg: config.ServerConfig) -> Result[(), alert.Error] uses net, io, clock {
    let mut c = tls.accept_on(listener, cfg, time.after_ms(10000))?
    let request = c.recv_by(16384, time.after_ms(5000))?
    c.send_by("HTTP/1.0 200 OK\r\n\r\nhello over TLS 1.3\n".bytes(), time.after_ms(5000))?
    c.close()
}

fn main() uses net, io, fs, clock {
    // cert.pem has the leaf certificate first
    let id = config.identity_from_files(String.from("cert.pem"), String.from("key.pem")).unwrap()
    let listener = net.listener(net.ipv4(127, 0, 0, 1, 8443), false).unwrap()
    while true {
        match hello(listener, config.server_config(id)) {
            Ok(_) => print("answered")
            Err(e) => print("failed: {e}")
        }
    }
}
```

`curl --cacert cert.pem https://localhost:8443/` prints `hello over TLS 1.3`. This server answers one client at a time.

## What is in the box

| Part | What is there |
|---|---|
| Cipher suites | AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 |
| Key exchange | X25519, P-256, P-384 |
| Certificates | Ed25519, P-256, P-384 and RSA (2048 to 8192 bits); chains, validity, key usage and host names |
| Extensions | Server name (SNI), ALPN, client certificates, key updates |

The full table is [What it does](docs/reference.md#what-it-does).

## Limits

- **Not audited.** Secrets are compared in constant time and the code is written to branch only on public data, but no tool checks that.
- **Secrets in memory.** Keys live in ordinary lists and are not zeroed. A process that is swapped, dumped or exploited can leak them.
- **No revocation or transparency:** no CRL, OCSP, stapled responses or SCT checks.
- **No resumption and no 0-RTT:** every connection is a full handshake.
- **TLS 1.2 and earlier are refused.** So are SHA-1 signatures and RSA keys under 2048 bits; P-521 is not supported.
- **One certificate per server configuration:** no choice by server name.
- **Traffic analysis sees record sizes:** nothing is padded.

The full lists are [Security notes](docs/reference.md#security-notes) and [Not done](docs/reference.md#not-done).

## Development

```sh
sh scripts/build.sh    # check every module
sh scripts/test.sh     # build, then run the tests, also against openssl when it is installed
```

Sanitizer runs, the test certificates and the layout of the code: [docs/development.md](docs/development.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
