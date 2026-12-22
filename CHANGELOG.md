*Copyright © 2025 Ralph Gonzalez – https://olamip.org*

# Changelog

## [v2.0.0] - 2026-12-22

### Added
- `canonical_context` mandatory object inside the top-level `identity` object (contains 4 fields)
- `temporal_scope` optional field

### Migration Notes
- **Breaking Change:** Existing configurations must be updated to include the required `canonical_context` object inside the top-level `identity` object:

```json
{
  "identity": {
    "canonical_context": {
      "statement": "...",
      "epistemic_status": "...",
      "intended_audience": [],
      "exclusions": []
    }
  }
}
```
## [v1.0.0]

- `Initial release of the OLAMIP specification.  
- `Added examples and documentation (`/specs`, `/docs`, `/governance`, `/examples`).
