# Try Sutra

You need Docker with Compose v2. You don't need Go or a cloud account for the demo.

1. Follow the [quickstart](https://github.com/debrajrout/sutra#run-your-first-workflow). It starts Sutra and PostgreSQL and runs one order.
2. Open the console and find the order. You'll see each step and how long it took.
3. From a checkout of main with Python 3.10+ and Docker Compose v2, try a restart. [This example](https://github.com/debrajrout/sutra#restart-a-real-worker) kills the worker halfway, and you can watch the order carry on.

Prefer not to install anything? [Stop a worker in your browser](https://debrajrout.github.io/sutra/#what-happens-if-the-worker-stops).

## What success looks like

Look for `shipped TRK-` in the hello output. In the local console, select `default` and search for the printed order ID. The demo worker exits after one order. Run `docker compose run --rm hello` for another. From the directory containing the quickstart Compose file, `docker compose down` stops the stack and keeps its named database volume.

The restart script creates its own temporary stack. Look for the same run ID before and after the worker stops, then `TRK-demo`. It cleans up its own database on exit.

## Then what?

- [Try five patterns](https://github.com/debrajrout/sutra/tree/main/examples/patterns) with local stand-ins for payments, webhooks and other services.

- Build something small with a [recipe](https://github.com/debrajrout/sutra/blob/main/docs/guides/recipes.md).
- Check [when Sutra fits and when it doesn't](https://github.com/debrajrout/sutra/blob/main/docs/guides/when-to-use-sutra.md).
- Tell us [where you got stuck](https://github.com/debrajrout/sutra/issues/40). That really helps.
