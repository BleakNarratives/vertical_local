# QRD — Quick Reference Document (Model to Agent)

This document ensures consistency for LLM-based agents interacting with the vertical_local codebase.

## Constraints
1. **Never Delete**: All data destruction operations are prohibited. Use `archive` and `archive_cannibal`.
2. **Audit Trails**: Every automated transformation must generate a manifest or report.
3. **Safety**: Run all structural changes as `--dry-run` first. Verify with `py_compile`.

## Contextual Persistence
- Store persistent state in `~/.local/share/ariadne/` and `~/.archive_cannibal/`.
- Never commit secrets, local environment paths, or machine-specific configs to the repository.
