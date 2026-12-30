# Cardiff CLI Quickstart

## Scope

`BOLT-001C` adds the first operator-facing CLI for Cardiff. The CLI reuses the canonical contract from `cardiff.contract` and the shared render pipeline from `cardiff.rendering`.

Use `python -m cardiff` in a source checkout. After installation, the `cardiff` console script is equivalent.

## Validate One Request

```bash
python -m cardiff validate tests/fixtures/requests/valid-request.yaml --approved-asset-root tests/fixtures/approved-assets
```

The command prints one JSON status object to standard output and returns exit code `0` when the request is accepted.
If a JSON or YAML request repeats a key, `validate` exits with code `1`. Look for the repeated field path, such as `identity.email`, in the `contract_error` issue and keep one value for that key.

Request files must be UTF-8 encoded. A leading UTF-8 byte-order mark is accepted for both JSON and YAML. Files that are not valid UTF-8 (for example UTF-16 files saved by some Windows editors or shells) are rejected with a `contract_error` issue on field `$` and exit code `1`, for both `validate` and `render`. Re-save such files as UTF-8.

## Render One PDF

```bash
python -m cardiff render tests/fixtures/requests/valid-request.yaml --approved-asset-root tests/fixtures/approved-assets --output tests/fixtures/approved-samples/business-card/determinism-output.pdf --deterministic
```

Behavior:

- The request is validated before any render work starts.
- Unknown template placeholders fail before PDF generation starts and surface a render failure class in the JSON payload.
- Requests missing an identity field listed in the template manifest's `required_identity_fields` fail before PDF generation with exit code `3` and `failure_class` `template_field_missing`.
- Parent directories for the output PDF are created automatically when needed.
- The CLI reports the resolved source path, template ID, output path, and runtime metadata in its JSON status payload.
- `--deterministic` forces the deterministic adapter even if `xelatex` is installed locally.

## Compare Against Stored Reference Evidence

```bash
python -m cardiff render tests/fixtures/requests/valid-request.yaml --approved-asset-root tests/fixtures/approved-assets --output tests/fixtures/approved-samples/business-card/determinism-output.pdf --deterministic --reference-evidence tests/fixtures/approved-samples/business-card/reference-evidence.json
```

When the current normalized render evidence matches the approved reference JSON, the command returns exit code `0`. If the PDF renders successfully but the normalized evidence differs, the command returns exit code `4` and reports the mismatched fields in `reference_comparison`.

The reference-evidence comparison normalizes the template manifest and the canonical request payload before hashing, so the approved record stays portable across checkout path and line-ending differences.

## Exit Codes

- `0`: command succeeded
- `1`: canonical validation rejected the request, including request files that cannot be decoded as UTF-8 (`contract_error`)
- `2`: CLI usage or required file/path error
- `3`: render pipeline failure after validation succeeded
- `4`: render succeeded but reference-evidence comparison failed
