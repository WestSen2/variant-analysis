# Attribution

## Upstream work

- **Skill:** `variant-analysis`
- **Creator and attribution party:** Trail of Bits
- **Repository:** `trailofbits/skills`
- **Pinned source:** https://github.com/trailofbits/skills/tree/149d7b21f4067765b82e67029730b42d228ef4b4/plugins/variant-analysis/skills/variant-analysis
- **Exact commit:** `149d7b21f4067765b82e67029730b42d228ef4b4`
- **Upstream license:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)
- **License URI:** https://creativecommons.org/licenses/by-sa/4.0/

The complete upstream license text, including its warranty disclaimer and limitation of liability, is preserved in `LICENSE`.

## Changes in this standalone Kimi port

This is adapted material and a modified standalone Kimi port by WestSen2. Changes include:

- Generated Kimi plugin metadata and fully translated Chinese interface localization.
- Adapted `SKILL.md` for standalone Kimi invocation and removed the source-repository dynamic-workflow instructions and references to other source-only skills.
- Omitted the OpenAI-specific `agents/openai.yaml` metadata, which is not a Kimi skill resource.
- Added an explicit evidence gate: search matches remain candidates until code-level triage supports a verdict.
- Revised the report template so new candidates default to `Unverified` and require documented triage evidence before confirmation.
- Preserved the root-cause, searching, triage, and reporting references; CodeQL and Semgrep resources; and the Trail of Bits mark asset from the exact commit above.
- Added this attribution, change indication, share-alike notice, and portable usage documentation.

## Adapter's license and notices

This adapted material is licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. The same license applies to adaptations distributed with this plugin. Retain the Trail of Bits attribution, license and disclaimer notices, source link, and indication of modifications.

The Trail of Bits name and mark are used for attribution and preserved upstream content. No sponsorship or endorsement by Trail of Bits is implied. Trademark rights are not granted by CC BY-SA 4.0.

No upstream source files were modified.
