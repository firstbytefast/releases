# FirstByte releases

Download the FirstByte command-line tool and the native libraries here.
This repository holds release files only. It does not hold source code.

## fb, the command-line tool

Get the file for your system from the latest `fb-v*` release:

| System | File |
| --- | --- |
| Linux x86-64 | `fb-<version>-linux-amd64.tar.gz` |
| Linux ARM64 | `fb-<version>-linux-arm64.tar.gz` |
| macOS Apple silicon | `fb-<version>-darwin-arm64.tar.gz` |
| macOS Intel | `fb-<version>-darwin-amd64.tar.gz` |
| Windows x86-64 | `fb-<version>-windows-amd64.zip` |
| Windows ARM64 | `fb-<version>-windows-arm64.zip` |

```sh
tar -xzf fb-v1.0.0-linux-amd64.tar.gz
sudo install fb /usr/local/bin/fb
fb version
```

## Native libraries

The Python, Java and .NET packages include the native libraries.
The Go and Rust SDKs link to them when you build. For Go and Rust, get the
file for your system from the latest `native-v*` release.

| System | File |
| --- | --- |
| Linux x86-64 | `firstbyte-native-<version>-linux-x86_64.tar.gz` |
| Linux ARM64 | `firstbyte-native-<version>-linux-aarch64.tar.gz` |
| macOS Apple silicon | `firstbyte-native-<version>-darwin-arm64.tar.gz` |
| macOS Intel | `firstbyte-native-<version>-darwin-x86_64.tar.gz` |
| Windows x86-64 | `firstbyte-native-<version>-windows-x86_64.zip` |

Each file has `lib/` (the shared libraries; on Windows also the `.lib` import
libraries) and `include/` (the C headers).

```sh
tar -xzf firstbyte-native-v1.0.0-linux-x86_64.tar.gz
export CGO_LDFLAGS="-L$PWD/firstbyte-native-v1.0.0-linux-x86_64/lib"
export LD_LIBRARY_PATH="$PWD/firstbyte-native-v1.0.0-linux-x86_64/lib"
go get firstbyte.fast/go-sdk
```

On macOS, use `DYLD_LIBRARY_PATH`. On Windows, add `lib\` to `PATH`.

## Check a download

Each release has a `SHA256SUMS` file.

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

## Licence

All files in these releases are under the FirstByte SDK Licence. Read it in
[LICENSE](LICENSE). When you download, install or use the files, you accept it.
The native libraries and the `fb` tool contain parts from other parties. Their
licences are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Help

Documentation: https://firstbyte.fast
Contact: support@firstbytefast.com
