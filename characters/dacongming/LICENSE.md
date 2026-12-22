# 大聰明 Dacongming — Artwork License / 美術資產授權

本角色包內的立繪、拆件 PNG、頭像與 rig 資料為原創角色「大聰明」的資產，
著作權屬於 **老張**，不適用 LangCore Live2D Studio 倉庫的 AGPL-3.0 或其預設授權，
而是依本文件條款使用。

The artwork, layered PNG parts, portrait and rig data in this pack belong to the
original character "Dacongming" and are © 老張. They are not covered by the
LangCore repository's AGPL-3.0 or default artwork license.

## License / 授權

- 僅供**非商業測試**用途（Live2D 拆件與綁定流程驗證）。
- 未經著作權人書面同意，不得商業使用、公開散布、再授權或上傳至公開倉庫。
- Non-commercial test use only. No commercial use, redistribution,
  sublicensing, or publication without the copyright holder's prior written
  permission.

## Provenance / 素材來源

- Source illustration: AI-generated master sheet (`master.png`, 1024×1536),
  decomposed into 21 full-canvas layers with an image model on a magenta
  background and keyed to RGBA with custom PIL code; no LangCore repository
  scripts were executed.
- Layers were color-corrected toward the master with per-layer, per-channel
  linear fits on their visible pixel sets (see `colorfix_report.json` in the
  working folder).
- The pack (864×1152 canvas, 23 rig parts) was assembled by hand-written code
  following the LangCore schema-2 pack format; rig pivots and anatomy values
  are estimates modelled on the repo's built-in `ai-claude` pack.
