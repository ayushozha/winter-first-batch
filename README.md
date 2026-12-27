# First Batch

Choose the morning bake from two demand scenarios, then find the forecast where another tray becomes worthwhile.

[Open First Batch](https://winterlabs.srv1165436.hstgr.cloud/first-batch/) · [Watch the 48-second film](https://winterlabs.srv1165436.hstgr.cloud/first-batch/watch.html) · [Read the project notes](projects/first-batch/README.md)

[![First Batch film poster](projects/first-batch/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/first-batch/watch.html)

Built for [Global Mathematical Modeling & Innovation Challenge](https://gil-math-modeling.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/first-batch/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/first-batch/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py first-batch
```

To test the hosted app and film playback, run `python test/flows.py first-batch --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/first-batch/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/first-batch/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/first-batch) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/first-batch.mp4) or read the [captions](projects/first-batch/captions.vtt). The film’s SHA-256 digest is `697ae46fe290f514ec2232f73611e17bb4f38052422f5d24f90c499fd4516e54`.
