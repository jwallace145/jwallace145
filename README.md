# Jimmy Wallace

**Software engineer with a love of math, machine learning, and AI · Founder of [JWall Engineering](https://github.com/JWall-Engineering)**

## About

Hey, I'm Jimmy 👋

I'm a software engineer with six years of experience building cloud platforms and backend services at companies like:

* [Charter Communications](https://corporate.charter.com/) — Leading the design and development of Charter's managed Databricks platform, built from the ground up to give teams governed access to a petabyte-scale data lake.
* [Amazon Web Services](https://aws.amazon.com/) — Worked on EC2's metering service, tracking instance and host usage worldwide with 99.999% accuracy to produce the records AWS bills from.
* [Capital One](https://www.capitalone.com/) — Helped build the pipeline that became Capital One's standard for deploying services on AWS Fargate.

Outside of work, everything I build lives under [**JWall Engineering**](https://github.com/JWall-Engineering), the parent organization that owns and manages all of my projects. Each one has its story and its stack at [jwall.engineering](https://jwall.engineering).

## What I'm building

### [JWall Engineering](https://github.com/JWall-Engineering) — the parent organization

Each major project lives in its own GitHub organization, and JWall Engineering owns and manages them all. Their cloud infrastructure is managed in one place, the [JWall Engineering platform](https://github.com/JWall-Engineering/platform). It runs on JAWS as its first customer, across AWS and Databricks today, with more clouds to come.

### [JAWS](https://github.com/Jaws-Platform) — a managed cloud infrastructure platform

JAWS is the platform underneath everything I run in the cloud: static sites, Lichess bots, spot and GPU research jobs, and Databricks workspaces on Unity Catalog, all in a multi-account AWS Organization with SSO and no IAM users. Each project declares what it needs in one YAML file, and a Python CLI turns it into Terraform built from open-source module families published to the [Terraform Registry](https://registry.terraform.io/namespaces/Jaws-Platform). Project repositories keep no Terraform of their own: reusable workflows give them plan comments, per-PR previews, and OIDC-scoped releases.

### [Braveheart](https://github.com/Braveheart-Chess) — a chess engine

A UCI chess engine in Rust: a heavily optimized alpha-beta search paired with an NNUE evaluator trained on 3.2 billion positions, all from games Braveheart has played against itself. Every change has to earn its merge: CI benchmarks speed and search efficiency against bars that only rise, and changes ship only after passing SPRT gates for Elo. It's rated about 3,170 Elo on a Stockfish-calibrated ladder and plays live as a [Lichess bot](https://lichess.org/@/jwallace145), on infrastructure from JAWS. Named for the Scotch Opening and my ancestor William Wallace.

### [Pi](https://github.com/Pi-Mathematical-Reasoning) — mathematical reasoning

Can a model small enough to run on a laptop beat frontier models at math? Pi is my experiment to find out: benchmark an open-weight model (Qwen3 14B) on MATH-500 answers and miniF2F proofs, fine-tune it hard on math, then benchmark it again against its original checkpoint and larger models. Every run is pinned and resumable, and every proof comes back as a Lean 4 file checked independently, so correctness never rests on the model's word.

I also keep the [CS Survival Guide](https://survival-guide.jwall.engineering/), a field guide to computer science fundamentals, with its companion Python library on [PyPI](https://pypi.org/project/cs-survival-kit/).

## Tech I reach for

- **Backend** — Python, Go, Java, TypeScript (Node), Rust
- **Frontend** — React, Next.js
- **Infrastructure** — AWS, Terraform, Docker, Kubernetes, Databricks

## Beyond the keyboard

When I'm not coding, I'm usually lifting, running, or out on a hike — I'm a big fitness enthusiast. The rest of my time goes to playing electric guitar (the blues, mostly), reading, and digging into philosophy when I can.

## Let's connect

Always happy to chat — about code, lifting, music, philosophy, or whatever you're building.

- **Website** — [jwall.engineering](https://jwall.engineering)
- **Email** — [jimmy.wallace145@gmail.com](mailto:jimmy.wallace145@gmail.com)
- **GitHub** — [@jwallace145](https://github.com/jwallace145)
- **LinkedIn** — [Jimmy Wallace](https://www.linkedin.com/in/jimmy-wallace-436143149/)

