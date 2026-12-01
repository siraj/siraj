# 👾 Siraj Razick | GNU/FOSS Developer | Founder, cloudgpu.io

```text
┌──────────────────────────────────────────────────────────────┐
│ SYSTEMS ENGINEER :: COMPILERS :: GRAPHICS :: OPEN SOURCE     │
└──────────────────────────────────────────────────────────────┘
```

Systems engineer and founder of cloudgpu.io. My work includes compilers, native runtimes, browser engines, desktop systems and distributed software.

I have worked on Mozilla, Chromium and WebKit. My early browser work began with KHTML.

I have been building software since the KDE 3/4 era, mostly in C and C++, with later work spanning Python, TypeScript, Go, Linux infrastructure, GPU workloads, and modern agent systems.

I build AI tools to assist humans, not to replace them — a tool should give you leverage over your own work, not take the understanding away from you. I also build tools and ways to liberate users from cloud subscriptions and the so-called "frontier model trap": the idea that you need someone else's biggest model, running in someone else's cloud, to get real work done. Most real work doesn't need that. It needs a model that fits the job, running on hardware you control, in software that keeps working when the subscription ends or the API changes underneath you. This is what I believe in, and it shapes what I choose to build.

**Hola** is the agentic runtime behind this work — a small C library with the agent loop, tool registry, and model providers, so an agent can run against a hosted API or a local model on your own machine. Tools load as native plugins, sessions stay on disk, and the coding and sysadmin agents I use daily are built on the same core.

**hola-cc** is a compiler for creating agents. You declare agents, skills, and tools in a small language, and it compiles them into a native executable with the runtime built in. The program says what the agent can do; the model decides which tools to call. What you ship is a binary you own, not a subscription.

For an enterprise, this is not ideology — it changes the economics and the risk profile:

- **Business data stays yours.** Code, documents, and customer information are processed on infrastructure you control. Nothing has to leave the building to get AI assistance, which makes compliance and confidentiality a property of the architecture, not a clause in a vendor agreement.
- **60–90% reduction in AI spend.** Right-sized models on your own hardware replace per-token frontier API bills and per-seat subscriptions. The cost becomes hardware you already budgeted for, not a meter that runs on every prompt.
- **Scale at your own rate.** Add capacity when the work demands it, on hardware you choose. No over-committing to cloud GPU reservations, no paying for idle capacity, no queueing behind someone else's rate limits.
- **No vendor lock-in or forced migrations.** When a provider deprecates a model, changes pricing, or alters an API overnight, your agents keep running. You upgrade on your schedule, not theirs.
- **Predictable latency and availability.** Inference runs next to your systems — no round trip to a distant region, no shared-tenant throttling, and it keeps working when the internet or the provider doesn't.
- **Auditability.** You can inspect the runtime, the tools an agent may call, and where every byte of data goes. That is a much shorter security review than "trust the black box."

`[ GITHUB ]` https://github.com/siraj  ·  `[ CLOUDGPU ]` https://cloudgpu.io  ·  `[ PLEXYDESK ]` https://github.com/plexydesk

---

## 🎮 What I work on

### 🤖 Compilers and native runtimes

My current work is [Hola-CC](https://github.com/cloudgpu/hola-cc), a programming language and compiler for AI applications, and Hola, a native C agent runtime.

```text
[ SOURCE ] → [ COMPILER ] → [ NATIVE RUNTIME ] → [ MODEL / TOOLS ]
```

The work includes:

* Compiler frontend and execution backends
* Native C runtime and tool execution
* Model Context Protocol (MCP)
* Local and remote inference
* CPU and GPU execution

The aim is to make software that can run on hardware controlled by its users without requiring a particular model provider.

### 🖥️ Systems and graphics

My strongest background is in systems software: desktop shells, display-server work, rendering, input, terminals, build systems, packaging, and platform integration.

```text
[ C/C++ ] [ WAYLAND ] [ X11/XWAYLAND ] [ QT ] [ GSTREAMER ] [ POSIX ]
```

Areas I have worked deeply in include:

* C and C++ systems programming
* Wayland and compositor architecture
* keyboard/input stacks
* text rendering and font shaping
* terminal emulation and PTY integration
* GPU-aware applications and runtime constraints
* Linux packaging and reproducible builds
* Qt, GStreamer, X11/Xwayland, browser-engine codebases

This work includes [PlexyDesk](https://plexydesk.com), which I started in 2007.

### 🌐 Browser engines and platform code

Earlier in my career I worked inside the codebases behind **WebKit, Google Chrome / Chromium, and Firefox / Gecko**.

```text
┌─ BROWSER SYSTEMS ────────────────────────────────────────────┐
│ rendering · input · graphics · APIs · platform integration   │
└──────────────────────────────────────────────────────────────┘
```

That experience was less about shipping a standalone browser and more about learning how browser engines are actually built: large C++ systems with rendering, layout, input, graphics, platform abstraction, API compatibility, performance constraints, and an enormous amount of cross-platform behaviour living in the same tree.

I worked in areas around browser APIs, rendering and compositing behaviour, UI/input handling, and platform integration. I deliberately keep the profile at that level rather than turning it into a list of individual patches.

The lasting skills from that period are still directly relevant to the work I do now:

* navigating and modifying very large C++ codebases
* understanding rendering and event pipelines end to end
* debugging behaviour that crosses framework, OS, and graphics boundaries
* maintaining compatibility across platforms and API layers
* working with mature review processes and upstream maintainers
* reasoning about performance-sensitive, user-visible systems

Browser-engine work was also an important bridge between my KDE years and the later display-server work. It reinforced my interest in the layers underneath applications: rendering, input, graphics, process boundaries, and platform plumbing.

### 💾 Fintech and production infrastructure

I spent several years working on regulated financial infrastructure and Bitcoin-related systems. That work involved production services where reliability, auditability, authentication, payments, cryptography, messaging, and deployment discipline mattered more than novelty.

It gave me long-term experience with:

* payment and settlement systems
* authentication and identity flows
* cryptographic service integration
* event-driven and message-based systems
* GraphQL and service APIs
* database migrations and operational tooling
* Docker-based deployment environments
* software that has to survive security review

I keep the internal architecture and implementation details of that work private, but the engineering discipline from it still shapes how I build systems today.

---

## 🕹️ Open-source roots

I started contributing to open source during the KDE 3 and KDE 4 transition.

### 🐧 KDE / Plasma

My early work included KDE desktop components, Plasma-related code, SVG-based UI experiments, desktop launchers, build fixes, and supporting libraries.

Projects from that period include **KBFX**, [Raptor / Plasmic-Raptor](https://github.com/siraj/raptor), [PlexyDesk](https://github.com/siraj/plexydesk), and upstream work across KDE repositories.

That period taught me most of the habits I still value: reading unfamiliar code, working inside large projects, taking review seriously, and fixing the layer underneath the visible bug.

### 🌍 Browser-engine contributions

I also contributed upstream work around **WebKit, Chromium / Google Chrome, and Firefox / Gecko**.

Rather than listing individual bugs or patches here, I prefer to describe the engineering experience it gave me: working inside mature browser stacks, understanding rendering and input paths, dealing with cross-platform behaviour, and getting changes through established upstream review processes.

For me, that period was where desktop systems work expanded into browser systems work; and where I became comfortable operating inside codebases large enough that no single person can hold the whole architecture in their head.

### 🔧 Other systems work

Over the years I have also worked on projects involving:

* GStreamer and QNX
* XMPP libraries and services
* parser and grammar experiments
* macOS I/O Kit
* Bitcoin infrastructure
* Linux desktop tooling
* GPU utilities
* native hardware-control software

---

## 🧩 Selected public work

### 🤖 Hola and Hola-CC

[Hola-CC](https://github.com/cloudgpu/hola-cc) is my current compiler project. Hola is the associated native C agent runtime. My focus is native execution, model portability and local computing.

### 🖥️ PlexyDesk

[PlexyDesk](https://github.com/plexydesk) is a desktop systems project dating back to my KDE years.

My work there has included areas such as input, rendering, terminal behaviour, GPU/runtime management, desktop utilities, launcher behaviour, Xwayland integration, and keeping the environment reproducible.

The interesting part for me is not any single feature. It is the interaction between all of them: input, rendering, process management, memory, latency, compatibility, and user-visible behaviour all meet in the same place.

### ☎️ GoogleVoice

[GoogleVoice](https://github.com/siraj/GoogleVoice) is an older C++ project from a very different era of the web. It involved building a native interface around a service that did not offer the kind of official integration surface developers would expect today.

### 🎮 MacQuake

[MacQuake](https://github.com/plexydesk/MacQuake) is a native port of id Software's Quake to Apple Silicon macOS, written in clean C and Objective-C with no SDL or emulation layers.

It keeps the original 8-bit software renderer and uses a lightweight Metal blitter for palette lookup and display, wrapped in a Cocoa launcher that handles game data setup and one-click play. The port also fixes a 64-bit QuakeC string truncation bug that crashes most naive Quake ports on modern hardware.

### ⚡ cloudgpu.io

[cloudgpu.io](https://cloudgpu.io) is where I am exploring GPU infrastructure, AI tooling, and agent systems.

I am especially interested in reducing the amount of framework machinery between a model and the system it is supposed to operate.

---

## 🧠 Core stack

```text
┌──────────── SYSTEMS ────────────┬──────────── SERVICES ────────────┐
│ C · C++ · Linux · Wayland       │ Python · TypeScript · Go         │
│ Qt · X11/Xwayland · GStreamer   │ PostgreSQL · GraphQL · REST      │
├──────────── INFRA ──────────────┼──────────── AGENTS ──────────────┤
│ Docker · CI/CD · packaging      │ tool calling · RAG · inference   │
│ GPU runtimes · serverless       │ context · local/remote models    │
└─────────────────────────────────┴──────────────────────────────────┘
```

I am comfortable moving between low-level and product-level work. A typical project can take me from debugging a rendering or process issue to designing an API, writing a CLI, packaging a release, or building the interface around it.


---

## 🚀 Current interests

```text
[01] compiler engineering and native runtimes
[02] local model execution and tool integration
[03] GPU-backed applications and inference
[04] Wayland and desktop-system engineering
[05] terminal-first tools
[06] small infrastructure products
```

I still enjoy the same class of problem I started with: software sitting close enough to the system that the abstractions eventually run out.

```text
╔══════════════════════════════════════════════════════════════╗
║                    CONTINUE?  [Y] / [N]                      ║
╚══════════════════════════════════════════════════════════════╝
```
