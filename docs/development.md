# Developing eider-tls

```sh
sh scripts/build.sh                 # check every module (with the installed toolchain, or EIDER_TOOLCHAIN=...)
sh scripts/test.sh                  # build, run every test, interop against openssl, TSan
ASAN=1 sh scripts/test.sh           # and AddressSanitizer + UBSan (builds the crypto backend sanitized: an eider-lang checkout as the toolchain)
sh tests/pki.sh /tmp/pki            # regenerate the test PKI (needs openssl; tests/pki is committed, valid to 2036)
```

The toolchain is the installed one (`eider toolchain install 0.13`) or, for unreleased work, an eider-lang checkout:
`EIDER_TOOLCHAIN=~/workplace/eider-lang sh scripts/test.sh`. The tests fix
the clock they validate certificates at (`ClientConfig.now`), so they do not depend on the date; `tests/interop.sh`
uses the real clock, and the fixtures expire in November 2036.

Used by: eider-http, through `http.secure` ([http-integration.md](http-integration.md) is the plan it was built from).

## Layout

```
tls.ei         dial, accept_on, the package overview
client.ei      the client handshake            server.ei   the server handshake
conn.ei        Conn[S]: records, buffers, KeyUpdate, close, Reader and Writer
handshake.ei   message framing, parsing, serializing   keys.ei  the key schedule and transcript
record.ei      AEAD records, framing, limits   suite.ei, kex.ei, config.ei, alert.ei, wire.ei, ct.ei
x509.ei        certificates, chains, host names, trust stores   asn1.ei, pem.ei, keyfile.ei
docs/design.md            how the pieces fit, and the decisions
docs/http-integration.md  the plan eider-http's use of it was built from
tests/                    *_test.ei with their .out, interop.sh, pki/ (fixtures), vectors/
```
