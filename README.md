# Escriba IA · Skills de Claude Code para documentar proyectos (español + English)

Skills listas para instalar en [Claude Code](https://claude.com/claude-code) que leen tu código real y escriben la documentación que nunca hay tiempo de hacer.

Este repositorio trae **una skill gratis** para que pruebes el método. El kit completo trae 7.

*[English below](#english) · Available in English and Spanish*

## Skill gratis: `decision-arquitectura`

Registra tus decisiones técnicas como **ADR** (Architecture Decision Records): contexto, opciones evaluadas, decisión, costos aceptados y estado. Los numera, mantiene un índice y enlaza las decisiones que reemplazan a otras.

Dentro de seis meses vas a saber exactamente **por qué** elegiste cada cosa.

**Pídela así:**

```
Documenta por qué elegimos PostgreSQL en vez de MongoDB
```

```
Deja registro de la decisión de usar colas para los webhooks
```

Claude crea `docs/decisiones/0001-usar-postgresql-en-vez-de-mongodb.md` y actualiza el índice.

## Ejemplo de resultado

Con el pedido *"Deja registro de la decisión de usar colas para los webhooks"*, en un proyecto ficticio de comercio electrónico, la skill generó esto (fragmento):

> **0003. Usar una cola para procesar los webhooks de pago**
>
> **Estado:** Aceptada · **Fecha:** 2026-11-18
>
> **Contexto:** la pasarela espera un `200` en menos de 5 segundos. En los picos, el proceso tarda entre 6 y 9 segundos, la pasarela reintenta y se aplican pagos dos veces.
>
> **Decisión:** el endpoint valida la firma, encola el evento y responde `200`. Un worker procesa cada evento de forma idempotente usando el `id` de la pasarela.
>
> **Costos aceptados:** un servicio más que operar, pedidos "pendientes" unos segundos y pruebas de integración más complejas.

Ver completos: [el ADR](ejemplos/docs/decisiones/0003-usar-cola-para-procesar-webhooks-de-pago.md) y [el índice](ejemplos/docs/decisiones/README.md), donde la decisión anterior queda marcada como reemplazada en vez de borrarse.

## Instalación (1 minuto)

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

Abre una sesión nueva de Claude Code y escribe `/decision-arquitectura`, o simplemente pide que documentes una decisión. La skill responde en el idioma en que le hablas.

¿Prefieres las instrucciones en inglés? Instala `en/skills` en lugar de `es/skills` (no instales las dos).

## ¿Te sirvió? El kit completo trae 7 skills

| Skill | Qué hace |
|---|---|
| `diagramas-arquitectura` | Diagramas Mermaid desde el código: contexto, C4, secuencia, entidad-relación, despliegue |
| `readme-pro` | README completo con cada comando verificado contra el repositorio |
| `documentar-api` | Referencia de API: endpoints, ejemplos curl, errores, webhooks y OpenAPI |
| `informe-avance` | Informe semanal o mensual en lenguaje de negocio a partir de git |
| `decision-arquitectura` | Esta misma skill |
| `onboarding-dev` | Guía para que un dev nuevo levante el proyecto el primer día |
| `revisar-seguridad` | Revisión de seguridad de todo el proyecto en lenguaje sencillo: qué está bien, qué falta y qué cambiar, por urgencia |

Probado en una API real de .NET con 127 endpoints: los documentó todos, sin inventar rutas y sin copiar secretos.

**👉 [Obtener Escriba IA completo](https://roaventure26.gumroad.com/l/escriba-ia)** · USD 19, proyectos ilimitados, actualizaciones gratis.

Más información: [escribaia.com](https://escribaia.com) · Contacto: info@escribaia.com

---

## English

**Escriba IA** is a set of Claude Code skills that read your actual codebase and write your documentation. This repo includes one free skill, available in English (`en/skills/decision-records`) and Spanish (`es/skills/decision-arquitectura`). It records Architecture Decision Records: context, options considered, decision, mandatory trade-offs and status, with a numbered index. When a decision changes, the old record is marked as superseded instead of deleted.

### Install (1 minute)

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

Install only one language folder. Then open a new Claude Code session and type `/decision-records`, or just ask: "Document why we chose PostgreSQL over MongoDB". The skill answers in the language you talk to it in.

The [full kit](https://roaventure26.gumroad.com/l/escriba-ia) (USD 19, English and Spanish) adds architecture diagrams (Mermaid), README, API reference, progress reports from git, an onboarding guide, and a plain-language security checkup. More at [escribaia.com](https://escribaia.com).

---

Licencia de este repositorio: MIT (ver `LICENSE`). El kit completo tiene su propia licencia. · This repo is MIT licensed; the full kit has its own license.

Claude y Claude Code son marcas de Anthropic. Escriba IA es un proyecto independiente.
