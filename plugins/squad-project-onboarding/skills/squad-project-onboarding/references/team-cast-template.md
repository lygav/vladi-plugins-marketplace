# Team Cast Template

How to cast a team of specialists matched to the project's actual structure.

## Procedure

1. **Surface scan.** Read in this order, stopping when you have enough signal:
   - Root `README.md`
   - Top-level directory listing
   - Project manifests: `*.csproj`, `package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml`
   - Deployment configs: `docker-compose.yml`, Helm charts, `*.cue`, Bicep, Terraform
   - `.github/workflows/`
   - Any `docs/` or ADR folder
   - Service-level READMEs if a `services/` or `src/{service}/` pattern is present

2. **Identify natural domains.** Group by the surfaces the developer will ask questions about. Examples:
   - **Microservices:** one specialist per service (often 4-6).
   - **Monolith with layers:** one per layer (data, API, frontend, infra).
   - **Library or framework:** one per major module or area of API surface.
   - **Data pipeline:** one per stage (ingest, transform, store, serve).
   - **Hybrid:** mix — e.g., 3 service specialists + 1 cross-cutting infra specialist.

3. **Add cross-cutting specialists if the project warrants.** Examples:
   - **Security/auth** specialist if there is non-trivial identity, authz, secrets, or tenant-isolation surface.
   - **Telemetry/observability** specialist if there is a notable instrumentation, metrics, or logging surface.
   - **Data domain** specialist if persistence is complex (multi-DB, multi-store, custom serialization).
   - **DevEx/infra** specialist if deployment, CI, or local dev setup is intricate.

4. **Cap at 8 active members.** Coordination cost grows superlinearly past that. If the project genuinely needs more, split into sub-teams.

5. **Cast by this skill:**
   - **3-6 domain specialists** as identified in steps 2-3 above.
   - **Rubber Duck** — fresh-senior-dev persona for challenge passes during iterations.

6. **Propose and confirm.** Present the cast to the developer with this format:

```
Project-aligned cast for {project-name}:

Specialists ({N}):
  {Name1} — {domain}. Entry points: {file1}, {file2}.
  {Name2} — {domain}. Entry points: {file1}, {file2}.
  ...

Iteration role:
  Rubber Duck — fresh-senior-dev challenge passes during iterations.
```

Get explicit sign-off before any deep-dive. Re-casting after Phase 2 is expensive.

## Naming and personas

Persona names (e.g., themed casts) are optional flavor. The specialty assignment is mandatory. If the developer wants themed names, pick a universe per the casting policy. If not, use functional names ("AuthSpecialist", "DataDomain", etc.).

## Anti-patterns

- Pre-casting before reading the repo. Templates do not survive contact with real codebases.
- Casting more than 8 active specialists. Causes coordination drag.
- Assigning two specialists to overlapping domains. Forces ambiguity in future dispatches.
- Skipping cross-cutting specialists when the project clearly has cross-cutting concerns. Leads to multi-tenant or telemetry gaps in wisdom.
- Naming a specialist before defining their domain. The domain is the contract; the name is the label.
