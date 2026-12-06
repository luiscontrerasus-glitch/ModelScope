# ModelScope

**See where a scientific model stops fitting the data.**

ModelScope is a browser-based workspace for comparing a baseline with measurements. Its linked plots, residuals, and source rows help students inspect whether disagreement is systematic and what the observations support.

[Open ModelScope](https://modelscope-ten.vercel.app/) · [Try the spring example](https://modelscope-ten.vercel.app/workspace?experiment=spring-hooke) · [Watch the demo](https://www.youtube.com/watch?v=M9WO1XN6phc) · [Methodology](docs/methodology.md) · [Release verification](docs/release-verification.md)

![ModelScope spring experiment with linked measurements and evidence](docs/submission/assets/04-spring-analysis.jpg)

**ImpactHack 2026** awarded ModelScope 2nd Place overall and Best Data & Analytics. [Devpost award record](https://devpost.com/software/modelscope-y1mr73)

## What you can investigate

| Example | Baseline |
| --- | --- |
| Spring extension | Hooke's law, with optional fitted offset |
| Pendulum period | Fixed small-angle approximation |
| Concentration and absorbance | Linear Beer–Lambert response |
| Sensor calibration | Linear response |

Built-in examples are synthetic educational datasets. You can also import local CSV, paste CSV/TSV, or enter measurements manually. Declare the baseline, units, and response scale before running an analysis. The workspace preserves original row order and links observations to plots and exportable evidence. [Experiment assumptions](docs/experiments.md) · [Custom-data guide](docs/custom-data.md)

## Method and architecture

```mermaid
flowchart LR
    A["Example or local measurements"] --> B["Validated rows and model assumptions"]
    B --> C["Browser-side deterministic analysis"]
    C --> D["Baseline, residuals, and hinge comparison"]
    D --> E["Evidence and reproducible JSON export"]
    E -.-> F["Optional Gemini explanation"]
```

The engine compares a baseline with a continuous hinge on the same observations. It penalizes additional parameters and candidate search, checks for sustained same-sign residuals, and repeats the diagnostic after leaving out the most influential residual. It distinguishes supported, ambiguous, none, and insufficient evidence. The transition sensitivity range describes nearby supported candidates and sampling resolution. It is not a confidence interval, and a detected departure does not identify a physical cause.

Deterministic TypeScript computes the results in browser memory. Optional Next.js server routes use Gemini for reviewed setup suggestions and explanations of existing findings. Raw measurements stay in the browser. Optional AI requests can contain descriptions, headers, or summary context. [Architecture diagram](docs/assets/architecture.svg) · [AI data flow and limits](docs/ai.md)

## Run and verify

Use Node.js 24.

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The deterministic workspace needs no API key.

```sh
npm test
npm run typecheck
npm run lint
npm run build
```

The archived release records 310 tests across 11 files, including exact analytical hinge checks, unit-conversion and irregular-grid checks, and the four built-in experiment families. These checks verify implementation behavior on analytical and synthetic cases. They do not establish a real-world false positive rate. The prototype supports one potential hinge and requires a defensible response scale. [Verification record](docs/release-verification.md) · [Committed numerical tests](tests/cac-scientific-audit.test.ts)

## Attribution

Luis Contreras directed ModelScope, with substantial OpenAI Codex assistance in implementation, debugging, testing, research, and documentation. Runtime Gemini assistance is optional and separately labeled. [Provider and development notes](docs/ai.md)
