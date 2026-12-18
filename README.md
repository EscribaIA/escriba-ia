# Escriba IA · Claude Code skills to document your projects (English + Español)

Ready-to-install skills for [Claude Code](https://claude.com/claude-code) that read your actual code and write the documentation there's never time for.

This repository has **one free skill** so you can try the approach. The full kit has 7.

*[Versión en español más abajo](#español)*

## Free skill: `decision-records`

Records your technical decisions as **ADRs** (Architecture Decision Records): context, options considered, decision, accepted trade-offs and status. It numbers them, keeps an index and links decisions that supersede older ones.

Six months from now you'll know exactly **why** you chose each thing.

**Ask for it like this:**

```
Document why we chose PostgreSQL over MongoDB
```

```
Record the decision to use a queue for the payment webhooks
```

Claude creates `docs/decisions/0001-use-postgresql-instead-of-mongodb.md` and updates the index.

## Example output

For the request *"Record the decision to use a queue for the payment webhooks"*, on a fictional e-commerce project, the skill produced this (excerpt):

> **0003. Use a queue to process payment webhooks**
>
> **Status:** Accepted · **Date:** 2026-11-18
>
> **Context:** the payment gateway expects a `200` in under 5 seconds. At peak times processing takes 6 to 9 seconds, the gateway retries and payments get applied twice.
>
> **Decision:** the endpoint verifies the signature, queues the event and returns `200`. A worker processes each event idempotently using the gateway's event `id`.
>
> **Accepted costs:** one more service to run, orders showing "pending" for a few seconds, and more complex integration tests.

The full example is in Spanish, because it was generated in a Spanish conversation (the skill answers in the language you talk to it in): [the ADR](ejemplos/docs/decisiones/0003-usar-cola-para-procesar-webhooks-de-pago.md) and [the index](ejemplos/docs/decisiones/README.md), where the previous decision is marked as superseded instead of deleted.

## Install (1 minute)

**Windows (PowerShell):**

```powershell
git clone https://github.com/EscribaIA/escriba-ia.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force ".\escriba-ia\en\skills\*" "$HOME\.claude\skills\"
```

**macOS / Linux:**

```bash
git clone https://github.com/EscribaIA/escriba-ia.git
mkdir -p ~/.claude/skills
cp -R ./escriba-ia/en/skills/* ~/.claude/skills/
```

Open a new Claude Code session and type `/decision-records`, or just ask Claude to document a decision. The skill answers in the language you talk to it in.

Prefer the instructions in Spanish? Install `es/skills` instead of `en/skills` (don't install both).

## Found it useful? The full kit has 7 skills

| Skill | What it does |
|---|---|
| `architecture-diagrams` | Mermaid diagrams from the code: context, C4, sequence, entity-relationship, deployment |
| `readme-pro` | A complete README with every command verified against the repository |
| `api-docs` | API reference: endpoints, curl examples, errors, webhooks and OpenAPI |
| `progress-report` | Weekly or monthly report in business language, from git |
| `decision-records` | This same skill |
| `dev-onboarding` | A guide so a new dev can run the project on day one |
| `security-checkup` | Security review of the whole project in plain language: what's good, what's missing and what to change, by urgency |

Tested on a real .NET API with 127 endpoints: it documented all of them without inventing a single route or copying secrets.

It comes as two Claude Code plugins, one in English and one in Spanish.

**👉 [Get the full Escriba IA kit](https://roaventure26.gumroad.com/l/escriba-ia)** · USD 10 one-time payment, no subscription. Unlimited projects, free updates.

More at [escribaia.com](https://escribaia.com) · Contact: info@escribaia.com

---

## Español

**Escriba IA** son skills listas para instalar en Claude Code que leen tu código real y escriben la documentación que nunca hay tiempo de hacer. Este repositorio trae **una skill gratis** para que pruebes el método, en español (`es/skills/decision-arquitectura`) y en inglés (`en/skills/decision-records`).

### Skill gratis: `decision-arquitectura`

Registra tus decisiones técnicas como **ADR**: contexto, opciones evaluadas, decisión, costos aceptados y estado. Los numera, mantiene un índice y, cuando una decisión cambia, marca la anterior como reemplazada en vez de borrarla.

**Pídela así:**

```
Documenta por qué elegimos PostgreSQL en vez de MongoDB
```

Claude crea `docs/decisiones/0001-usar-postgresql-en-vez-de-mongodb.md` y actualiza el índice. Mira un ejemplo completo en [ejemplos/docs/decisiones](ejemplos/docs/decisiones/README.md).

### Instalación (1 minuto)

**Windows (PowerShell):**

```powershell
git clone https://github.com/EscribaIA/escriba-ia.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force ".\escriba-ia\es\skills\*" "$HOME\.claude\skills\"
```

**macOS / Linux:**

```bash
git clone https://github.com/EscribaIA/escriba-ia.git
mkdir -p ~/.claude/skills
cp -R ./escriba-ia/es/skills/* ~/.claude/skills/
```

Abre una sesión nueva de Claude Code y escribe `/decision-arquitectura`, o simplemente pide que documentes una decisión. Instala solo una carpeta de idioma, no las dos.

### El kit completo

Trae 7 skills: diagramas de arquitectura, README, documentación de API, informe de avance, registro de decisiones, guía de onboarding y una revisión de seguridad en lenguaje sencillo. Viene como dos plugins de Claude Code, uno en español y otro en inglés.

**👉 [Obtener Escriba IA completo](https://roaventure26.gumroad.com/l/escriba-ia)** · USD 10 en un solo pago, sin mensualidad. Proyectos ilimitados, actualizaciones gratis.

Más información: [escribaia.com](https://escribaia.com) · Contacto: info@escribaia.com

---

This repo is MIT licensed (see `LICENSE`); the full kit has its own license. · Licencia de este repositorio: MIT; el kit completo tiene su propia licencia.

Claude and Claude Code are trademarks of Anthropic. Escriba IA is an independent project. · Claude y Claude Code son marcas de Anthropic. Escriba IA es un proyecto independiente.
