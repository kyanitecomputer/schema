# schema

The messages that Kyanite devices, their web UI and their helper processors exchange, as
[Protocol Buffers](https://protobuf.dev). Go, TypeScript and Rust code is generated from the
same definitions and checked in, so users of it don't need the tools.

> **Experimental.** CI rejects changes that break the wire format, but the schema is young.

| Language | Import | Used by |
|---|---|---|
| Go | `src.kyanite.computer/schema/gen/go` | [Cairn](https://github.com/kyanitecomputer/cairn), [Vein](https://github.com/kyanitecomputer/vein), [core](https://github.com/kyanitecomputer/core) |
| TypeScript | `@kyanite/schema`, from `gen/ts` | [facet](https://github.com/kyanitecomputer/facet) |
| Rust | `kyanite-schema`, from `gen/rust` | firmware of the helper processors |

## Change it

The definitions are in `schema/v1`. You need [buf](https://buf.build) and a network
connection, as the generators run remotely:

```sh
buf format -w
buf lint
buf generate
```

Commit the change and the generated code together. Rules for values, such as a maximum
length, belong in the `.proto` file as
[protovalidate](https://github.com/bufbuild/protovalidate) options, so that every language
checks the same.

## Contributing

The [contributing guide](https://github.com/kyanitecomputer/.github/blob/main/CONTRIBUTING.md) applies to all Kyanite repositories.
Working with an LLM? [AGENTS.md](AGENTS.md) is written for it, and
[Using LLMs](https://github.com/kyanitecomputer/.github/blob/main/CONTRIBUTING.md#using-llms) has the
rules. Please report vulnerabilities [in private](https://github.com/kyanitecomputer/.github/blob/main/SECURITY.md).

## License

[Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your option.
