# ml4t-data contributor guide

`ml4t-data`provides market-data acquisition, validation, storage, and update workflows for machine-learning-for-trading applications. The public Python package is`ml4t.data`; package metadata and supported Python versions are authoritative in `pyproject.toml`.

BEFORE CODING ALWAYS EXPLAIN THE PLAN AND WAIT FOR CONFIRMATION! BEFORE CODING ALWAYS EXPLAIN THE PLAN AND WAIT FOR CONFIRMATION! BEFORE CODING ALWAYS EXPLAIN THE PLAN AND WAIT FOR CONFIRMATION!

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution, explicitness, and maintainability over speed. For trivial tasks, use judgment.

## Language

Write all reports, code, and documentation in English, even when the conversation is in German.
This includes progress and final reports, filenames, identifiers, comments, docstrings, error messages,
examples, notebook Markdown and code cells, table headings, and chart labels.
Check these items for English before handing over the work.

## Environment

Use Conda Environment `agi-capital`.

Repository map

- `src/ml4t/data/` contains the package. Its `AGENTS.md` routes work within the source tree.
- `tests/` contains deterministic unit and contract tests. Tests needing credentials or live
  services belong in an explicitly marked integration lane.
- `docs/` contains the MkDocs site. Start with `docs/index.md`; use
  `docs/book-guide/index.md` for book chapter-to-API mappings.
- `examples/` contains maintained runnable examples and configuration samples.
- `scripts/` contains release and verification programs used by GitHub Actions.
- `.github/workflows/` defines pull-request, compatibility, documentation, security, and release
  automation.

The principal source areas are provider adapters and routing in `providers/`, persistence in
`storage/`, futures acquisition and contract construction in `futures/`, orchestration in
`data_manager.py`, `update_manager.py`, and `managers/`, and shared contracts in `core/`, `assets/`,
`config/`, and `validation/`. Providers, storage, and futures have more specific guides in their
directories.

## Public surface

Prefer supported imports from `ml4t.data` or documented subpackages. The synthetic provider is the
offline reference workflow:

```python
from ml4t.data.providers import SyntheticProvider

provider = SyntheticProvider(seed=42)
data = provider.fetch_ohlcv("SYNTH", "2024-01-01", "2024-01-10", "daily")
```

Provider-specific dependencies are optional. Keep imports usable without unrelated extras, and do
not require credentials or network access at import time. User-facing behavior belongs in the
documentation, not in agent guides.

## Change rules

- Preserve the PEP 420 namespace layout: do not add `src/ml4t/__init__.py`.
- Keep default tests deterministic and offline. Mark live, paid-tier, credentialed, and slow tests
  with the existing pytest markers.
- Resolve storage roots through the shared configuration helpers. Do not introduce hard-coded home
  directories.
- Use shared exceptions, retry, rate-limit, and provider contracts rather than adapter-specific
  variants of the same behavior.
- Treat generated version files as generated artifacts; do not edit them by hand.
- Keep release artifacts bound to one commit. Publishing is performed by the release workflow after
  qualification and documentation deployment, never by a local publish command.

## Verification

Install the complete development environment with `uv sync --locked --all-extras --all-groups`.
Run focused tests while editing, then run the repository gates:

```bash
uv run ruff check src tests scripts
uv run ruff format --check src tests scripts
uv run ty check
uv run pytest tests -q -ra --cov=ml4t.data --cov-report=term-missing
uv run pytest tests -q -ra -W error::ResourceWarning
uv run mkdocs build --strict
uv build
actionlint .github/workflows/*.yml
pre-commit run --all-files
```

For packaging or release changes, also run the verification scripts used by
`.github/workflows/release.yml`. Never bypass hooks or weaken provider-specific checks to make a
shared gate pass.

## Maintainer-directed change batching

For our own fixes and agent work directed by the maintainer, use a bounded, coherent PR rather
than one PR per small defect or implementation step. One PR may close several related issues
when the changes serve the same user workflow, subsystem repair or compatibility objective and
can be reviewed and reverted together. Keep implementation, regressions, documentation and
follow-up repairs together; use focused commits and retain evidence for each defect. Do not
create separate issues or PRs merely for individual files, tests, assertions or platform variants.

Split unrelated changes, independently risky or breaking changes, separate ownership boundaries,
and work that needs independent release or rollback decisions. A general maintenance label alone
does not make a batch coherent. Reuse or safely consolidate existing owned submissions instead of
opening overlapping PRs; preserve contributor attribution, recoverable history and other owners'
active work. Do not rewrite or close someone else's work merely to reduce the queue count.

Run focused checks while iterating, then qualify the complete final revision with every applicable
required gate. Group related work before expensive CI; do not weaken checks, bypass review or
claim old-head checks qualify changed code. This maintainer-directed batching rule takes precedence
over a literal one-issue-per-PR reading of contributor intake guidance.

## Paths

Avoid `pathlib.Path` in this repository unless explicitly requested.

* Prefer plain string paths and `os.path` helpers.
* Keep path construction obvious at the call site.
* Do not introduce `Path(__file__).resolve()` style code when a direct `os.path.dirname(__file__)` path is enough.

## CLI Scripts

Use Typer for command-line interfaces in this repository.

* Do not introduce `argparse` for new or updated CLI entrypoints.
* Prefer the existing pattern: `app = typer.Typer(no_args_is_help=True)`, `@app.command()`, `Annotated[..., typer.Option(...)]`, and `typer.echo(...)`.

## Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

* State your assumptions explicitly. If uncertain, ask.
* If multiple interpretations exist, present them. Do not pick silently.
* If a simpler approach exists, say so. Push back when warranted.
* If something is unclear, stop. Name what is confusing. Ask.
* Define what the public entrypoint is, what it accepts, what it returns, and where the real work happens.

## Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

* No features beyond what was asked.
* No abstractions for single-use code.
* No flexibility or configurability that was not requested.
* No error handling for impossible scenarios.
* Prefer explicit code over clever code.
* Prefer simple module boundaries over layered indirection.
* If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

* Do not improve adjacent code, comments, or formatting.
* Do not refactor things that are not broken.
* Match existing style, even if you would do it differently.
* If you notice unrelated dead code, mention it. Do not delete it.

When your changes create orphans:

* Remove imports, variables, or functions that your changes made unused.
* Do not remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## API And Module Design

**Interfaces must be readable, explicit, and easy to trace.**

* Public APIs must declare their contract in the function or class signature.
* If something is a real default, put that default directly in the public function or constructor signature.
* Do not hide defaults in module-level config dictionaries such as `DEFAULT_OPTIONS`, `DEFAULT_CONFIG`, or similar bags when the values belong to one public entrypoint.
* Do not centralize unrelated defaults into `dict[str, Any]` structures just to avoid writing explicit parameters.
* Prefer explicit parameters over loosely structured option bags.
* Do not use `TypedDict` for public outputs, metadata, config-like payloads, or fixed-schema internal structures.
* Do not return anonymous nested dictionaries for fixed-schema data when the structure matters to callers.
* Do not jump to dataclasses or Pydantic just because a structure exists.
* Use dataclasses or Pydantic only if a simpler explicit design is genuinely not possible.
* First prefer simpler designs: explicit parameters, explicit return values, small focused classes, or direct arrays/values.
* If output has a real schema and cannot be simplified away, then use a dataclass or Pydantic model instead of a raw dict.
* If a nested structure needs names, fields, or validation and cannot be flattened or removed, use a real type with attributes, not string keys.
* Do not hide important inputs behind wrapper types that add ceremony without clarity.
* Use keyword-friendly signatures for constructors and top-level operations.
* Make legal values and defaults visible at the call site.
* Keep public modules centered on the main API surface.
* Do not spread one feature's definition across multiple unrelated modules when that creates hidden update obligations.
* Adding a new variant, mode, response function, or backend must not require chasing matching branches in several distant files.
* Keep the source of truth for a behavior close to the behavior itself, not duplicated in downstream consumers.
* If one module defines a registry or capability set, other modules must not mirror that knowledge with parallel `if`/`elif` logic that has to be manually kept in sync.
* Avoid cross-module coupling patterns like "add entry in module A, then remember to patch normalization/validation/switch logic in module B".
* Do not wrap an existing function pipeline in a class unless there is a real object with durable state, identity, or behavior that justifies the class.
* A class must represent a coherent thing, not just replay constructor arguments into existing functions and expose thin pass-through methods.
* Do not create classes whose constructor only calls one function and stores the result unless that object meaningfully simplifies usage.
* Decide early whether something is a function-oriented API or a class-oriented API; do not keep both shapes when one is just a wrapper around the other.

### Utility Pattern

Utility code is acceptable only when it is truly context-agnostic, stateless, and generic; if the logic only makes sense in this project or domain, it is not a utility and needs a proper home near the behavior it supports. Do not build junk-drawer `utils.py` modules or dump unrelated helpers into public modules, and do not force callers to understand hidden context-free helpers when a small domain module or direct behavior placement would be clearer.

* Move reusable support logic into clearly named utility modules by category when it is genuinely utility code.
* A UTILITY MODULE IS PROHIBITED TO IMPORT ANYTHING FROM OTHER MODULES IN THE REPOSITORY.
* Utility names must describe behavior, not just internalness.
* Do not add underscore-prefixed helper functions such as `_helper(...)`, `_construct(...)`, or `_normalize(...)` as a style pattern.
* Do not hide meaningful behavior in private helper functions to avoid documenting, testing, or designing it clearly.
* Avoid nested functions unless they materially improve clarity, require local closure state, or prevent a worse module-level helper.
* If logic is important enough to name, make the name describe the behavior directly and place it where that behavior belongs; if it is not important enough to document or test, keep it inline or simplify it away.
* Do not clutter the main public module with small support functions that are not part of the main API story.
* Small helper functions, lookups, conversions, and local support logic should live in focused utility modules when they are not the core public behavior.
* The main module should read like the main behavior, not like a dumping ground for every tiny helper.

## Dependencies And Failures

**Required means required. Invalid means invalid.**

* Treat required dependencies as required.
* Do not add fake fallback implementations for missing core libraries.
* Do not silently degrade behavior when an expected dependency is absent.
* Fail clearly and immediately when the environment is wrong.
* Validate only when the validation is actually necessary for correct behavior or a clear user-facing contract.
* Do not build large centralized validation functions that mirror a public signature field-by-field unless there is a real need.
* Keep validation close to the code that depends on it, so changing one parameter does not require editing validation logic in several other places.
* Avoid duplicate sources of truth such as `VALID_*` sets plus `Literal` types plus manual validator branches for the same values.
* Do not add runtime type checks for things already expressed clearly in the Python signature and type hints unless runtime enforcement is genuinely needed.
* Use typing to express legal shapes and values first; only add manual checks for constraints that typing cannot express well, such as numeric bounds or cross-parameter rules.
* Do not write repetitive `if x is wrong: raise` blocks for every parameter when only one or two real semantic constraints matter.
* Prefer direct checks at the point of use over global validation scaffolding when the logic is simple.
* Fail fast on invalid inputs when validation is warranted.
* Error messages must state what is wrong and what values are expected.
* Do not swallow structural problems with permissive defaults.

## Typing And Implementation Style

**Types and names should clarify behavior, not obscure it.**

* Use types to clarify the real interface.
* Prefer direct parameter typing over separate configuration wrappers when possible.
* Do not use `dict[str, Any]` as a dumping ground for typed defaults, parameter ranges, or public configuration that should be represented explicitly.
* Avoid module-level nested dictionaries for fixed schemas when a named type, explicit parameters, or a small dedicated structure would make the code easier to read.
* Do not use `TypedDict` as a substitute for a real model type.
* Do not prefer dataclasses by default when the structure itself can be removed or simplified.
* Use a dataclass only when the remaining structure is necessary and materially improves readability.
* Use Pydantic only when validation, parsing, or external schema handling is actually needed.
* Avoid stringly-typed payloads like `result[\"metadata\"][\"field\"]` when attribute access would make the contract obvious.
* Use strict, concrete types when they improve readability and editor support.
* Keep functions focused and direct.
* Name things by behavior, not implementation trivia.
* Avoid hidden magic, implicit mutation, and surprising control flow.
* Avoid defensive scaffolding for hypothetical edge environments.

## Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

* "Add validation" → "Write tests for invalid inputs, then make them pass"
* "Fix the bug" → "Write a test that reproduces it, then make it pass"
* "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```text
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria require clarification.

## CAUTION

**READ THIS DOCUMENT TWICE!**

---

**These guidelines are working if:** public APIs are obvious, diffs stay small, dependencies fail clearly, code is easy to trace from entrypoint inward, and clarifying questions come before implementation mistakes.
