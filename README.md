<div align="center">

# OpenRollout

### The open runtime and protocol for interactive world models.

**One interface for generative worlds across video, 3D, multimodal simulation, agents, and physical AI.**

![Status](https://img.shields.io/badge/status-design_preview-6b7280)
![World Models](https://img.shields.io/badge/world_models-open_protocol-334155)

</div>

> **World models should be as easy to build on as language models.**

OpenRollout is an open, application-facing runtime and protocol for interacting with world models. It aims to give applications, agents, and robots a consistent way to work with observations, actions, sessions, streaming, recording, and replay across different model backends.

> [!IMPORTANT]
> OpenRollout is currently in the design and prototyping stage. The protocol and API are expected to evolve rapidly before the first stable release.

## From `generate()` to `step()`

Generative AI traditionally turns a prompt into an output. A world model maintains an interactive loop:

```text
Observation -> Action -> World Transition -> Observation
```

Today, world models expose different observation formats, action spaces, state representations, temporal semantics, and session APIs. OpenRollout explores a shared interface between applications and those models:

```text
Applications / Agents / Robots
              |
         OpenRollout
              |
        World Protocol
              |
       Backend Adapters
              |
     Different World Models
```

**Build once. Run on any world model.**

## Design preview

The protocol starts with six core concepts:

- `World`
- `WorldSpec`
- `WorldObservation`
- `WorldAction`
- `WorldSession`
- `WorldEpisode`

```python
from openrollout import World

world = World("provider/model")

observation = world.reset(
    prompt="A rainy street in Tokyo at night"
)

observation = world.step(
    action={"motion": {"forward": 1.0}}
)
```

_Design preview — API subject to change. This example is not yet implemented._

OpenRollout describes backend capabilities instead of forcing every world model into one representation. Capability negotiation is intended to make differences in vision, audio, spatial data, semantics, state, and supported controls explicit.

## World types

| World type | Typical outputs | Typical controls |
| --- | --- | --- |
| Interactive video | Video / RGB | Camera / motion |
| Multimodal world | Video / audio / language | Multimodal actions |
| Persistent 3D world | Geometry / depth / 3DGS | Navigation / scene interaction |
| Physical world | State / trajectory / sensors | Embodied actions |
| Agent environment | Structured observations | Semantic actions |

## Architecture

```mermaid
flowchart TD
    A[Applications · Agents · Robots] --> B[OpenRollout SDK]
    B --> C[World Protocol]
    C --> S[Sessions]
    C --> X[Actions]
    C --> O[Observations]
    S --> D[Backend Adapter]
    X --> D
    O --> D
    D --> V[Video World]
    D --> T[3D World Model]
    D --> P[Physical Model]
```

OpenRollout is complementary to model-serving and inference systems. It defines the application-facing interaction layer, not a GPU execution engine.

## What OpenRollout is — and is not

| OpenRollout is | OpenRollout is not |
| --- | --- |
| World interaction protocol | Foundation model |
| Runtime abstraction | CUDA inference engine |
| Common application SDK | Training framework |
| Backend adapter layer | Model repository |
| Session and interaction layer | Single world representation |
| Record and replay foundation | Video generation UI |

## Design principles

- **Model agnostic:** applications depend on capabilities rather than concrete models.
- **Multimodal native:** vision, audio, spatial, semantic, and action data are first-class.
- **Stateful:** world interaction is an evolving session, not independent generation.
- **Streaming first:** the protocol should support real-time and autoregressive worlds.
- **Inspectable and replayable:** interactions should be serializable and debuggable.
- **Extensible:** backends may expose additional capabilities without fragmenting the core.

## Roadmap

- [ ] Protocol preview
- [ ] Reference SDK skeleton
- [ ] First backend adapter
- [ ] Record and replay
- [ ] Multi-backend interoperability

The initial focus is the protocol boundary and developer experience. Real model backends, remote runtimes, and interactive tooling will follow only after the interfaces have been validated.

## Why “Rollout”?

In reinforcement learning, planning, agents, and world models, a rollout is a trajectory that advances from a state through actions into possible future states.

> **A world model is valuable because it can roll the world forward.**

---

The future of generative AI is not just content.

It is worlds you can interact with.

**OpenRollout — an open interface to imagined futures.**
