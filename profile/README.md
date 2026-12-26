<div align="center">
  <img src="https://raw.githubusercontent.com/auxid-org/libauxid/main/logo.png" alt="Auxid Logo" width="170"/>

  <p>
    <b>Auxid: The Rigid C++ Platform</b>
  </p>
</div>

Auxid is a platform for writing safer C++20, for people and for AI agents. You write normal C++, and your own Clang builds it. Auxid adds a library without exceptions and RTTI, and a validator that checks borrows, lifetimes and threads with rules much like Rust's. It follows the [Rigid C++](https://github.com/I-A-S/Rigid-Cpp) contract.

| Part | What it is |
|---|---|
| [libauxid](https://github.com/auxid-org/libauxid) | The library: errors as values, containers, files, threads and explicit allocators, all from one `import auxid;` |
| [auxid-cli](https://github.com/auxid-org/auxid-cli) | The `auxid` command: makes projects, builds, tests, validates and debugs them, and helps to move existing code over |

## Quick start

On macOS (ARM64) and Linux (x64):

```bash
curl -fsSL https://raw.githubusercontent.com/auxid-org/auxid-cli/main/install.sh | sh
```

On Windows 10 or newer (x64), in PowerShell:

```powershell
irm https://raw.githubusercontent.com/auxid-org/auxid-cli/main/install.ps1 | iex
```

Then make a project, run it and check it:

```bash
auxid new executable Hello
cd Hello
auxid run
auxid validate
```

`auxid doctor` says what is missing on your computer, such as Clang or CMake.

## Packages

`auxid add package` puts a package into your project, at a version that was validated. `auxid packages` lists them all. The others are added with CMake, as their READMEs show.

| Package | Description | Installing | Repository |
|---|---|---|---|
| iamath | Vectors, quaternions, matrices and cameras for 3D graphics, with the memory layout of GLM | `auxid add package iamath` | [auxid-org/iamath](https://github.com/auxid-org/iamath) |
| ianet-net | TCP and UDP sockets, and the addresses of the network | `auxid add package ianet-net` | [auxid-org/ianet](https://github.com/auxid-org/ianet) |
| ianet-http | HTTP/1.x messages, read and written in pieces, without a socket | `auxid add package ianet-http` | [auxid-org/ianet](https://github.com/auxid-org/ianet) |
| ianet-crypto | Hashes, signatures, key exchange and encryption, with AWS-LC | `auxid add package ianet-crypto` | [auxid-org/ianet](https://github.com/auxid-org/ianet) |
| ianet-tls | TLS 1.3 and 1.2 for clients and servers, without a socket | `auxid add package ianet-tls` | [auxid-org/ianet](https://github.com/auxid-org/ianet) |
| ianet-web | A web server and a web client, with HTTPS | `auxid add package ianet-web` | [auxid-org/ianet](https://github.com/auxid-org/ianet) |
| iausb | Finding USB devices, and bulk transfers, on top of libusb | `auxid add package iausb` | [auxid-org/iausb](https://github.com/auxid-org/iausb) |
| impaws | Importing 3D assets: glTF, FBX, OBJ, PLY and STL | [With CMake](https://github.com/auxid-org/impaws#quick-start) | [auxid-org/impaws](https://github.com/auxid-org/impaws) |
| iaghi | Graphics and compute over Vulkan 1.3 and WebGPU | [With CMake](https://github.com/auxid-org/iaghi#quick-start) | [auxid-org/iaghi](https://github.com/auxid-org/iaghi) |
| iavis | Real-time 3D and large-scale 2D visualization, on top of iaghi | [With CMake](https://github.com/auxid-org/iavis#quick-start) | [auxid-org/iavis](https://github.com/auxid-org/iavis) |
| lavista | Desktop apps with a web page as their interface, in the webview of the operating system | [With CMake](https://github.com/auxid-org/lavista#quick-start) | [auxid-org/lavista](https://github.com/auxid-org/lavista) |
| logic-blocks | A visual logic engine: build logic by placing blocks and wiring them together | - | Not public. Available to IASoft partners |
| cleancheck | An embeddable checker for Lean 4 proofs | - | Not public. Available to IASoft partners |

Auxid and its packages are young. Most have no stable API yet, so pin a release or a commit.
