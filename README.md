## Samuel Kuger

**Development & Digital Experience Lead.** I take web products end to end — from defining
the experience, through the frontend and the backend, down to the container and the cloud
deploy. Digital Entertainment Design engineer by training, which is why the design half is
never an afterthought.

### Selected work

**Dandelyon — a design system with a brand specification, not just a component library**

A token registry and a shared application shell where every sub-brand *inherits* one family
spec and differs only in its accent and identity. Sub-brands are configured, not forked: a
theme class, a glyph, a sublabel, and the rest comes down untouched. A parity gate catches
drift from the spec instead of trusting code review to catch it. Nuxt, Vue and Tailwind,
with a companion workbench where brand decisions are explored and exported as RFC-ready
markdown before they get locked in.

**Contab — desktop accounting automation that updates itself**

An Electron application shipped as a signed NSIS installer with sha512 integrity
verification and electron-updater auto-update — so a non-technical user gets new versions
without ever downloading anything by hand.

**Silvery — a conversational assistant built around what it must never say**

A bilingual (Spanish/English) WhatsApp assistant on FastAPI for a nature lodge: it answers
guest questions, captures leads and routes to the booking engine. The interesting
engineering is the constraint — it is architecturally forbidden from asserting night
availability. That answer belongs to the booking system, not to a language model, and the
assistant is built so it cannot improvise one.

### Stack

| | |
|---|---|
| **Frontend** | Vue · Nuxt · React · TypeScript · Tailwind |
| **Backend** | Python · FastAPI · MySQL |
| **Infrastructure** | Docker · AWS · GitHub Actions |

Most of this work lives in private repositories.
