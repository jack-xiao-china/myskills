### testing/ Directory (Test Design Knowledge Base)
> Bridges syntax (references/) with test design. Start from `testing/scenario-generation-guide.md`.
- `testing/README.md` - Four-layer model overview & domain index
- `testing/domains/` - {N} behavior domains + {M} index ({分类说明：doc-driven / risk-driven / split / ...})
- `testing/factors/` - {N} cross-domain factors ({分类说明：original + P0 five + P2 six + ...})
- `testing/equivalence-classes/` - 2 files: `sqlstate-expectation.md` (SQLSTATE A tolerate / B watch / C tool) + `metamorphic-relations.md` (MR1–MR{N})
- `testing/cross-cutting/error-codes.md` - SQLSTATE classification master table (cross-cutting layer)
- `testing/version-delta/{dbms}-changelog.md` - {DBMS版本} feature/behavior changes → test focus
- Execution design bridges (root-level strategy files): `scenario-generation-guide.md` + `oracle-mapping.md` + `ec-generation-strategy.md` + `coverage-measurement.md` + `known-bugs.md`
