# NEXUS AI — Public Frontend

**Mobile-first frontend for the NEXUS AI agent workspace.**

This repository contains the public-facing frontend implementation for the NEXUS product family. It is related to the private `NEXUS-AI-` application foundation and the `nexus-swarm-studio` agent-activity visualization project.

## Stack

- Next.js 16 (App Router) + React 19 + TypeScript
- Tailwind CSS v4
- lucide-react

## Screens

Home · Chat (Command Center) · Projects · Agents · Tasks · Integrations · Activity · Settings

## Local development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Design references

See `docs/DESIGN_SYSTEM.md` and `docs/FRONTEND_UI_SPEC.md`.

## Backend boundary

`src/lib/services.ts` currently defines interfaces for backend services. Convex integration is planned for a later milestone (M2); this README does not claim that the planned backend is fully connected or production-ready.

The previously documented Convex URL is a planned target, not a guarantee that the deployment is available or authorized for use. Use explicit environment configuration and never commit secrets.

## Honest UI states

The frontend should preserve accurate empty, loading, disconnected, and error states. Do not display demo data as verified live activity or claim success when no backend operation has completed.

## Project status

This is a frontend repository within the NEXUS AI product family. Open pull requests represent proposed work and may have different milestone scopes. Review their evidence and checks before treating a feature as accepted. No merge, deployment, or infrastructure provisioning is authorized by this README.
