# A quick tour of the code

Follow one order through Sutra, and you'll see most of the code.

1. Your app asks to start a workflow. The request arrives in `internal/api`.
2. `internal/engine` decides what should happen.
3. `internal/store` saves it in PostgreSQL. Look here for the persistence queries.
4. A worker asks for work and gets the task. That's `sdk/worker.go`.
5. The worker runs your function and sends back the next steps. See `sdk/workflow.go`.
6. Each result is saved, and the loop repeats until the workflow ends.

What if a worker dies? `internal/reaper` notices that its time ran out and gives the task to another one.

| Folder | What's inside |
| --- | --- |
| `sdk` | What Go developers import |
| `internal` | The server |
| `web` | The console, in React |
| `mcp` | Lets AI tools look at workflows |
| `migrations` | Database changes |
| `test` | End-to-end and load tests |
| `examples` | Small programs you can run |

Follow the [order example](https://github.com/debrajrout/sutra/blob/main/examples/hello/main.go) into the [worker](https://github.com/debrajrout/sutra/blob/main/sdk/worker.go) or inspect the [server API](https://github.com/debrajrout/sutra/tree/main/internal/api). Before changing a public type, check the consumers in the other Go modules with `git ls-files '*go.mod'`.

[Choose a test](Testing-your-change) · [Explore recovery](Reliability-and-recovery)

Read [how Sutra works](https://debrajrout.github.io/sutra/guides/how-sutra-works/) and the [design decisions](https://github.com/debrajrout/sutra/tree/main/docs/decisions).
