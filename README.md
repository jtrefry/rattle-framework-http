<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-http: HTTP/1.1 for Rattle. Proven never to panic. The picture is of Stormcaller, a red and blue rattlesnake in a thunderstorm.">
</p>

<h1 align="center">rattle-framework-http</h1>

<p align="center">
  <b>Reads and writes HTTP in <a href="https://github.com/anthropics/rattle">Rattle</a>, and is proven never to panic.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-http/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-http/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

HTTP is the language that browsers and servers speak. This library reads and writes it: requests, responses, headers and cookies. It has a client too, for calling other servers.

It does not decide what to answer. That is the job of a server such as [rattle-framework-axum](https://github.com/jtrefry/rattle-framework-axum), which is built on top of it.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. This library is one of the parts they are built from, and you can also use it on its own.

## Why it is built this way

Everything that a stranger sends to your app passes through this code first. Attackers send headers that never end, requests that arrive one byte at a time, and requests that two servers understand differently. All of that has to be stopped here, before it reaches the rest of the app.

It is a separate library so that you can use HTTP without a whole server, for example in a program that only calls an API.

## An example

This program is a very small web server.

```rust
#![dialect(Rust)]
#![never_panics]

use std::net::TcpListener;
use std::process::ExitCode;
use std::time::Duration;

use http::{read_request, write_response, Buffered, Error, Limits, Request, Response, StatusCode, Wire};

fn answer(request: &Request) -> Response {
    match request.uri().path() {
        "/" => Response::new(StatusCode::OK, "hello\n"),
        _ => Response::new(StatusCode::NOT_FOUND, "no such page\n"),
    }
}

/// Each failure to read a request has its own status, such as 408 or 413.
fn refuse(error: &Error) -> Response {
    let status = StatusCode::from_u16(error.status_code()).unwrap_or(StatusCode::BAD_REQUEST);
    Response::new(status, format!("{error}\n"))
}

fn main() -> ExitCode {
    let Ok(listener) = TcpListener::bind("127.0.0.1:3000") else {
        http::log("port 3000 is taken");
        return ExitCode::FAILURE;
    };
    loop {
        let Ok((stream, _)) = listener.accept() else { continue };
        let mut reader = Buffered::new(Wire::new(stream));
        let Ok(mut writer) = reader.source().writer() else { continue };
        reader.source_mut().finish_within(Duration::from_secs(5));
        let mut response = match read_request(&mut reader, &Limits::new()) {
            Ok(request) => answer(&request),
            Err(error) => refuse(&error),
        };
        response.set_header("connection", "close");
        let _ = write_response(&mut writer, &response);
    }
}
```

It answers one visitor at a time, to keep the example short. For a real server, use [rattle-framework-axum](https://github.com/jtrefry/rattle-framework-axum). CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `Request`, `Response`, `Method`, `Uri`, `HeaderMap`, `StatusCode`, `Version` | The parts of an HTTP message |
| `read_request`, `read_response` | Reads one message from a connection, up to the `Limits` that you set |
| `read_request_start`, `read_request_body` | Reads a request in two steps. You can check who is calling, and how long the body is, before you read the body |
| `write_request`, `write_response` | Sends one message |
| `parse_request`, `parse_response`, `parse_request_head`, `parse_response_head` | The same for bytes that you already have |
| `Client` | Calls other servers with `get`, `post` and `send`. Only `http://` addresses work |
| `SetCookie`, `parse_cookies` | Creates and reads cookies. New cookies are secure by default |
| `ChunkWriter` | Sends a response in parts |
| `Wire`, `Buffered` | A connection, and a reader for it. In tests, the connection can be a piece of memory |
| `Channel`, `Wire::over` | The trait for another kind of connection that a server can use like a network connection. The compiler proves that no implementation panics |
| `Accept` | What a server asks to turn a new connection into an encrypted one |
| `Transport` | The trait to implement for another kind of connection, such as the encrypted one of [rattle-framework-tls](https://github.com/jtrefry/rattle-framework-tls). Use it with `Client::send_over` |

The names follow Rust's [`http`](https://docs.rs/http) and [`hyper`](https://docs.rs/hyper). The locks, threads and clocks of [rattle-framework-base](https://github.com/jtrefry/rattle-framework-base) are available here under the same names.

## What it protects you from

| A stranger sends | What happens |
|---|---|
| Headers or a body that never end | The request is refused. The limits are 8 KiB for headers and 1 MiB for the body, and you can change them |
| A request that arrives very slowly | It is refused with `408` when your time limit is over |
| A request with a `Transfer-Encoding` header | It is refused. Servers can disagree about where such a request ends, and attackers use that to hide a second request inside the first |

When your app calls another server, that server is a stranger too. The same limits apply to its answer. Many servers send an answer in chunks, because they don't know at the start how long it will be. `Client` puts the chunks together, and refuses an answer whose end isn't clear.

## Send a response in parts

Use `ChunkWriter` when the first part of a page is ready before the rest. The browser can show it right away.

```rust
let mut parts = ChunkWriter::start(wire, &head, Framing::Chunked)?;
parts.send(shell.as_bytes())?;
parts.send(slow_section().as_bytes())?;
parts.finish()?;
```

- Use `Framing::Chunked` for HTTP/1.1, which nearly every client speaks. For HTTP/1.0, use `Framing::UntilClose`, and close the connection afterwards.
- If something fails in the middle, drop the writer and close the connection. The browser can then tell that the response is incomplete.
- `ChunkWriter` removes any `Content-Length` and `Transfer-Encoding` headers that you set, because wrong ones would confuse the browser.

## Use a connection for something else

After a `101` response, a connection no longer speaks HTTP. Keep using the same `Buffered` reader, because it may already have received the first bytes that follow. [rattle-framework-websocket](https://github.com/jtrefry/rattle-framework-websocket) works this way.

## How do I add this library to my app?

You can add this library with the rattle-framework script, or you can set the app up by hand. Apps created with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) use the script and git submodules. A hand-built app clones this library and points Bazel at that folder. This library's module is `rattle_framework_http`.

### How do I add it with the script?

If you created your app with rattle-framework, the script adds this library and any other libraries that this one needs. Run this in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add http
```

### How do I add it by cloning the library?

If you set up your app by hand, clone this library next to the other libraries. Add this to `MODULE.bazel`, and add `@rattle_framework_http//:http` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_http")
local_path_override(
    module_name = "rattle_framework_http",
    path = "../rattle-framework-http",
)
```

This library uses `rattle-framework-base`. Add that library in the same way.

### Where are the shared clone and registry instructions?

[Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) has the shared instructions for cloning a library and for the unofficial community registry. Use those instructions when you set up an app by hand.

## Run the example yourself

You need x86-64 Linux, `git`, `curl`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. Put the compiler and the libraries next to each other in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
for name in base http; do git clone https://github.com/jtrefry/rattle-framework-$name; done

# Download the compiler, so that you do not have to build it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-framework-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

Then run the program above, and open <http://127.0.0.1:3000>:

```sh
cd rattle-framework-http
bazel run //:hello
```

The first build takes 10 minutes or more, because it also checks the proofs of Rattle's own library. Later builds are much faster.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its servers read every request with this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that `StatusCode::from_u16` takes the numbers from 100 to 599 and refuses all others. And it proves that every header that `HeaderMap` takes has a name of allowed characters only, and a value without line breaks, so a header can never add another header. A response that comes in chunks is never longer than your limit for the body, however many chunks there are. For everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.
- **Nothing here is encrypted.** To call `https://` addresses, use the client of [rattle-framework-tls](https://github.com/jtrefry/rattle-framework-tls), which is experimental. For visitors, put a proxy such as Caddy in front of your server to get HTTPS.
- **It speaks HTTP/1.1 only.** The client returns a response when all of it has arrived. It cannot show the parts of one as they come.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Stormcaller, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
