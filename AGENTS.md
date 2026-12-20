# Concept-first 3D modelling

For each new model or redesign, follow these steps in order:

1. **Generate a concept sheet.** Use the user's brief and references to create a turnaround with six labelled orthographic views (front, back, left, right, top, bottom) and a three-quarter view. Use a neutral background and keep the whole subject visible. Check that proportions, materials and asymmetric details agree across views.
2. **Show the sheet.** Save a versioned image in the project and display it to the user before requesting approval. Identify the asset and version.
3. **Get explicit approval.** Use OpenCode's `question` tool to ask whether to build that exact version in Blender. Offer **Approve and model**, **Revise concept**, and **Stop**. For revisions, return to step 1 with the feedback. Approval applies only to the displayed asset and version.
4. **Build in Blender via MCP** only after explicit approval through `question`. Until then, keep Blender read-only: no blockouts, imports or 3D generation. Chat feedback, silence, cancellation or an unavailable question tool cannot authorize modelling. After building, compare the model against the approved views and show the user a preview.
