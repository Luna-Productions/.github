<div align="center">

<img src="https://raw.githubusercontent.com/Luna-Productions/luna-docs/main/public/brand/luna-mark.svg" width="64" height="64" alt="Luna Productions">

# Luna Productions

**Building the Luna Ecosystem: artificial intelligence, systems software, and the tools around them.**

[Documentation](https://luna-productions.github.io/luna-docs/) &nbsp;·&nbsp;
[Projects](https://luna-productions.github.io/luna-docs/#/projects) &nbsp;·&nbsp;
[Luna Learn](https://luna-learn.pages.dev/) &nbsp;·&nbsp;
[Contributing](https://luna-productions.github.io/luna-docs/#/contributing)

[![Luna Learn CI](https://github.com/Luna-Productions/Luna-learn/actions/workflows/ci.yml/badge.svg)](https://github.com/Luna-Productions/Luna-learn/actions/workflows/ci.yml)
[![AvanT CI](https://github.com/Luna-Productions/AvanT-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/Luna-Productions/AvanT-framework/actions/workflows/ci.yml)

</div>

---

Luna Productions is a parent company, not a product. Two divisions sit under it,
each with a different remit, and Luna Productions also runs its own projects.
Each project reports its own status.

| Division | Remit |
| --- | --- |
| **Neko AI** | Artificial intelligence — AvanT, the Neko Code training programme, Luna 1 |
| **Anviluna** | Developer tools |

| Own project | Remit |
| --- | --- |
| **Moon platform** | The MoonLn runtime and the Luna Script language |
| **Luna Learn** | Education — a documentation library, in books and chapters, so people can learn the ecosystem |

```mermaid
graph TD
  LP["Luna Productions"]

  subgraph divisions["Divisions"]
    Neko["Neko AI"]
    Anvil["Anviluna"]
  end

  subgraph own["Luna Productions' own projects"]
    Moon["Moon platform"]
    Learn["Luna Learn"]
  end

  LP --> Neko
  LP --> Anvil
  LP --> Moon
  LP --> Learn

  Neko --> AvanT["AvanT · C++20"]
  Neko --> NCT["Neko Code training · Python"]
  Neko --> Luna1["Luna 1 · private"]

  Moon --> MoonLn["MoonLn · Rust"]
  Moon --> LS["Luna Script · paused"]

  Learn --> LL["Luna Learn · books and chapters"]
  Learn --> Docs["Luna Docs"]

  LS -. "built on" .-> MoonLn
```

## Projects

| Project | What it is | Stack | Status |
| --- | --- | --- | --- |
| [**AvanT**](https://github.com/Luna-Productions/AvanT-framework) | Artificial computational architecture construction framework. Discovers the capacity a host actually has, then composes software-defined CPUs, memory spaces and interconnects over it. | C++20 | `0.3.0` · development |
| [**MoonLn**](https://github.com/Luna-Productions/MoonLn-Runtime) | Central runtime of the Moon ecosystem. Loads compiled modules, manages their memory, and exposes one stable boundary through a C ABI. | Rust | Phase 2 · development |
| [**Luna Script**](https://github.com/Luna-Productions/lunasc) | A language built on the MoonLn runtime, not inside it. | Language design | paused |
| [**Neko Code — Training**](https://github.com/Luna-Productions/neko-code-training) | Specification and data tooling for a software engineering model. | Python | development |
| [**Luna Learn**](https://luna-learn.pages.dev/) | Documentation library: three books, nine written chapters, React front end and .NET API. | TypeScript · C# | development |
| [**Luna Docs**](https://github.com/Luna-Productions/luna-docs) | Company and ecosystem documentation, published on GitHub Pages. | React · TypeScript | shipped |

Luna 1 is private work under Neko AI: there is no public repository and no
public model weights. That is deliberate, not a missing link.

Anviluna currently has no public repository. That is the state of the division,
not an omission — its work is published when it exists.

## How status is reported

| Status | Meaning |
| --- | --- |
| **Shipped** | Built, tested and published. |
| **Development** | Implemented in part, tested where it exists. |
| **Paused** | Deliberately not under construction. |
| **Private** | Work that is not public yet. |

Planned work is not described as delivered. Where a capability is unavailable — physical GPUs in
AvanT, a Luna Script compiler, model weights in Luna 1 — the documentation says so rather than
implying otherwise.

## Getting started

- Read the [documentation](https://luna-productions.github.io/luna-docs/) for the company, the
  divisions and every project.
- Work through [Luna Learn](https://luna-learn.pages.dev/) for a guided tour of the
  architecture.
- Check each repository's README for build instructions and its current limits.

## Contact

- Documentation: <https://luna-productions.github.io/luna-docs/>
- Email: <Lunaproductions.soft@gmail.com>
