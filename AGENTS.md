# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it. The [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md) are there too.
- Develop on the Linux VM. Build and run there.
- Work on a branch. Commit and push only when asked.
- One change at a time.
- Follow the `http` and `hyper` crates as the design guide.
- Keep this library minimal. Leave names and layout ready to grow.
- Use the Rust dialect and Bazel. Start each file with `SPDX-License-Identifier: MIT`. Put no copyright notice of our own on anything, and keep every notice of an outside project.
- Return `Result` from parse and IO.
- Bound header and body reads.
- **An answer that can't have a body gets no length and no body,** such as `204` and `304`. Test the bytes that are sent, not only the `Response`.
- A host can have several addresses. Try each of them, all within one time limit. A test has a first address where nobody listens.
- A number that is only valid within limits has a contract for both answers: when it is taken, and when it is refused. `StatusCode::from_u16` is the model.
- **No header can hold a line break.** `HeaderMap::append` and `insert` have contracts for this, with the rules in `specs/Lib.antt`. Only these two may add to `entries`. If they refuse a header, they change nothing.
- **A header that decides where a request goes, or where it ends, is refused if it is there twice.** Two programs that each use another one would not agree.
- **A response whose chunks were put together has no `Transfer-Encoding` header any more.** Whoever passes it on would otherwise send a body that the next reader cuts at the wrong place.
- Write unit tests and IO tests. A change is done when `bazel test` passes.
- Point the README at [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api).
- Local Bazel builds use sibling clones under the parent folder. Publish with a git tag.
