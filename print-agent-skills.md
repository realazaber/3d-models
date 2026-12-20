# Print-agent skills research

**Snapshot:** 2026-12-20. Primary sources only: each capability claim below is taken from the repository's `SKILL.md`/README or the skills.sh listing; popularity is reported separately for GitHub stars and skills.sh installs. “Explicit” means the source actually states or implements it. “Inference” is not treated as support.

## Recommendation

**Best single starting point: [bambu-studio-ai](https://github.com/heyixuan2/bambu-studio-ai/blob/main/SKILL.md).** It explicitly targets Bambu printers including **A1**, has an exact-dimension parametric route, printability analysis/repair, preview, Bambu Studio handoff, and multi-color tooling. It is also the most popular directly relevant candidate found: **335 GitHub stars** ([GitHub API snapshot](https://api.github.com/repos/heyixuan2/bambu-studio-ai), observed 2026-12-20) and **626 skills.sh installs** ([skills.sh](https://www.skills.sh/heyixuan2/bambu-studio-ai/bambu-studio-ai), observed 2026-12-20).

For **mechanical multipart design and fit validation**, pair or compare it with **[panda-panda-panda](https://github.com/mvanhorn/panda-panda-panda/blob/main/skills/panda-panda-panda/SKILL.md)**: its skill explicitly requires multi-part assembly collision/occlusion/height checks, fit tests, print-in-place clearances, deterministic `.3mf` packing, A1 profiles, and zero-warning Bambu CLI slicing. It has **83 GitHub stars** ([GitHub API snapshot](https://api.github.com/repos/mvanhorn/panda-panda-panda), observed 2026-12-20). Its skills.sh repository page currently returns 404 for the skill listing, so **no skills.sh install number is claimed**.

## Candidate comparison

| Candidate | Explicit capabilities relevant to this brief | Bambu/A1 evidence | Popularity snapshot | Assessment |
|---|---|---|---|---|
| **[bambu-studio-ai](https://github.com/heyixuan2/bambu-studio-ai/blob/main/SKILL.md)** | Parametric exact dimensions; fit/clearance input; watertight single-color STL; analysis checks mesh, build volume, floating parts, overhangs, walls and bed contact; textured multi-color → Bambu project/colorized output; preview and Bambu Studio handoff. | `SKILL.md` lists **A1** among supported printers and says checks fall back to A1. Bambu Lab’s official [A1 page](https://bambulab.com/en-us/a1) explicitly describes AMS lite multi-color support. | **335 stars**; **626 installs**. | **Best Bambu-specific baseline.** It does **not** explicitly provide a no-AMS “one file per color” export; its multi-color path is AMS-oriented. |
| **[panda-panda-panda](https://github.com/mvanhorn/panda-panda-panda/blob/main/skills/panda-panda-panda/SKILL.md)** | Deterministic CAD/assembly preview; `assemble-check --fail-on-collision`; fit-test and measurement tools; print-in-place joint clearance; multi-part assembly guide; deterministic `.3mf` packing; multi-plate split on overflow; zero-warning Bambu CLI slice gate. | Explicit printer table includes **`a1`/`a1_mini`** and the packing workflow supports those profiles. | **83 stars**; skills.sh page unavailable/404, so installs **unverified**. | **Strongest explicit multipart/fit/pack candidate.** Still does not explicitly say “export each color as a separate no-AMS print”; its workflow assumes AMS-aware packing and loaded-spool checks. |
| **[forgent3d](https://github.com/forgent3d/forgent3d-skills/blob/main/skills/forgent3d/SKILL.md)** | build123d and OpenSCAD routes; exact B-rep measurement; assemblies/mates/motion; export to STEP/STL/**3MF**/GLB/OBJ; rendered snapshots and build checks. | No Bambu or A1 claim in the skill. | **10 stars** ([API](https://api.github.com/repos/forgent3d/forgent3d-skills)); **71 installs** ([skills.sh](https://www.skills.sh/forgent3d/forgent3d-skills/forgent3d)). | **Best general CAD foundation** for parametric parts and assemblies, but Bambu compatibility and color separation would be an integration/inference, not verified support. |
| **[openscad-cad-skills](https://github.com/Altern92/openscad-cad-skills/blob/main/openscad-cad/SKILL.md)** | OpenSCAD CLI render/verify/export to STL/3MF; explicitly says multipart assemblies require the companion `scad-modeler` skill; fit-critical holes require a calibration coupon and measured profile; dimensional assertions/validation. | No Bambu or A1 claim. | **0 stars** ([API](https://api.github.com/repos/Altern92/openscad-cad-skills)); no verified skills.sh listing/install count. | **Best explicit fit discipline among OpenSCAD candidates**, but not an end-to-end Bambu or no-AMS color workflow. |
| **[openscad-skills](https://github.com/joaorura/openscad-skills)** | OpenSCAD project structure, BOSL2 attachment/anchors, workflow planning and boardgame-insert specialization. | No Bambu or A1 claim; the README describes OpenSCAD skills, not printer integration. | **6 stars** ([API](https://api.github.com/repos/joaorura/openscad-skills)); **3 total installs** across its three skills ([skills.sh](https://www.skills.sh/joaorura/openscad-skills)). | Useful modeling guidance, but weaker evidence for multipart fit gates, export orchestration, or Bambu compatibility. |

## Separate pieces by color without AMS

- **Explicitly supported:** separate **multipart assemblies** and separate **colors** are each present in the strongest candidates, but no reviewed `SKILL.md` explicitly promises the exact combined behavior “take a multi-color design, split it into one printable file/plate per color, and guide manual filament swaps on an A1 with no AMS.”
- **Explicitly not equivalent:** `bambu-studio-ai` says its multi-color path uses a textured model and creates a Bambu project with filaments; Bambu Lab’s official A1 page frames multi-color around **AMS lite**. That is not evidence of no-AMS per-color export.
- **Reasonable but unverified inference:** a CAD model whose colored regions are separate solids can likely be exported/packed as separate parts and printed one color at a time, but the reviewed skills do not document the required color-to-part extraction, plate naming, manual swap instructions, or assembly/registration guarantees. Do not select a candidate on this inference alone.

## Bottom line

1. Choose **bambu-studio-ai** when A1/Bambu Studio integration, analysis, preview and ordinary parametric printing matter most.
2. Choose **panda-panda-panda** when multipart assemblies, fit checks, deterministic `.3mf` packaging and Bambu slicing gates matter most; validate its more operationally invasive workflow before adoption.
3. Use **forgent3d** or **openscad-cad-skills** as CAD-focused complements, not as verified Bambu/A1 skills.
4. For the stated **no-AMS color workflow**, require an additional acceptance test or a small wrapper skill that explicitly exports named per-color parts/plates and documents manual color changes. None of the reviewed candidates clears that requirement from primary-source evidence alone.

## Unresolved evidence gaps

- No candidate’s primary `SKILL.md` explicitly documents **A1 + no AMS + separate per-color exports** as one tested workflow.
- No reviewed source proves that generated/packed `.3mf` files are accepted by a real A1 without user-side Bambu Studio inspection and slicing.
- GitHub stars and skills.sh installs are snapshots, not quality or reliability measures; the two metrics are not interchangeable. Panda’s skills.sh count was unavailable because the repository skill page returned 404.
- I did not treat underlying tool popularity (OpenSCAD, Blender, build123d, Bambu Studio) as skill popularity.
