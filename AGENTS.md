# Verigate PortalDot — Agent Instructions

- Read `README.md`, relevant integration/evidence docs, contract interfaces, and tests before changing bridge, adapter, or guard behavior.
- Preserve the boundary between Verigate's signed authorization, adapter validation, and on-chain guard enforcement.
- Do not imply that off-adapter Substrate transfers are blocked by the adapter.
- The advisory structural scan is defined in `.github/workflows/architecture-audit.yml` and documented in `docs/ARCHITECTURE-QUALITY.md`.
- The pilot scans TypeScript and JavaScript only. Solidity contracts are not scanned.
- Treat findings as architecture prompts; do not mechanically move contract adapters or change external interfaces to silence diagnostics.
- Do not add a blanket allowlist or use `--update-allow` without a reviewed and documented exception.
- This scan is not a Solidity security audit and does not replace Hardhat tests, integration tests, or live evidence verification.
