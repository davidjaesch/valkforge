# ValkForge

Tiered Feedback-to-Change Platform — agentengesteuerte Softwareentwicklung mit gestaffelten Autonomie-Ebenen.

## Konzept

Feedback von Entwicklern, Testern und Nutzern wird automatisch klassifiziert und je nach Tiefe der Änderung mit unterschiedlicher Autonomie umgesetzt:

| Tier | Bereich | Autonomie |
|---|---|---|
| T0 | Content/Texte/Styling | Voll autonom, Auto-Merge |
| T1 | UI/UX-Komponenten | Agent + 1 Reviewer |
| T2 | Client-Logik | Dev-Review Pflicht |
| T3 | Backend/API | Dev + Architekt |
| T4 | Daten/Infra/Security | Nur Vorschlag |

## Architektur

- **Orchestrator**: Siggi VPS (Agent Dispatcher)
- **Code-Execution**: GitHub Actions (Claude Code)
- **Feedback**: Telegram, API, Web-Widget (geplant)
- **CI/CD**: GitHub Actions
- **Preview**: Vercel (geplant)

## Phasen

1. **Phase 1 (Dev-E2E)**: Nur Entwickler lösen Änderungen aus
2. **Phase 2 (Closed Beta)**: Tester dürfen T0/T1 auslösen
3. **Phase 3 (Production)**: Rollenbasierte Trigger-Rechte
