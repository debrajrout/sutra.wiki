# Testing your change

Start at the repository root unless a row names a directory. Choose a check that exercises the behavior you changed. Sutra has separate Go modules, so a root test alone misses the SDK and MCP server.

| Change | First check | What to look for |
| --- | --- | --- |
| Markdown in the repository | `python3 scripts/check-docs.py` | Follow new external links manually. The script checks relative file paths. |
| Go examples | `go test ./examples/patterns` | Local provider fixtures run without a server. The [workflow demo](https://github.com/debrajrout/sutra/tree/main/examples/patterns) also needs a disposable stack. |
| SDK | `go -C sdk test ./...` | Reproduce the issue with synthetic inputs. Include replay coverage for changes to decisions. |
| MCP | `go -C mcp test ./...` | Check the returned fields as well as the row count. See the [MCP guide](https://github.com/debrajrout/sutra/tree/main/mcp) for smoke tests. |
| Console formatting | In `web` run `node --test tests/diagnostics.test.mjs` | Include boundaries and invalid values. Use `npm test` for the wider console suite. |
| Failover dashboard | In `test/failover/dashboard` run `python -m unittest test_dashboard` | These tests use temporary files. They do not start a live database trial. |

On Windows, use `py -3` if Python runs through the launcher. For a race check use a supported Go toolchain with CGO and a C compiler. Follow the [review checklist](https://github.com/debrajrout/sutra/blob/main/CONTRIBUTING.md) for the wider checks that apply to your change.

## What to include in a pull request

Describe the old behavior, the expected result and the smallest input that demonstrates the difference. List commands you actually ran, platform details for environment-specific failures and anything you could not verify. For a visual change include a screenshot with synthetic data.

Use an isolated setup for integration tests. `make e2e` deliberately interrupts workers, servers and databases. Read [the test guide](https://github.com/debrajrout/sutra/blob/main/docs/testing/README.md) first.
