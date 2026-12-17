# Zerg Studio

Local-first desktop command center for Zerg Coding.

Zerg Studio is the human control surface. It connects existing AI runtimes to local orchestration, workspace isolation, observability, resource governance, and feedback workflows. It is not a model provider and must not require a hosted backend.

## Intended capabilities

Project workspace; provider/runtime connections; task and swarm command interface; human approval, pause, redirect, cancellation, termination; worker/dependency visualization; budgets; patch review; evidence inspection; feedback/playtest; checkpoints and recovery.

## Packaging targets

Windows installer and portable distribution, macOS DMG, Linux AppImage.

## Lightweight architecture

Delegate inference to user-selected runtimes. No local LLM is required. Local state must be inspectable and exportable. Network connections are explicit and user-controlled.

**Status:** product architecture proposal. No installable application or release is claimed.