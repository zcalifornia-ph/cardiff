# Cardiff Render Pipeline

## Scope

`BOLT-001B` introduces the first shared render pipeline for Cardiff. It resolves one approved symbolic template, renders TeX from the canonical contract, and produces a PDF artifact plus normalized evidence for deterministic review.

Contributor-facing submission rules for the approved `business-card` package live in [template-authoring.md](template-authoring.md). This document remains the canonical description of render stages, template packaging, and evidence outputs.

## Template Directory Contract

Approved templates live under `cardiff/src/cardiff/templates/<template-id>/`.

Each template package must currently provide:

- `manifest.json`: template metadata, page geometry, supported variants, required asset slots, and required identity fields
- `card.tex`: the entry TeX template consumed by the pipeline

`required_identity_fields` lists the identity attributes the template needs, such as `phone` or `address_lines`. It defaults to `["full_name", "role", "email"]` when omitted. Every entry must name a canonical identity field; a manifest that lists an unknown name fails with `RenderFailureClass.TEMPLATE_MANIFEST_INVALID`.

## Render Lifecycle

1. Load and validate a JSON or YAML request through `cardiff.contract`.
2. Resolve `template.id` through the manifest-driven template registry.
3. Check that the request provides every identity field listed in the manifest's `required_identity_fields`.
4. Resolve required asset paths against the caller-provided approved asset roots.
5. Validate that every template placeholder maps to a supported render field.
6. Materialize TeX by applying the canonical request data to the approved template. Identity text is LaTeX-escaped at this step (through `sanitize_render_fields`), so the TeX output is escaped exactly once while the QR vCard payload and the deterministic preview use the original text.
7. Compile through a TeX adapter.
8. Return `RenderResult` plus normalized evidence fingerprints.

If the request lacks a manifest-required identity field (absent, blank, or an empty `address_lines` list), rendering stops before compile with `RenderFailureClass.TEMPLATE_FIELD_MISSING` (`template_field_missing`). The diagnostics name every missing field, for example `identity.phone`, and no PDF is written. This check runs during rendering rather than contract validation, so the canonical request contract stays template-agnostic.

If the template source references an unknown placeholder, rendering stops before compile with `RenderFailureClass.TEMPLATE_PLACEHOLDER_UNKNOWN`.

## Adapter Modes

- `DeterministicTeXAdapter`: local deterministic fallback used by tests and by environments that do not have `xelatex` installed. It writes an ASCII-only preview PDF and now fails with `RenderFailureClass.TEX_COMPILE_FAILED` if preview lines or the template title contain non-ASCII text.
- `XeLaTeXAdapter`: subprocess-backed adapter for real compiler execution when `xelatex` is available. Use this adapter for Unicode-safe local rendering. Cardiff decodes compiler output as UTF-8 on every platform. An invalid byte sequence appears as the Unicode replacement character (`U+FFFD`) in diagnostics and does not interrupt rendering.

`render_request_to_pdf()` will pick `XeLaTeXAdapter` automatically when `xelatex` is on `PATH`; otherwise it falls back to `DeterministicTeXAdapter`. The fallback remains useful for deterministic ASCII-only review and smoke checks, but non-ASCII identity or title text requires `xelatex`.

## Sample Usage

```python
from pathlib import Path

from cardiff.contract import load_and_validate_request
from cardiff.rendering import DeterministicTeXAdapter, render_request_to_pdf

assets_root = Path("tests/fixtures/approved-assets")
request_result = load_and_validate_request(
    Path("tests/fixtures/requests/valid-request.yaml"),
    approved_asset_roots=(assets_root,),
)
request = request_result.request
assert request is not None

render_result = render_request_to_pdf(
    request,
    Path("tests/fixtures/approved-samples/business-card/reference-output.pdf"),
    approved_asset_roots=(assets_root,),
    tex_adapter=DeterministicTeXAdapter(),
)
assert render_result.succeeded
```

## Evidence And Review

`BOLT-001B` review evidence is stored under `cardiff/tests/fixtures/approved-samples/business-card/`.

The normalized evidence record captures:

- normalized manifest fingerprint from parsed manifest JSON instead of raw checkout bytes
- canonical request fingerprint from the validated (unescaped) request payload without source path or source-format metadata
- rendered TeX fingerprint
- PDF fingerprint
- adapter runtime name and version
- business-card page dimensions in points

For print-fidelity and QR approval expectations tied to the current open source template, see [template-authoring.md](template-authoring.md).
