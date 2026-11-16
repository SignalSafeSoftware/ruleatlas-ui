# ruleatlas-ui current-state summary

Updated 2026-11-08. This checkpoint verifies local source-manifest versions and documentation ownership. It does not establish registry publication, deployment or a new full-package audit.

## Documentation checkpoint — 2026-11-08

The simulator editor follow-up preserves this package's existing package ownership and source metadata. No implementation or dependency change for this package is introduced by the collection layout, row highlight or Delete-spacing work. See the [ecosystem checkpoint](../../docs/current-state-summary.md) for the current host/candidate boundaries. Tests for this package were not rerun in this documentation-only refresh; historical verification remains dated evidence.

## Current role and source metadata

Reusable RuleAtlas React presentation; unrelated to the simulator editor extraction.

| Distribution | Source version | Source authority |
| --- | --- | --- |
| `@ruleatlas/ui` | `0.1.0` | [`package.json`](../package.json) |

Source versions, installed host versions and staged candidate versions are separate authorities. See the [complete ecosystem inventory](../../docs/package-inventory.md) and [DeliveryPlus consumption summary](../../../DeliveryPlus/docs/ai/signalsafe-packages.md).

## Current integration checkpoint

No implementation, API, dependency, adoption or release change for this package is claimed by the simulator-editor extraction. Only its source metadata and documentation entry points were refreshed here; tests for unrelated packages were not rerun. Current DeliveryPlus local Home/database boundaries are described by the [project context](../../../DeliveryPlus/docs/ai/project-context.md), not by older proposed-tenancy notes.

## Historical inspection record

The preserved material below describes its original dated inspection. Its uses of “current”, version tables, planned tenancy work and test counts are historical; the source snapshot above and current host documentation take precedence. No new verification of those older claims is implied.

**Authority date:** 2026-07-28  
**Audit:** [audit-findings-2026-07-28.md](audit-findings-2026-07-28.md)

### Purpose and boundary

`@ruleatlas/ui` is the standalone presentational React component library shared by RuleAtlas
frontends. Components receive data and callbacks through props. The package does not fetch
RuleAtlas APIs, depend on React Router, or invoke browser dialog APIs.

The current release contains Discovery workspace primitives, including the directory explorer,
line-count-by-file-type metrics, and file-type tables. Application state, routing, authorization,
and API orchestration stay in the RuleAtlas monorepo.

### Quality and accessibility

The 2026-07-28 audit closed every repository checklist item:

| Gate | Observed result |
| --- | --- |
| ESLint | Pass |
| TypeScript | Pass |
| Tests | 9 passing interaction/component tests |
| Accessibility | `jest-axe` assertions included |
| Build | Pass |
| Dependency audit | No advisories |
| Package dry-run | 60 files; approximately 25.1 kB |
| CI / release | Frozen installs, pre-publish validation, pinned actions, package-tag validation |

### Development

```bash
yarn install --immutable
yarn lint
yarn typecheck
yarn test
yarn build
yarn audit --json
npm pack --dry-run --json
```

### Release state

The repository is release-ready at the library boundary. The RuleAtlas monorepo currently consumes
the package from `main`; the checkout observed during validation was
`5d6004b35e962e755894506d376e8faf4efa6ed6`. Publish and application production-readiness decisions
remain separate from this package-level audit.

### DeliveryPlus planning note — 2026-10-15

Local source versions: `@ruleatlas/ui` 0.1.0. These values come from package manifests/version authorities and do not certify registry publication or current production deployments. The July audit and feature details above retain their original evidence date.

No change to these RuleAtlas package contracts is required by DeliveryPlus customer subdomains. Keep their existing RuleAtlas boundaries and domain behavior; add no DeliveryPlus Company models, tenant database selection or authentication dependencies. Application-specific routing/security stays in its host. See the DeliveryPlus [feature plan](../../../DeliveryPlus/docs/features/customer-subdomains.md) and [ecosystem summary](../../../DeliveryPlus/docs/ai/signalsafe-packages.md). This refresh does not rerun the July checks or certify readiness for a new release.
