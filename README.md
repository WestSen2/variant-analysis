# Variant Analysis

A standalone Kimi plugin for turning one known vulnerability or logic bug into an evidence-based search for related code variants. It models the root cause, calibrates an exact match, generalizes one element at a time, and triages every candidate.

## Use

Invoke `/skill:variant-analysis`, or ask Kimi to find other instances of a specific known bug. Supply the original location, root-cause evidence or fix, and the codebase scope when available.

A pattern match is only a candidate. The plugin does not call a match a vulnerability or confirmed variant without triage of the surrounding code, callers, reachability, attacker control where applicable, and missing protection. False positives and unresolved candidates remain visible with their rationale.

This skill is not for initial vulnerability discovery with no known issue in hand.

## Skill placement

For per-user skill placement, copy `skills/variant-analysis/` to `~/.kimi-code/skills/variant-analysis/`.

For a project-local setup, copy the same directory to `.kimi-code/skills/variant-analysis/` under the project when project skills are enabled in your Kimi configuration.

For a portable setup, keep `SKILL.md`, `references/`, `resources/`, and `assets/` together. If your launcher defines `KIMI_SKILL_DIR`, point it at that skill directory; resource paths can then be expressed as `${KIMI_SKILL_DIR}/resources/` rather than hardcoded absolute paths.

## Tools and limits

The plugin includes CodeQL and Semgrep starting-point resources, not those executables. Use ripgrep, Semgrep, or CodeQL only when already available and suitable for the codebase. Missing tools limit the available search method and do not authorize automatic installation or configuration.

## Included material

- Root-cause, searching, triage, and reporting references.
- CodeQL starting points for Python, JavaScript, Java, Go, and C++.
- Semgrep starting points for the same five languages.
- A report template that keeps candidates unverified until triage is complete.
- The upstream Trail of Bits mark asset.
- Fully translated Chinese interface copy and prompts.

## License and attribution

Original skill by Trail of Bits. This adapted material and its derivatives are licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). Attribution, the exact source commit, and a description of modifications are in `ATTRIBUTION.md`; the complete license is in `LICENSE`. Share adaptations under the same license and retain the change notices.
