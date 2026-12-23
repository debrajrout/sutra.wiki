# Your first contribution

Choose an [unassigned starter issue](https://github.com/debrajrout/sutra/issues?q=is%3Aissue+is%3Aopen+no%3Aassignee+label%3A%22good+first+issue%22). Check for an existing pull request or a recent comment first. For a small fix, say what you plan to change and start a branch. For a change to replay, scheduling, a schema or a public API, agree on the design in the issue before writing code.

## A worked example

Suppose you pick [countdown formatting](https://github.com/debrajrout/sutra/issues/69). The UI displays time left until a workflow wakes up. The useful question is what it shows one millisecond before a minute and exactly at a minute.

1. [Fork Sutra](https://github.com/debrajrout/sutra/fork), clone your fork and open the checkout. Start from current upstream main.
2. Run the existing tests first. This example needs a recent Node 22 with TypeScript support or Node 24.

```sh
git switch -c test/countdown-boundaries
cd web
node --test tests/diagnostics.test.mjs
```

3. Read [formatCountdown](https://github.com/debrajrout/sutra/blob/main/web/src/lib/format.ts). Add cases beside the existing assertions. Use fixed values so the test runs the same way tomorrow.
4. Run the same command again. Review the diff from the repository root.

```sh
cd ..
git diff --check
git diff -- web/tests/diagnostics.test.mjs
```

5. Commit only the files for this change and push your branch to your fork. Open a pull request against `debrajrout/sutra:main`. Describe which boundary was missing and the command you ran. Use `Closes #69` only if the change completes that issue.

## During review

If a test fails on one platform, share the version and first relevant error. Redact tokens and customer data. If you need help, ask in the issue or open a draft PR. If you stop working on it, leave a note so someone else can pick it up.

[Testing by area](Testing-your-change) · [Contribution guidelines](https://github.com/debrajrout/sutra/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/debrajrout/sutra/blob/main/CODE_OF_CONDUCT.md)
