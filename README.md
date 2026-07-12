# flair-rules

flair-rules is FLAIR's community-maintained collection of detection and scoring rules — YAML rule definitions (lateral movement, weak TLS, protocol anomalies, regulatory checks) validated against a JSON Schema and loaded by `flair-core`'s scoring engine. See the [FLAIR org overview](https://github.com/flair-security/.github) for how it fits with the rest of the ecosystem.

**Status:** pre-MVP scaffolding — no rules committed yet. Listed as "future" in the org roadmap.

## Stack

- YAML rule definitions
- JSON Schema for validation

## Getting started

```bash
# Validate rule syntax
python3 scripts/validate-rules.py rules/

# Run rules against test fixtures
python3 scripts/test-rules.py rules/ testdata/

# Schema validation (requires ajv-cli)
ajv validate -s schemas/rule.schema.json -d rules/**/*.yaml

# Lint YAML
yamllint rules/
```

## Documentation

Docs live in [flair-docs](https://github.com/flair-security/flair-docs) — the docs site itself is still under construction.

## Contributing

See the org-wide [CONTRIBUTING.md](https://github.com/flair-security/.github/blob/main/CONTRIBUTING.md).

## Security

See the org-wide [SECURITY.md](https://github.com/flair-security/.github/blob/main/SECURITY.md) for how to report vulnerabilities.

## License

CC0 1.0 Universal (public domain dedication) — see [LICENSE](LICENSE). Rules are community-contributed and released without copyright restriction.
