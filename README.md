# Vehicle Signal Workbench

Vehicle Signal Workbench (VSW) lets you process, explore, and compare large vehicle measurement recordings right in the browser, with all **processing done locally**.

It uses **dedicated Web Workers** for CSV ingestion, normalization, indexing, and viewport queries, with synchronized signal visualizations for analyzing vehicle behavior across reference and comparison recordings. Designed for large datasets, with deterministic processing, bounded memory usage, and efficient execution.

[Open the live workbench](https://vehicle-signal-workbench.vercel.app/)

https://github.com/user-attachments/assets/2393ad8c-06c6-466a-9d97-ac8b3db84b45

**iPhone SE (2020): 62.5 million data points.**

## The experiments

During ingestion, Safari was faster than Chrome, but its loading animation lagged noticeably. Disabling animation updates improved ingestion performance by **400–800 ms across both Safari and Chrome**.

## What is here

- Five related signals: Vehicle Speed, Engine RPM, Throttle Position, Brake Pressure, and Steering Angle.
- A shared **10 ms sampling cadence**, with a **35 ms phase offset** in the comparison recording.
- Deterministic comparison differences, including sensor bias, noise, and speed-sensor dropouts.
- Worker-based CSV ingestion, normalization, indexing, and viewport queries.
- Synchronized signal charts, zooming and panning, channel visibility, and channel-level analysis.
- Generated workloads of up to **10 million samples** per recording that run through the CSV ingestion pipeline.

## The Math

### Data-point count

Each recording contains 6.25 million timestamp rows. With five signals per timestamp:

$$6.25\text{M} \times 5 = 31.25\text{M data points}$$

Across the reference and comparison recordings:

$$2 \times 31.25\text{M} = 62.5\text{M data points}$$

### Sampling cadence

The recordings share a 10 ms sampling interval, equivalent to a sampling frequency of 100 Hz:

$$f_s = \frac{1}{0.01\text{ s}} = 100\text{ Hz}$$

The comparison recording is offset by 35 ms:

$$t_c = t_r + 35\text{ ms}$$

### Viewport envelope

Rendering every sample is unnecessary when the chart has far fewer horizontal pixels than data points. The tiered envelope index stores minimum and maximum values over progressively larger intervals. For each visible region, a query returns a compact min/max envelope sized to the chart's available width, preserving signal extrema while reducing the data sent to the renderer.

## How it is put together

The frontend is built with Next.js and React, with uPlot rendering three synchronized signal charts.

The ingestion pipeline includes the parser and normalization code, and the hosted demo uses generated recordings, which pass through the same CSV ingestion pipeline.

Ingestion and querying run in a dedicated Web Worker, keeping the UI thread free. Measurement data is held in **typed-array-backed structures**, and the UI requests the data needed for the current viewport.

Each channel uses a **tiered envelope index** for viewport queries and channel statistics. The index stores extrema and statistical aggregates. **Viewport queries** return a compact min/max envelope sized to the visible chart area.

## Run it

Requirements:

- Node.js `>=26.13.0`
- pnpm `>=12.0.0`

Install dependencies and start the development server:

```sh
pnpm install
pnpm dev
```

Build and run the production app:

```sh
pnpm build
pnpm start
```

## Checks and tests

```sh
pnpm lint
pnpm format:check
pnpm typecheck
pnpm test
```

Run the browser E2E suite:

```sh
pnpm test:e2e
```

The generated-workload performance scenarios are opt-in:

```sh
pnpm test:e2e:performance
pnpm test:e2e:performance:10m
```

These run against two generated recordings (1M and 10M samples each).

## Ingestion fixtures and sample generation

`tests/fixtures/` contains 18 functional CSV scenarios.

Regenerate the fixture corpus with:

```sh
pnpm fixtures:generate
```

The fixture integrity test checks that each leaf scenario has its expected metadata and reference/comparison CSV files. The `expected.json` files describe the intended behaviour for future ingestion-level regression tests.

To generate standalone sample CSVs:

```sh
pnpm samples:generate -- --rows 100000
```

By default, the files are written to `data/samples/generated/`. Use `--output-dir` to choose another destination.
