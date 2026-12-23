# Sutra in other languages

Workflows are written in Go today. The server speaks HTTP and JSON, so other languages can join in.

| Size | What you'd build | A good test that it works |
| --- | --- | --- |
| Small | A client that starts workflows and reads results | Drop the connection during a start. The work still runs only once. |
| Medium | A worker that runs single steps for a Go workflow | Kill it halfway. Another worker finishes the step. |
| Large | A full SDK for writing whole workflows | Restart it anywhere. It makes the same decisions again. |

Start small. Even a client is useful by itself.

- [All the open language issues, in one place](https://github.com/debrajrout/sutra/issues/38)
- [The HTTP API](https://github.com/debrajrout/sutra/blob/main/docs/reference/http-api.md)
- [Which language should come next? Tell us](https://github.com/debrajrout/sutra/discussions/53)

## Started one?

Add it to [Community projects](Community-projects), or ask us to in Discussions.
