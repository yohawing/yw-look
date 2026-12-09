# Changelog

## v0.5.1 (2026-12-09)

### Public update summary

```json
{
  "ja": [
    "タイムラインがファイルのフレームレートでフレームを数えるようになりました。これまでは全形式で30fps固定だったため、24fpsや60fpsのファイルではフレーム番号・コマ送り・ループ範囲がDCCと合いませんでした。USDは開始タイムコードから番号を振ります。"
  ],
  "en": [
    "The timeline now counts frames at each file's own frame rate. It was fixed at 30 fps for every format, so frame numbers, frame stepping, and loop ranges did not match the DCC for 24 or 60 fps files. USD frames are numbered from the stage's start time code."
  ]
}
```

### Timeline and playback

- Count timeline frames at the file's frame rate instead of a fixed 30 fps: USD `timeCodesPerSecond`, the FBX scene frame rate, BVH `Frame Time`, 30 for VMD, and the most common key interval for glTF and other formats, snapped to a standard rate. Frame numbers, ticks, frame stepping, loop bounds, and seeking follow that rate, and the fps label shows it.
- Number USD frames in the new renderer from the stage's start time code, so a stage starting at 1001 shows frame 1001.
- Use USD `framesPerSecond` when `timeCodesPerSecond` is not authored, as OpenUSD does, for both playback timing and the timeline.
- Show the same frame rate in the Info tab as on the timeline.

### Known limitations

- The new renderer requires DirectX 12; without it, USD is shown in the WebGL viewport.
- USD frames in the WebGL viewport are still numbered from zero.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this candidate.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This release targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: The candidate installer, updater signature, public feed, installation, restart, and settings retention require verification against this release. Previous release results do not verify this candidate.

## v0.5.0 (2026-12-07)

### Public update summary

```json
{
  "ja": [
    "WindowsでUSDを新しいGPU描画エンジンで表示します。大きなシーンの読み込みと操作が速くなり、材質、発光テクスチャ、サブディビジョン、スキン・ブレンドシェイプ、カメラとライトのアニメーションの表示が改善しました。DirectX 12が使えない環境では従来の表示に自動で切り替わります。",
    "タイムラインへ音声をドロップして、アニメーションと同期再生できます。ループ範囲の編集、数値入力、ショートカットも追加しました。",
    "照明プリセットを「デフォルト」「スタジオ」「屋外」「なし」に整理しました。選択したオブジェクトを輪郭線で示し、タブを切り替えても開いているシーンを保持します。F5とCtrl+Rで開いているファイルを読み直せます。",
    "USDの材質・モーフ・メタデータ表示、FBXのシェイプキー、IFCの読み込み、MMDのカメラフィットを改善しました。Windows x64向けの無料安定版です。β版トークンを削除すると安定版の更新を確認できます。"
  ],
  "en": [
    "USD files on Windows now open in a new GPU renderer: faster loading and navigation for large scenes, and better materials, emissive textures, subdivision surfaces, skinned and blend-shape animation, and animated cameras and lights. Without DirectX 12, the viewer switches to the previous renderer automatically.",
    "Drop audio onto the timeline and play it in sync with animation, with loop-range editing, numeric input, and shortcuts.",
    "Lighting presets are simplified to Default, Studio, Outdoor, and None. Selected objects are outlined, open tabs keep their scenes, and F5 or Ctrl+R reloads the current file.",
    "Improve USD materials, morphs, and metadata, FBX shape keys, IFC loading, and MMD camera framing. This free stable release targets Windows x64. Remove the beta token to check for stable updates."
  ]
}
```

This stable release collects v0.4.3-beta.1 through v0.5.0-beta.3. Changes since v0.5.0-beta.3 are listed last.

### Rendering

- Render USD on Windows with a new wgpu-based renderer, chosen automatically. Files or features it cannot show fall back to the WebGL viewport silently, and GPU adapter, device, frame, or render-thread failures fall back without crashing.
- Retain USD composition between edits and reuse unchanged GPU resources for variant switches, payload changes, and reloads.
- Render UsdPreviewSurface materials including RGB specular, emissive textures, second-UV PBR maps, opacity, and displayColor fallbacks; render subdivision surfaces, fixed-topology point samples, skinning and blend shapes on the GPU, and authored camera, distant-light, and SphereLight tracks.
- Draw USD meshes as their control cages by default, matching usdview, and draw wireframes on GPU-deformed meshes.
- Decode USD textures at full size up to the GPU's maximum texture size instead of failing above 8192 px.
- Make the lighting presets exclusive: Default, Studio, Outdoor, and None. Saved Neutral settings migrate to Default.
- Unify WebGL rendering through the MSAA composer and remove FXAA. Release render targets and WebGL contexts when viewports close.

### Viewing and inspection

- Replace selection tint with visible and hidden-edge outlines for supported geometry; IFC keeps its selection color. Clicking a GeomSubset selects its parent mesh.
- Add GPU selection, focus, Outliner visibility, the UV checker and overlay, UV channel switching, texture inspection, and skeleton, camera, and light helpers to the new renderer.
- Retain open scenes when switching tabs, and share and persist view preferences across tabs.
- F5 and Ctrl+R reload the current file. Show USD list-operation metadata in the prim inspector.
- Scale bone helpers to the model dimensions, improve grid and depth handling, and keep the HUD clear of the timeline. Diagnostics show the renderer, graphics API, draw calls, GPU resources, and frame rate.
- Register Explorer thumbnails for files shown in the new renderer.

### Timeline and playback

- Add audio drops, including in an empty viewer, and synchronize audio with animation playback.
- Support audio placement before frame zero, loop-range editing, shared numeric controls, and timeline shortcuts.
- Keep manual morph overrides during playback and seeking.

### Formats and reliability

- Update the OpenUSD reader to 0.9.0 and three-mmd-loader to 0.9.1.
- Improve USD collection material bindings, MaterialX graph approximation, RealityKit unlit materials, opacity, binary USDZ root detection, and retained blend shapes.
- Suppress generic USD skeleton and animation-range warnings.
- Fix FBX shape keys on material-split meshes, the IFC Fragments WASM filename, and IFC wireframe geometry retention.
- Improve MMD camera framing and CLI screenshot framing for rotated models.
- Resolve Windows file shortcuts before routing dropped assets, and quit with a logged reason when the main window cannot be created.

### Changes since v0.5.0-beta.3

- Add `--ui-scale` and `--window-size` command-line options for rendering the UI at a fixed scale.
- Stop showing the "previous session ended unexpectedly" banner in a second window while the first one is still running.

### Known limitations

- The new renderer requires DirectX 12; without it, USD is shown in the WebGL viewport.
- USD spline-authored transform animation is not played; such files open in their static pose.
- MaterialX surfaces use the existing approximation; generated MaterialX shading is not included.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.
- Removing a beta token changes the update channel but does not itself change the installed version.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this candidate.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This release targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: The candidate installer, updater signature, public feed, installation, restart, and settings retention require verification against this release. Previous release results do not verify this candidate.

## v0.5.0-beta.3 (2026-12-04)

### Public update summary

```json
{
  "ja": [
    "USDの発光（emissive）テクスチャを表示します。ライティングを焼き込んだモデルが黒く表示される問題を修正しました。",
    "USDのテクスチャをGPUの上限まで元の解像度で表示します。8192pxを超えるテクスチャがあると読み込みに失敗する問題も修正しました。",
    "ビューポートでGeomSubsetをクリックすると、親のメッシュを選択します。",
    "表示方式を切り替えた状態でタブを行き来すると、表示が崩れることがある問題を修正しました。診断欄にレンダラーとグラフィックスAPIを表示します。"
  ],
  "en": [
    "USD emissive textures are now shown, so models with baked lighting no longer render black.",
    "USD textures keep their full resolution up to the GPU limit, and textures wider than 8192 px no longer make the file fail to load.",
    "Clicking a GeomSubset in the viewport selects its parent mesh.",
    "Fixed broken rendering when switching tabs with a non-default display mode. Diagnostics show the renderer together with its graphics API."
  ]
}
```

### Rendering

- Read USD `emissiveColor` texture connections, including the `st1` primvar, for both renderers.
- Decode USD textures at full size up to 16384 px and shrink them only when they exceed the GPU's maximum texture size, instead of failing the stage above 8192 px.
- Keep display-mode materials registered when a scene is parked for a tab switch, which fixes a wgpu validation error and the fallback that followed.

### Viewing and inspection

- Select the parent Mesh when a GeomSubset is clicked in the viewport. Subsets remain selectable from the Outliner.
- Show the renderer as "Native (wgpu - <API>)" in Resources, with the GPU adapter name in a tooltip.

### Formats and reliability

- Keep the playback keyboard shortcuts attached while playing instead of rebinding them every frame.

### Known limitations

- Distribution is limited to Windows x64. The existing USD spline animation and MaterialX preview limitations still apply.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this candidate.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: Candidate installer, updater signature, supporter feed, installation, restart, and settings retention require verification against this release. Previous release results do not verify this candidate.

## v0.5.0-beta.2 (2026-12-01)

### Public update summary

```json
{
  "ja": [
    "照明プリセットを「デフォルト」「スタジオ」「屋外」「なし」に整理しました。デフォルトでも金属や光沢のある材質が自然に見えます。",
    "USDのメッシュをusdviewの既定と同じく細分割せずに表示します。スキンやブレンドシェイプで変形するメッシュのワイヤーフレームも変形に追従し、スケルトンやアニメーションがあるだけで出ていた警告をなくしました。",
    "タブを切り替えても開いているシーンを保持し、再読み込みを減らしました。",
    "モデルの単位に合わせたボーンの太さ、グリッドとHUDの表示を改善しました。診断欄で使用中のグラフィックスAPIを確認できます。"
  ],
  "en": [
    "Lighting presets are simplified to Default, Studio, Outdoor, and None. Default adds soft room reflections, so metallic and glossy materials look natural.",
    "USD meshes are shown without subdivision, matching usdview's default. Wireframes follow skinned and blend-shape deformation, and USD skeletons and animations no longer trigger warnings just by being present.",
    "Open tabs keep their scenes, so switching tabs reloads less often.",
    "Bone sizing follows the model's units, and the grid and HUD display have been improved. Diagnostics show the active graphics API."
  ]
}
```

### Rendering

- Make the lighting presets exclusive: Default, Studio, Outdoor, and None. Default lights with a key light and a neutral room environment that is never shown as the background, and HDRI presets no longer stack on the fixed lights. Saved Neutral settings migrate to Default.
- Draw USD meshes as their control cages by default, matching usdview, instead of refining meshes without an authored subdivision scheme. Remove the control-cage warning.
- Draw wireframes on GPU-deformed USD meshes.

### Viewing and inspection

- Retain open scenes when switching tabs and hide the previous scene while a new tab loads.
- Scale bone helpers to the model dimensions, improve grid and depth handling, and keep the HUD clear of the timeline.
- Show the active graphics API and expand resource diagnostics by default.

### Formats and reliability

- Suppress generic USD skeleton and animation-range warnings.
- Update three-mmd-loader to 0.9.1.

### Known limitations

- Distribution is limited to Windows x64. The existing USD spline animation and MaterialX preview limitations still apply.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this candidate.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: Candidate installer, updater signature, supporter feed, installation, restart, and settings retention require verification against this release. Previous release results do not verify this candidate.

## v0.5.0-beta.1 (2026-11-26)

### Public update summary

```json
{
  "ja": [
    "WindowsでUSDを新しいGPU描画エンジンで表示するようになりました。大きなシーンの読み込みと操作が速くなり、材質、サブディビジョン、スキン・ブレンドシェイプのアニメーション、カメラとライトのアニメーション、SphereLightの表示が改善しました。",
    "選択と輪郭、フォーカス、表示・非表示、UVチェッカーとUVオーバーレイ、UVチャンネル切替、テクスチャ表示、ボーンとシーンのカメラ・ライト表示を、新しい描画エンジンでも使えます。",
    "F5とCtrl+Rで開いているファイルを読み直せるようになりました。USDのPrim詳細にメタデータを表示し、Explorerのサムネイル登録にも対応しました。",
    "Windows x64向けのβ版です。DirectX 12が使えない環境やGPUの問題が起きたときは、従来の表示に自動で切り替わります。macOS版は配布しません。"
  ],
  "en": [
    "USD files on Windows now open in a new GPU renderer: faster loading and navigation for large scenes, and better materials, subdivision surfaces, skinned and blend-shape animation, animated cameras and lights, and SphereLights.",
    "Selection outlines, focus, visibility, the UV checker and overlay, UV channel switching, texture inspection, and skeleton, camera, and light helpers work with the new renderer.",
    "F5 and Ctrl+R reload the current file. The USD prim inspector shows metadata, and files shown in the new renderer get Explorer thumbnails.",
    "This beta targets Windows x64. Without DirectX 12, or when the GPU fails, the viewer falls back to the previous renderer automatically. No macOS build is distributed."
  ]
}
```

### Rendering

- Render USD on Windows with a new wgpu-based renderer, chosen automatically. Files or features it cannot show fall back to the WebGL viewport silently, and GPU adapter, device, frame, or render-thread failures fall back without crashing.
- Retain USD composition between edits and reuse unchanged GPU resources for variant switches, payload changes, and reloads.
- Render UsdPreviewSurface materials including RGB specular, second-UV PBR maps, opacity, and displayColor fallbacks; render subdivision surfaces, fixed-topology point samples, skinning and blend shapes on the GPU, and authored camera, distant-light, and SphereLight tracks.
- Allocate render targets only when needed and lose WebGL contexts when a viewport closes, so opening and closing files no longer accumulates GPU memory.

### Viewing and inspection

- Add GPU click selection, selection outlines, focus selected, Outliner visibility, the 3D UV checker, UV overlay, UV channel switching, texture inspection, and skeleton, joint label, camera, and light helpers to the new renderer.
- F5 and Ctrl+R reload the current file instead of the page.
- Show USD list-operation metadata in the prim inspector, and keep Home as frame-all on animated files.
- Register Explorer thumbnails for files shown in the new renderer.
- Report the renderer, draw calls, GPU resources, and frame rate in diagnostics.

### Formats and reliability

- Update the OpenUSD reader to 0.9.0 and anchor missing-asset probes at the arc's own layer; stop re-probing every reference against every layer.
- Carry the UsdPreviewSurface specular workflow into WebGL, and keep opaque and translucent displayColor fallbacks apart.
- Resolve Windows file shortcuts before routing dropped assets.
- Quit with a logged reason instead of panicking when the main window cannot be created.

### Known limitations

- The new renderer requires DirectX 12; without it, USD is shown in the WebGL viewport.
- USD spline-authored transform animation is not played; such files open in their static pose.
- MaterialX surfaces use the existing approximation; generated MaterialX shading is not included in this build.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this candidate.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: Candidate installer, updater signature, supporter feed, installation, restart, and settings retention require verification against this release. Previous release results do not verify this candidate.

## v0.4.3-beta.1 (2026-11-01)

### Public update summary

```json
{
  "ja": [
    "タイムラインへ音声をドロップして、モデルのアニメーションと同期再生できるようになりました。音声の配置、ループ範囲、数値入力とショートカットも改善しました。",
    "選択アウトライン、UVチェッカーとオーバーレイ、ビュー設定の保存、形式共通のシェイプキー操作を改善しました。",
    "USDの材質・モーフ、FBXのシェイプキー、IFCの読み込みとワイヤーフレーム、MMDのカメラフィットを改善しました。",
    "Windows x64向けのβ版です。USDの一部の表現と大きなモーフには制限があり、macOS版は配布しません。"
  ],
  "en": [
    "Drop audio onto the timeline and play it in sync with model animation, with improved audio placement, loop ranges, numeric editing, and shortcuts.",
    "Improve selection outlines, UV checker and overlay controls, saved view preferences, and shared shape-key controls across formats.",
    "Improve USD materials and morphs, FBX shape keys, IFC loading and wireframes, and MMD camera framing.",
    "This beta targets Windows x64. Some USD features and large morphs remain limited; no macOS build is distributed."
  ]
}
```

### Timeline and playback

- Add audio drops, including in an empty viewer, and synchronize audio with animation playback.
- Support audio placement before frame zero, loop-range editing, shared numeric controls, and timeline shortcuts.
- Refine playback bounds and zoom limits, and hide loop overlays when looping is disabled.

### Viewing and inspection

- Unify viewport rendering through the MSAA composer and remove FXAA, preserving solid backgrounds with ambient occlusion and selection outlines.
- Replace selection tint with visible and hidden-edge outlines for supported geometry; retain the IFC selection color.
- Share view preferences across tabs and persist them, including the UV checker toggle.
- Improve the labelled UV checker and large-mesh UV overlays, and share morph controls across formats.
- Keep manual morph overrides during playback and seeking; show loading progress during USD variant reloads.
- Improve USD panel layout, long names, layer hierarchy, and compact loading details.
- Correct camera helper projections, add the B shortcut for skeleton bones, and improve MMD camera framing.

### Formats and reliability

- Improve USD collection material bindings, binding strength, MaterialX graph approximation, RealityKit unlit materials, opacity, and binary USDZ root detection.
- Retain supported USD blend shapes as morph targets with sparse accessors and report extraction warnings.
- Fix FBX shape keys on material-split meshes and their weights.
- Fix the IFC Fragments WASM filename and wireframe geometry retention.
- Recover missing development thumbnail providers and preserve them across updates.
- Allow the supporter feed to serve stable releases and recognize content-identical beta merges during site publication.
- Fix CLI screenshot framing so rotated models, including Z-up STL, fit inside the image.

### Known limitations

- USD in-between blend shapes use primary targets only in the retained-morph path; unsupported features produce diagnostics or reject extraction.
- Models whose morph textures exceed WebGL limits are rejected. The original HumanFemale and chameleon assets still require candidate-specific native verification.
- IFC retains its selection color instead of the visible/hidden-edge outline used by other supported geometry.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this candidate.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: Candidate installer, updater signature, supporter feed, installation, restart, and settings retention require verification against this release. Previous release results do not verify this candidate.

## v0.4.2 (2026-10-24)

### Public update summary

```json
{
  "ja": [
    "Windows Explorerとアプリ内のサムネイルを改善し、使用中に登録が変更された場合の復旧とエラー表示を追加しました。",
    "ファイル・材質・テクスチャ一覧の表示を保持し、ビュー設定パネルの切り離し、UVチェッカー、HDRI背景を追加しました。Wキーでワイヤーフレームを切り替えられます。",
    "USD、EXR、Meshopt圧縮GLBの読み込みを改善しました。MMDローダーを0.8.5へ更新し、IK・付与回転とシーク時の動作を改善しました。",
    "Windows x64向けの無料安定版です。HumanFemaleの読み込みとchameleonのテクスチャ表示には未解決の問題があります。β版トークンを削除すると安定版の更新を確認できます。"
  ],
  "en": [
    "Improve Windows Explorer and in-app thumbnails, recover registration changes during a session, and report registration failures.",
    "Retain file, material, and texture list views, and add detachable viewport settings panels, a UV checker, and HDRI backgrounds. Toggle wireframe with W.",
    "Improve USD, EXR, and Meshopt-compressed GLB loading. Update the MMD loader to 0.8.5 with improvements to IK, append rotation, and seeking.",
    "This free stable release targets Windows x64. HumanFemale loading and chameleon texture display have unresolved issues. Remove the beta token to check for stable updates."
  ]
}
```

### Files and thumbnails

- Add Windows Explorer thumbnails independently of default application settings, with installation-owned registration and cleanup.
- Recover registration changes before thumbnail generation and saving, recognize differently formatted paths from the same checkout, and surface unresolved registration failures.
- Retain list/grid modes for the Files, Materials, and Textures tabs and cache thumbnails across folder navigation.
- Preview additional image formats and replace the current asset on ordinary drops while retaining explicit new-tab actions.

### Viewing and formats

- Add a UV checker, HDRI environment presets, and inspection of USD material libraries without geometry.
- Open viewport settings on click, detach panels by their handles, and keep dropdowns from changing panel layouts.
- Toggle wireframe with W; remove Z display-mode cycling. Fly-camera navigation retains W for forward movement.
- Improve static USD blend shapes, rigid skin bindings, sparse and long transform animations, texture transforms, opacity textures, and alpha cutoffs.
- Fix DWA-compressed EXR and Meshopt-compressed GLB decoding. Exclude generated USD textures from thumbnail dependencies.
- Update `@yohawing/three-mmd-loader` from 0.8.4 to 0.8.5, including mmd-anim 0.5.3 improvements to IK and append rotation and IK-history reset on seeking, pose reset, and motion changes.
- Improve camera framing and defer unused loader chunks during startup; update ufbx and rustls.

### Known limitations

- HumanFemale loading failures and the reported chameleon texture/variant issue remain open pending native re-verification with the original assets.
- Explorer thumbnails do not establish support for every feature of a model.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.
- Removing a beta token changes the update channel but does not itself change the installed version.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this candidate.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This release targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: The candidate installer, updater signature, public feed, installation, restart, and settings retention require verification against this release. Previous release results do not verify this candidate.

## v0.4.2-beta.3 (2026-10-22)

### Public update summary

```json
{
  "ja": [
    "ビュー内の設定メニューをクリックで開く操作に統一し、上端のハンドルをドラッグして切り離せるようにしました。",
    "選択肢を開いても設定パネルのレイアウトが変わらないようにし、ツールチップと照明・グリッドの表示を整理しました。",
    "USD変換で生成されるテクスチャをサムネイルの依存情報から除外しました。",
    "Windows x64向けの支援版βです。有効なβ版トークンが必要です。HumanFemaleとchameleonの既知問題は、対象原本での再検証が完了していません。"
  ],
  "en": [
    "Open viewport settings menus by clicking their icons, and detach panels by dragging the handle along the top edge.",
    "Keep panel layouts stable when opening dropdown choices, restore toolbar tooltips, and simplify lighting and grid labels.",
    "Exclude textures generated during USD conversion from thumbnail dependency metadata.",
    "This supporter beta targets Windows x64 and requires a valid beta token. Known HumanFemale and chameleon issues have not yet been re-verified with the original assets."
  ]
}
```

### Viewport controls and thumbnails

- Open settings panels on click and keep them open on repeated trigger activation.
- Detach and reposition panels by dragging their top handle; close detached panels with the close button.
- Float dropdown choices outside the panel layout while retaining readable labels and trigger widths.
- Restore toolbar hover tooltips and remove redundant lighting and grid notes and the HDRI source button.
- Exclude generated USD textures from thumbnail dependencies.

### Known limitations

- HumanFemale loading failures and the reported chameleon texture/variant issue remain open pending native re-verification with the original assets.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this beta.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: The candidate installer, updater signature, supporter feed, installation, restart, and settings retention require verification against this release. Previous beta results do not verify this candidate.


## v0.4.2-beta.2 (2026-10-20)

### Public update summary

```json
{
  "ja": [
    "ファイル・テクスチャ一覧のリスト／グリッド表示とサムネイルを改善し、ファイル・マテリアル・テクスチャの各サイドバータブの表示方法を再起動後も保持します。",
    "Windowsのサムネイル表示を既定のアプリ設定から独立させ、画像プレビューとEXR・Meshopt圧縮GLBの読み込みを改善しました。",
    "通常のドロップで現在のアセットを置き換えるよう修正し、USDのテクスチャ変換、不透明度テクスチャ、アルファカットオフの処理を改善しました。",
    "Windows x64向けの支援版βです。有効なβ版トークンが必要です。HumanFemaleとchameleonの既知問題は、対象原本での再検証が完了していません。"
  ],
  "en": [
    "Improve list/grid views and thumbnails for files and textures, and retain the view mode of each Files, Materials, and Textures sidebar tab across restarts.",
    "Enable Windows thumbnails independently of default application settings, and improve image previews, EXR decoding, and Meshopt-compressed GLB loading.",
    "Replace the current asset on ordinary drops and improve USD texture transforms, opacity textures, and alpha cutoffs.",
    "This supporter beta targets Windows x64 and requires a valid beta token. Known HumanFemale and chameleon issues have not yet been re-verified with the original assets."
  ]
}
```

### Files and thumbnails

- Share compact list/grid views across asset lists and retain view modes for the Files, Materials, and Textures sidebar tabs across restarts.
- Keep file thumbnails while navigating folders and use the Windows persistent thumbnail cache.
- Register Explorer thumbnails independently of default file applications and guard against stale Windows UserChoice entries.
- Preview ordinary image sources in the file browser and improve additional image-format handling.
- Replace the current asset on ordinary drops; retain explicit new-tab drop behavior.

### Viewing and formats

- Decode Meshopt-compressed GLB files in both the viewer and model worker.
- Fix DWA-compressed EXR decoding and preserve diagnostic paths.
- Convert USD texture transforms for flipped V coordinates and read opacity textures and alpha cutoffs.

### Known limitations

- HumanFemale loading failures and the reported chameleon texture/variant issue remain open pending native re-verification with the original assets. These USD changes do not establish acceptance of either full case.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this beta.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: The candidate installer, updater signature, supporter feed, installation, restart, and settings retention require verification against this release. Previous beta results do not verify this candidate.

## v0.4.2-beta.1 (2026-10-07)

### Public update summary

```json
{
  "ja": [
    "Windows Explorerでyw-look対応モデルのサムネイルを表示できるようにしました。アプリ内ではUVチェッカー、HDRI背景、材質ライブラリの確認を追加しました。",
    "USDの静的ブレンドシェイプ、rigid skin binding、長い・疎なtransformアニメーションの処理を改善しました。",
    "ビューとファイル一覧の操作、カメラのフィット、起動時の読み込み、同梱ライブラリを更新しました。",
    "Windows x64向けの支援版βです。有効なβ版トークンが必要です。HumanFemaleの一部ファイルは読み込めず、chameleonのテクスチャ表示には未解決の問題があります。"
  ],
  "en": [
    "Show thumbnails for yw-look model formats in Windows Explorer. Add a UV checker, HDRI backgrounds, and material-library inspection in the app.",
    "Improve handling of static USD blend shapes, rigid skin bindings, and long or sparse transform animations.",
    "Refine viewport and file-list controls, camera framing, startup loading, and bundled libraries.",
    "This supporter beta targets Windows x64 and requires a valid beta token. Some HumanFemale files still fail to open, and chameleon textures have an unresolved display issue."
  ]
}
```

### Viewing and formats

- Add cached viewport thumbnails for yw-look model formats in Windows Explorer, with installation-owned registration and cleanup.
- Add a UV checker, bundled HDRI environment presets, and inspection of USD material libraries without geometry.
- Support static USD blend shapes and rigid skin bindings. Preserve constant and sparse USD transform samples and bound long animation tracks by their composed ranges.
- Improve viewport controls, file inspection, and camera-aware model framing. Defer unused loader chunks during startup.
- Update ufbx and rustls, including decoder hardening and TLS validation fixes.

### Known limitations

- Some original files under HumanFemale still fail to open. The failing entry points and cause have not yet been isolated; earlier success with one sample does not cover the whole set.
- Textures are missing in `chameleon_anim_mtl_variant.usdz` in the reported case. Initial display and Green/Blue variant switching still need correction and native re-verification.
- Explorer thumbnails are scoped to formats registered by yw-look. A thumbnail does not prove that every model feature or texture will render correctly in the app.
- Windows artifacts intentionally omit Authenticode and may show an unknown-publisher or SmartScreen warning. macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this beta.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows x64 only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: This entry prepares a beta candidate. The candidate installer, updater signature, supporter feed, actual installation, restart, and settings retention must be checked against the published release. Previous beta results do not verify this candidate.

## v0.4.1 (2026-10-05)

### Public update summary

```json
{
  "ja": [
    "タブを切り替えてもモデルとUSDの読み込みを保持。ファイル一覧・履歴からタブや新しいウィンドウを選んで開けるように改善。",
    "オブジェクトの表示切り替え、選択判定、右ドラッグのカメラ操作を改善。FBXのDDSテクスチャ、BVHの位置チャンネル、EXR画像の向きを修正。",
    "表示設定と統計表示を再起動後も保持し、更新インストール前に設定の保存完了を待つように修正。設定に公式サイト・ガイド・更新履歴へのリンクを追加。",
    "Windows x64向けの無料安定版です。β版トークンを削除すると安定版の更新を確認できますが、インストール済みの版は削除操作だけでは変わりません。"
  ],
  "en": [
    "Retain models and pending USD loads across tab switches, and choose a tab or a new window when opening files from lists and history.",
    "Improved object visibility, picking, and right-drag camera navigation. Fixed FBX DDS textures, BVH position channels, and EXR image orientation.",
    "Retain display settings and statistics across restarts, wait for settings to finish saving before update installation, and add website, guide, and update history links to Settings.",
    "This free stable release targets Windows x64. Removing a beta token lets you check the stable update channel but does not itself change the installed version."
  ]
}
```

### Files, tabs, and startup

- Retain model resources and pending USD loads across tab switches, avoid duplicate restoration, and retain the previous display if an additional payload fails.
- Use list and history clicks to replace the current asset. Context menus can explicitly open a tab or a new window, detach tabs, and copy names and paths.
- Route tab-bar and Ctrl drops to a new tab. Windows external opens follow the tab preference; explicit new-window requests remain separate.
- Detect changes to resolved glTF external buffers and images when returning to a tab.
- Overlap startup preparation and defer unused image lighting work.

### Viewing and formats

- Add per-object visibility controls and improve GPU picking, including multi-material and MMD meshes. Avoid repeated whole-scene layer updates during picking warmup.
- Share equivalent MMD body/outline geometry layouts while preserving source geometry ownership.
- Use pointer capture for right-drag camera navigation and release navigation on focus loss.
- Correct FBX DDS orientation and native texture previews, allow more time for native FBX conversion, align BVH position channels with Blender, and display MMD comments.
- Use a dropdown for environment maps, fix foreground ambient-occlusion overlap and OpenEXR orientation, and use GTAO with ambient occlusion off by default.
- Clarify USD Points and splat warnings. Windows Explorer thumbnails are not included.

### Settings and updates

- Fix the close button leaving the app open, retain display settings and the statistics overlay across restarts, and preserve history, beta tokens, and loader packs when resetting settings.
- Wait for queued settings and viewport edits to finish saving before handing a downloaded update to the installer. A failed save prevents installation.
- Add official website, user guide, update history, and bug report links to Settings, and reorganize image and projection controls.
- Publish bilingual update history after verifying release delivery. Windows release installers are named `yw-look_0.4.1_Windows_x64-setup.exe`.

### Known limitations

- The stable installer requires no beta token. The supporter feed continues to select beta.3; publishing this stable release does not move token holders to it. Remove the token and check the stable channel to request a newer stable version. The actual beta-to-stable install, restart, and settings roundtrip remains unverified.
- Native OS drag delivery and Ctrl detection remain unverified end to end. Injected events do not prove an OS drag.
- Dependency detection uses file metadata and known loader paths. Active-tab edits, OBJ/MTL, nested USD references or payloads, and changes preserving file metadata may require an explicit reload. Some animated USD assets still fail on initial loading.
- Windows artifacts intentionally omit Authenticode; Windows may show an unknown-publisher or SmartScreen warning. Updater signature verification remains required.
- macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for v0.4.1.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: v0.4.1 targets Windows only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: This entry prepares the stable release candidate. Published installer signatures, digests, public mirror, anonymous feed retrieval, bilingual history publication, clean installation, and actual update/restart/settings retention must be checked after publication. Previous beta distribution checks do not verify this candidate.

## v0.4.1-beta.3 (2026-10-03)

### Public update summary

```json
{
  "ja": [
    "タブを切り替えてもモデルとUSDの読み込みを保持し、読み込み途中のタブへ戻れるように改善。",
    "ファイル一覧・履歴の右クリックからタブや新しいウィンドウを選択でき、開いているタブの分離とテキスト・パスのコピーに対応。",
    "オブジェクトの表示切り替え、選択判定、右ドラッグによるカメラ操作を改善。FBXのDDSテクスチャの向きとBVHの位置チャンネルを修正。",
    "Windows x64向けの支援版βです。有効なトークンが必要で、トークンを削除してもインストール済みのβ版は安定版へ戻りません。"
  ],
  "en": [
    "Retain models and USD loading across tab switches, including returning to tabs while loading is still in progress.",
    "Open files from list and history context menus in a tab or a new window, detach existing tabs, and copy text and paths.",
    "Improved object visibility controls, picking, and right-drag camera navigation. Fixed FBX DDS texture orientation and BVH position channels.",
    "This supporter beta targets Windows x64 and requires a valid token. Removing the token does not downgrade an installed beta to stable."
  ]
}
```

### Files, tabs, and startup

- Keep model resources and pending USD loads alive across tab switches, restore tab state without duplicate loading, and retain the previous display after an additional payload fails.
- Use list and history clicks to replace the current asset. Context menus can explicitly open a tab or a new window, and tabs can be detached after a successful process launch.
- Route tab-bar and Ctrl drops to a new tab, preserve existing-tab selection, and show the intended drop destination.
- Route Windows external opens to the running application when opening in tabs is enabled; explicit new-window requests remain separate.
- Overlap startup preparation and defer unused image lighting work.
- Add context-menu text editing and copying for names, paths, and displayed values.

### Viewing and formats

- Add per-object visibility controls in the outliner and improve GPU picking and selection of multi-material and MMD meshes.
- Share equivalent MMD body/outline geometry layouts while preserving source geometry ownership. Different material-group indices remain separate.
- Use pointer capture for right-drag fly-camera navigation and release navigation on focus loss.
- Correct FBX DDS texture orientation and native texture previews, and allow more time for native FBX conversion.
- Align BVH position-channel handling with Blender and show MMD comment fields.

### Development and release operations

- Add an isolated Windows Dev application with a distinct icon and local refresh command; Dev builds cannot install distributed updates.
- Prepare verified beta-feed delivery and bilingual public update-history publication after the release is published.

### Known limitations

- A valid supporter token is required. This prerelease is not mirrored to the public stable channel.
- Removing a token changes future update checks but does not downgrade an installed beta. A beta-to-stable installation roundtrip remains unverified.
- Native OS drag delivery and Ctrl detection have not been demonstrated end to end; injected-event checks are not equivalent to an OS drag.
- Nested USD dependency edits may require an explicit reload. Some animated USD assets still fail on initial loading.
- Windows artifacts omit Authenticode; Windows may show an unknown-publisher or SmartScreen warning. Updater signature verification remains required.
- macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this beta.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: This entry prepares a release PR. Signed installer delivery, automatic public update-history publication, installation, restart, and settings retention must be verified after publication.

## v0.4.1-beta.2 (2026-09-27)

### Public update summary

```json
{
  "ja": [
    "閉じるボタンでアプリが終了しない問題を修正。表示設定の保持と、履歴・β版トークン・ローダーパックを残す設定リセットを追加。",
    "画像の表示・投影コントロールを整理し、統計表示をオーバーレイメニューへ移動。",
    "アンビエントオクルージョンをGTAOへ変更し、既定ではOFFに設定。USDのst0テクスチャ座標に対応。",
    "Windows x64向けに、有効な支援版トークンを使ってアプリ内から取得できます。トークンの削除だけでは、インストール済みのβ版は安定版へ戻りません。"
  ],
  "en": [
    "Fixed the close button leaving the app open. Added retained display settings and a settings reset that preserves history, beta tokens, and loader packs.",
    "Reorganized image display and projection controls and moved asset statistics to the overlays menu.",
    "Switched ambient occlusion to GTAO, off by default, and added support for USD st0 texture coordinates.",
    "Available in the Windows x64 app with a valid supporter token. Removing the token does not downgrade an installed beta to stable."
  ]
}
```

### Settings and window controls

- Fixed the close button leaving the application open. Pending display preferences are saved before closing, with retry after a save failure.
- Added retained viewport settings and a settings reset action that preserves recent-file history, beta tokens, and installed loader packs.
- Prevented manual file opens from racing with startup settings restoration.
- Simplified the beta title, added external-link icons to support buttons, and improved confirmation dialog spacing and close controls.

### Images and rendering

- Combined image display and projection controls, removed redundant zoom presets and the pixel-grid option, and added inline slider resets.
- Moved asset statistics into the overlays menu as a single display toggle and kept the UV grid always visible during UV inspection.
- Switched ambient occlusion to GTAO, disabled it by default, and preserved transparent surfaces, wireframes, and helper rendering.
- Added support for USD assets that name their primary texture coordinates `st0`, including indexed UVs.

### Known limitations

- A valid beta token is required for the supporter update feed. This prerelease remains in the private repository and is not mirrored to the public stable channel.
- Removing a token changes future update checks but does not downgrade an installed beta.
- Windows artifacts omit Authenticode; Windows may show an unknown-publisher or SmartScreen warning. Updater signature verification remains required.
- macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this beta.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: The signed beta installer and token-gated delivery must be verified after publication. Installing, restarting, and retaining settings through the published updater remain unverified.

## v0.4.1-beta.1 (2026-09-25)

### Public update summary

```json
{
  "ja": [
    "有効な支援版トークンを設定すると、Windows x64 アプリ内でβ版の更新を確認できます。",
    "設定に公式サイト・ガイド・更新履歴・不具合報告へのリンクを追加。",
    "環境マップの選択をドロップダウンに変更し、AOの前景への重なりとEXRの上下反転を修正。",
    "β版は非公開リポジトリで配信します。公開GitHubリリースからはダウンロードできません。"
  ],
  "en": [
    "Save a valid supporter token to check for this Windows x64 beta in the app.",
    "Added website, guide, update history, and bug report links to Settings.",
    "Changed environment map selection to a dropdown and fixed foreground AO overlap and upside-down EXR previews.",
    "The beta is delivered through a private repository and is unavailable from public GitHub releases."
  ]
}
```

### Updates and support

- First Windows x64 supporter beta candidate. Existing app installations can check the beta feed after saving a valid supporter token in Settings.
- Added links to the official website, user guide, update history, and bug report page in Settings.
- Prepared a bilingual update history page for stable and supporter beta releases.

### Images and rendering

- Changed environment map selection to a dropdown in the lighting controls.
- Prevented ambient occlusion from darkening transparent and cutout foreground surfaces with occlusion from meshes behind them.
- Fixed upside-down OpenEXR image previews.

### Known limitations

- A supporter token is required to download the beta installer. The beta release is hosted in the private development repository and is not mirrored to the public release repository.
- Returning from an installed beta to stable requires a separately verified reinstall procedure; removing a token only changes future update checks.
- Windows artifacts intentionally omit Authenticode, so Windows may show an unknown-publisher or SmartScreen warning. Updater signature verification remains required.
- macOS distribution remains postponed.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for this beta.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This beta targets Windows only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Status: not verified
- Details: The signed beta release, token-gated download, and installed-app update roundtrip must be checked after publication.

## v0.4.0 (2026-09-24)

### Asset tabs and inspection

- Added asset tabs with independent display settings, camera framing, and playback state. Loaded GLB, PMX, and PMD models are retained in a bounded tab cache.
- Added read-only UV inspection, shared UV overlay controls, and per-tab asset statistics.
- Corrected indexed USD UV mapping across vertex, face-varying, uniform, and constant interpolation, and clarified MaterialX, Points, and animation-range inspection warnings.
- Added independent bone and joint overlays, authored camera and light helpers, field-of-view and orthographic controls, and separate grid and world-axis controls.
- Automatically show bones when opening bone-only assets or standalone motion previews, and align bone colors with the wireframe display.
- Improved framing in narrow viewports, kept toolbar popovers within the window, and preserved camera framing when toggling viewport guides.
- Added an action to reveal listed files in Windows Explorer and refreshed the application branding.

### Images and rendering

- Added image exposure and RGBA controls, pixel-accurate zoom, and equirectangular sky previews while preserving image navigation state.
- Fixed ambient occlusion with shared logarithmic depth, including orthographic views and switches between model formats.
- Updated the MMD runtime to the published three-mmd-loader 0.8.4 and connected manual morph overrides to paused playback, animation, seeking, and tab restoration.
- Avoided reloading models when saving unchanged loader settings.

### Updates and release infrastructure

- Added a saved beta token field for a separately configured supporter update feed. The feed is provisioned, while a beta release and end-to-end delivery verification remain pending; this release does not announce beta access for sale.
- Added source-side limits so supporter downloads serve only installers from the selected release. The deployed Worker still needs this change and a live rejection check.
- Added stable-release mirroring from the private development repository to the public distribution repository, including updater assets and changelog synchronization.
- Isolated native verification profiles and cleanup so test runs do not modify normal application settings, recent files, or file associations.
- Prepared bilingual product pages and guides; website publication is tracked separately from the desktop release.

### Known limitations

- This is a published Windows x64 NSIS release. Automated source checks passed locally; clean-environment packaged CLI validation, installation, and the published updater roundtrip remain pending.
- Windows artifacts intentionally omit Authenticode; unknown-publisher or SmartScreen warnings may appear. Updater signature verification remains required.
- macOS distribution, Developer ID signing, and notarization remain postponed until the paid Apple Developer Program is resumed.
- Beta delivery requires a valid token and a published beta release. The provisioned feed has not passed the beta update roundtrip.
- Model retention is limited to the active tab and up to two inactive GLB/PMX/PMD tabs; other formats may reload when switching tabs.
- Timeline-internal translation, native language-change behavior, and native Chinese/Korean language review remain unverified. Chinese support covers Simplified Chinese.
- CAD runtimes remain grouped in Settings; the NSIS component page does not separately install or remove the CAD Loader Pack.
- USD and CAD previews retain their documented bounded-format limitations, including the upstream USDC integer-compressed float-array decoding limitation.
- MMD physics remains disabled by default.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: Authenticode is intentionally omitted. Clean-environment SmartScreen behavior has not been verified for v0.4.0.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: v0.4.0 targets Windows only; no macOS artifact or signing validation is included.

#### GitHub Release install and updater roundtrip

- Windows: not verified — clean installation and updating from v0.3.5 through the published feed remain pending.
- macOS: not verified — no macOS updater artifact is planned for v0.4.0.

## v0.3.5 (2026-09-17)

### Viewer and workflow

- Added persisted English, Japanese, Simplified Chinese, and Korean UI selection, including loader-owned messages, shortcuts, and metadata labels.
- Added viewport ambient occlusion and corrected skinned bounds, visibility, and picking.
- Added diffuse texture thumbnails to the material list, grouped material parameters, and linked material texture slots to the Textures panel.
- Made selected-material navigation consistent across formats and clarified USD material inspection.
- Added external file-change notifications and reload actions that preserve preview state.
- Consolidated update controls in App Updates, exposed development build identity in the native title bar, and simplified the empty viewer screen.
- Refreshed the application icon and browser favicon.

### FBX fidelity and release reliability

- Preserved authored FBX mesh hierarchy, labels, bind transforms, and culling, including hair materials.
- Restored deferred texture pixels, corrected UV and texture-preview orientation, and preserved Blender shared base-color/alpha texture connections.
- Fixed draft release asset verification before publication.

### Known limitations

- Timeline-internal translation, native language-change behavior, and native Chinese/Korean language review remain unverified; Chinese support currently covers Simplified Chinese.
- CAD runtimes remain grouped in Settings; the NSIS component page does not separately install or remove the CAD Loader Pack.
- USD and CAD previews retain their documented bounded-format limitations. The upstream USDC integer-compressed float-array decoding limitation remains.
- Windows artifacts are intentionally distributed without Authenticode under the no-cost release policy; unknown-publisher or SmartScreen warnings may appear.
- v0.3.5 is Windows-only. macOS artifacts, Developer ID signing, and notarization remain postponed until the paid Apple Developer Program is resumed.
- Clean-environment packaged CLI validation, installation, and the published updater roundtrip remain unverified for this candidate.
- MMD physics remains disabled by default.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: This release intentionally omits Authenticode. Clean-environment SmartScreen behavior has not been verified for v0.3.5.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: v0.3.5 does not publish macOS artifacts. Signing, notarization, Gatekeeper, and macOS build validation remain unverified for this candidate.

#### GitHub Release install and updater roundtrip

- Windows: not verified — v0.3.5 is not published; clean installation and updating from v0.3.4 through the published feed remain pending.
- macOS: not verified — v0.3.5 is Windows-only and has no macOS updater artifact.

## v0.3.4 (2026-09-11)

### CAD preview

- Added bounded previews for IFC, Rhino 3DM, and Core 3MF assets and grouped them under the CAD Loader Pack setting.
- Added IFC element hierarchy, semantic selection, source-material inspection, and per-element color feedback using the shared outliner and material browser.
- Added Rhino mesh, Brep, extrusion, SubD, layer, instance, and basic-material preview with a native Windows helper; curve, point, and point-cloud objects are warned and skipped on Windows. Other platforms use the browser-compatible fallback.
- Added worker-based 3MF parsing for component hierarchies, units, basic materials, vertex colors, and embedded PNG/JPEG textures, with explicit rejection of unsupported required extensions and external model references.

### Viewer and format fidelity

- Migrated the hierarchy to a virtualized outliner, added on-demand search, and exposed USD prim references, payloads, authored properties, and metadata in the selected-prim details.
- Preserved sidebar panel state and split sizes while switching tabs, removed the empty sidebar header row, and kept the active version visible in the title bar and update panel.
- Added viewport lighting and environment controls, independent vertex-color inspection, clearer screen-space selection bounds, and adaptive timeline labels with canonical negative time ranges.
- Preserved deferred FBX DDS texture bindings and image identity, reduced repeated BC5 texture work, resolved USDA texture resources through the native preview path, and reported unresolved USD textures as warnings.

### CLI and release reliability

- Made packaged `--check`, `--shot`, and batch CLI modes run from bundled frontend assets without Node.js, Rust, or a development server.
- Disabled update checks in builds without an embedded official updater configuration and added checks for the compiled endpoint, public key, candidate version, and release manifest.
- Honored custom Cargo target directories in build, fixture, preview, and release tooling.

### Known limitations

- CAD runtimes are bundled and can be toggled together in Settings, but the NSIS Optional Loader Pack component page does not yet install or remove the CAD Loader Pack separately.
- Rhino 3DM preview does not edit or save files, execute Grasshopper definitions or Rhino plug-in data, or reproduce every Rhino display mode. Unsupported objects and missing resources are reported as warnings.
- 3MF preview is limited to bounded Core 3MF content. External model references and unsupported required extensions are rejected.
- The upstream USDC integer-compressed float-array decoding limitation remains; some integral joint-weight arrays can produce broken skinning.
- Windows artifacts are intentionally distributed without Authenticode while the project remains on a no-cost release path; an unknown-publisher or SmartScreen warning may appear.
- v0.3.4 is a Windows-only release. macOS artifacts, Developer ID signing, and notarization are postponed until the paid Apple Developer Program is resumed.
- Clean-environment installation and the published updater roundtrip remain unverified for this candidate.
- MMD physics remains disabled by default.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: The local v0.3.4 production executable built for the README capture was audited as 0 valid, 1 unsigned, and 0 invalid. The Windows release is intentionally unsigned under the current no-cost distribution policy; clean-environment SmartScreen behavior remains unverified.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: v0.3.4 does not publish macOS artifacts. Developer ID signing, notarization, stapling, Gatekeeper, and Finder Open With are postponed until the paid Apple Developer Program is resumed.

#### GitHub Release install and updater roundtrip

- Windows: partially verified — v0.3.4 is published and the public `latest.json` and installer URLs are reachable; clean-environment installation and updating from v0.3.3 remain pending.
- macOS: not verified — v0.3.4 is Windows-only and has no macOS updater artifact.

## v0.3.3 (2026-09-07)

### Viewer and playback

- Added a compact, full-width viewport timeline using `@yohawing/timeline-editor`, with clip selection on the left, centered transport controls, and time/speed controls on the right. Controls use the application design system and the track column is hidden.
- Connected playback speed, looping, and draggable loop ranges to native animation playback. Space toggles playback, Left/Right pause and step one frame, and PageUp/PageDown navigate files. Form controls retain their own keyboard behavior.
- Removed the previous timeline implementation and its scroll synchronization loop.
- Added asset-list filtering and preserved the selected texture channel while switching textures.
- Refreshed glTF texture metadata after deferred loading and preserved instanced meshes across worker transfer.

### USD preview

- Updated the pinned OpenUSD dependency to 0.7.0 (`aaae6d5`), using the separate geometry schema crate and the renamed composition diagnostic API.
- Added isolated variant overrides, consistent preview refreshes, and persistent payload outliner rows after unloading.
- Added inspection of composed prim properties and metadata.
- Added bounded time-sampled Xform animation preview with linear and held interpolation.
- Animated UsdSkel blend shape weights independently of joint transform timelines, matching channels by name.
- Resolved supported MaterialX Preview Surface aliases and direct PNG/JPEG resources relative to their authoring layers.
- Reported USD-authored Gaussian splats and Points as unsupported instead of silently claiming full preview support; mixed stages retain supported meshes.
- Expanded stateful payload and material, normal, skin, and point-instancer regression coverage and shared GLB binary writing helpers.

### Known limitations

- USD preview remains bounded GLB extraction, not a general stage time evaluator. Xform animation has sampling and TRS restrictions; UsdSkel weights require direct time samples, and MaterialX support is limited to known Preview Surface aliases with direct PNG/JPEG textures.
- The upstream USDC integer-compressed float-array decoding limitation remains; some integral joint-weight arrays can produce broken skinning.
- USD-authored Gaussian splats and Points are unsupported. Standalone Gaussian Splat Loader Pack support does not extend to USD-authored splats.
- Windows production Authenticode signing, clean-environment SmartScreen behavior, and the interactive Optional Loader Pack installer page remain unverified.
- macOS build, signing, notarization, Gatekeeper, and Finder Open With for this candidate remain unverified from the Windows release-preparation environment.
- MMD physics remains disabled by default.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: No v0.3.3 release NSIS installer has been produced at preparation time. Production Authenticode signing and clean-environment SmartScreen checks remain pending.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: This candidate is being prepared on Windows; no v0.3.3 macOS `.app`, `.dmg`, or updater archive has been audited. Developer ID signing, notarization, stapling, Gatekeeper, and Finder Open With require macOS release verification.

#### GitHub Release install and updater roundtrip

- Windows: not verified — v0.3.3 is not published; clean installation and updating from v0.3.2 through the published `latest.json` remain pending.
- macOS: not verified — v0.3.3 is not published; clean installation and updating from v0.3.2 through the published `latest.json` remain pending.

## v0.3.2 (2026-08-26)

### FBX preview

- Replaced the patched Three.js FBX preview importer with a native Rust `ufbx` to GLB pipeline and removed the vendored legacy loader.
- Preserved native material bindings, UV sets and transforms, texture wrapping, opacity textures, punctual lights, and motion-only bone nodes.
- Corrected skinned-model coordinate normalization, centimetre-scale roots, and UV orientation.
- Bounded animation baking and allocation before expensive work, with deterministic fixture and visual regression coverage.

### Viewer and textures

- Reported unresolved FBX textures as missing and refreshed selected-texture details and thumbnails after texture hydration.
- Added the selected texture's source path to the details panel.
- Kept local-axis helpers usable across asset scales and hid viewport helpers from texture-only previews.

### Desktop integration

- Registered the supported file types for macOS bundles and routed Finder and `Open With` launches through the same bounded file-open intake as in-app opens.
- Preserved queued Finder-open requests across application startup and ignored local macOS bundle artifacts.

### USD preview

- Updated the pinned `mxpv/openusd` revision to support nested instance proxies referenced through sub-root paths.
- Preserved composed visibility and activity while extracting instance-proxy meshes, with focused nested-reference regression coverage.

### Build and release

- Removed the obsolete vendored-FBX migration gate and synchronized the application, Tauri, and Rust package versions to 0.3.2.
- Updated the rendering and build toolchain, including Three.js r185, the MMD runtime, OpenUSD, Vite 8, ESLint 10, and a side-by-side TypeScript 7 check.
- Isolated state-sensitive VMD, point-cloud, and Gaussian-splat visual captures while preserving the established shared-batch initialization order, eliminating nondeterministic CI screenshots without relaxing FLIP thresholds.

### Known limitations

- The pinned upstream `openusd` reader still mis-decodes integer-compressed float arrays in some USDC files. Rigs whose joint weights are all integral (including some move.ai exports) can have broken skinning; the tracked upstream fix remains pending.
- Windows installers are not production Authenticode signed, and SmartScreen behavior has not been verified in a clean environment.
- v0.3.2 macOS artifacts have not been built, Developer ID signed, notarized, stapled, or exercised through Gatekeeper and Finder Open With.
- The Optional Loader Pack component page still requires a human interactive NSIS install check; generated-hook and bundle checks do not prove the page interaction.
- MMD physics remains disabled by default; MMD model and motion preview support does not imply production physics parity.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: This metadata-only preparation did not build a v0.3.2 NSIS installer. Authenticode status and SmartScreen behavior therefore remain pending production signing and clean-environment verification.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: No v0.3.2 macOS `.app` or `.dmg` artifacts were produced in this pass, so Developer ID signing, notarization, stapling, Gatekeeper first launch, and Finder Open With remain unconfirmed.

#### GitHub Release install and updater roundtrip

- Windows: not verified — v0.3.2 artifacts and `latest.json` are not published; clean installation and update from v0.3.1 remain pending.
- macOS: not verified — v0.3.2 artifacts and `latest.json` are not published; clean installation and update from v0.3.1 remain pending.

## v0.3.1 (2026-08-13)

### Viewer and loader packs

- Added standalone BVH motion preview with deterministic fixture coverage and file association support.
- Added native PSD texture preview support and deterministic multifile intake for asset loading.
- Honored authored FBX take playback ranges and improved FBX texture/reference handling.
- Applied VMD light tracks during MMD playback and preserved Shape Key slider width in narrow sidebars.

### USD preview and diagnostics

- Migrated the USD backend to a pinned upstream `mxpv/openusd` revision, removed the fork-only API boundary, and kept format processing behind backend-independent data structures.
- Added point-instancer preview, stronger payload-session transition coverage, and safer multifile USD intake.
- Added a stage capability contract with detected capabilities, user-facing capability warnings, bounded attribute time-sample inspection, and safe variant candidate enumeration.
- Improved binary USDC skeleton extraction and binding-transform handling while documenting the remaining upstream compressed-float limitation.

### Build and release

- Made the Windows distribution NSIS-only and aligned the local update-feed, bundle, Authenticode audit, and release-preflight paths with that single installer artifact.
- Synchronized the application, Tauri, and Rust package versions to 0.3.1.

### Known limitations

- The pinned upstream `openusd` reader still mis-decodes integer-compressed float arrays in some USDC files. Rigs whose joint weights are all integral (including some move.ai exports) can have broken skinning; the tracked upstream fix remains pending.
- Windows installers are not production Authenticode signed, and SmartScreen behavior has not been verified in a clean environment.
- v0.3.1 macOS artifacts have not been built, Developer ID signed, notarized, stapled, or exercised through Gatekeeper and Finder Open With.
- The Optional Loader Pack component page still requires a human interactive NSIS install check; generated-hook and bundle checks do not prove the page interaction.
- MMD physics remains disabled by default; MMD model and motion preview support does not imply production physics parity.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: This metadata-only preparation did not build a v0.3.1 NSIS installer. Authenticode status and SmartScreen behavior therefore remain pending production signing and clean-environment verification.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: No v0.3.1 macOS `.app` or `.dmg` artifacts were produced in this pass, so Developer ID signing, notarization, stapling, Gatekeeper first launch, and Finder Open With remain unconfirmed.

#### GitHub Release install and updater roundtrip

- Windows: not verified — v0.3.1 artifacts and `latest.json` are not published; clean installation and update from v0.3.0 remain pending.
- macOS: not verified — v0.3.1 artifacts and `latest.json` are not published; clean installation and update from v0.3.0 remain pending.

## v0.3.0 (2026-07-19)

### Viewer and loader packs

- Made the pure-Rust OpenUSD implementation the sole USD backend, removed the C++ runtime payload, and pinned the compatibility source used by local, CI, and release builds.
- Made fully loaded USD previews the default while retaining deferred payload loading as an explicit asynchronous mode, with more reliable payload sessions, inspection retries, and error reporting.
- Moved heavy FBX, glTF, OBJ, DAE, USD, and Alembic preparation away from the main thread where practical, reduced redundant scene traversals and texture decoding, and improved cancellation of stale loads.
- Expanded Optional Loader Pack management across manifests, compatibility reporting, Settings actions, file associations, build profiles, and NSIS component selection for VRM, MMD, and Gaussian Splat support.
- Updated the MMD loader, added PMX material morph playback and regression coverage, restored standalone VMD playback, and bundled the preview model used by release builds.
- Improved skeleton, animation, high-poly selection, material, texture, camera, light, and USD inspection behavior across supported formats.

### Reliability and diagnostics

- Added persistent application diagnostics, crash recovery records, release-safe log redaction, frontend fatal-error capture, diagnostics access from Settings, and a prefilled issue-reporting path.
- Added stronger binary-read boundaries, stale file-open protection, blob URL cleanup, loader abort handling, release content security policy, and loopback-only updater overrides.
- Added public fixture, viewport snapshot, loader-pack, startup, responsiveness, and local visual-review coverage, with test-count drift enforced against the documented QA inventory.

### Interface

- Adopted shared Radix-based dialog, popover, and tooltip primitives and consolidated repeated sidebar, toolbar, status, warning, material, and file-list UI.
- Refined viewport tool grouping and icons, recent-file presentation, long-path tooltips, skeleton overlays, animation metadata, texture split panes, and standalone image behavior.
- Hid development-only diagnostics and controls from release builds while keeping actionable warnings and failure details visible.

### Build and release

- Added release-note contract checks, consolidated local release preflight reporting, updater-manifest validation, local updater-feed smoke tests, and Windows/macOS signing audit reports.
- Added loader-enabled Windows bundle profiles and checks that verify NSIS/MSI artifacts, updater signatures, generated installer hooks, and all three Optional Loader Packs.
- Added packaged startup measurement, reproducible IPC type generation checks, and release-checkout-safe OpenUSD dependency resolution.

### Known limitations

- Windows installers do not yet have production Authenticode signing; SmartScreen may identify the publisher as unknown.
- The macOS artifacts for this tag have not yet been built, notarized, stapled, or exercised through Gatekeeper on a clean Mac.
- Optional Loader Pack selection is covered by generated-hook and bundle checks, but the final v0.3.0 NSIS component page still requires a human interactive install check.
- GitHub Release installation and updater roundtrips cannot be completed until the v0.3.0 artifacts and `latest.json` are published.
- MMD physics remains disabled by default; MMD model and motion preview support does not imply production physics parity.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: the local v0.3.0 NSIS and MSI bundles were produced with updater signatures, and `npm run check:nsis-loader-pack-bundle` verified all three Optional Loader Packs. `npm run check:win-authenticode` audited the NSIS installer, MSI installer, and application executable as 0 valid, 3 unsigned, and 0 invalid; SmartScreen remains unverified on a clean Windows environment.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: v0.3.0 macOS artifacts have not been produced yet. The release workflow requires Apple signing and notarization secrets, but `codesign`, notarization, stapling, Gatekeeper first launch, and Finder Open With must be confirmed from the final artifacts.

#### GitHub Release install and updater roundtrip

- Windows: not verified — the v0.3.0 GitHub Release installer and updater manifest do not exist until the tag is published; verify a clean install and an update from v0.2.2 after publication.
- macOS: not verified — the v0.3.0 GitHub Release DMG and updater manifest do not exist until the tag is published; verify a clean install and an update from v0.2.2 after publication.

## v0.2.2 (2026-05-31)

### Viewer and loaders

- Added Gaussian splat preview support for PLY, SPZ, SPLAT, KSPLAT, and SOG assets, including compressed SuperSplat PLY handling.
- Improved Gaussian splat orientation, centering, and camera targeting so splat scenes open upright without unwanted bounds auto-framing, while preserving SPZ's native Y axis.
- Registered splat formats with the desktop app so they appear in OS file-opening flows.
- Completed deferred USD payload preview loading and aligned progress reporting for deferred payload sessions.
- Added a CC0 SuperSplat compressed PLY fixture to guard Gaussian splat classification against real captured data.

### Build and release

- Included platform-specific Tauri overlay configs in local Windows and macOS bundle scripts.
- Updated the Optional Loader Pack dependency and kept frontend preview-support tables aligned with newly supported splat formats.

### Refactoring

- Split large app state and command modules into focused stores, hooks, command modules, and shared type definitions.
- Centralized error handling and design tokens, and normalized formatting after the refactor.

### Known limitations

- Windows NSIS and MSI installers ship without Authenticode signing; SmartScreen may warn about an unknown publisher on first launch.
- macOS DMG and app bundles are not Developer ID signed or notarized; Gatekeeper may block or require manual override on first launch.
- Optional Loader Pack component selection in the NSIS installer UI was not confirmed for this tag; MMD and Gaussian Splat pack installation state should be verified outside the published installer.
- GitHub Release install and updater roundtrip from production artifacts has not been confirmed on clean Windows or macOS machines for this tag.

### Distribution verification

#### Windows signing and SmartScreen

- Status: not verified
- Details: v0.2.2 Windows bundle artifacts were not Authenticode signed at release time. `Get-AuthenticodeSignature` was not run against the published NSIS or MSI installers, and SmartScreen behavior on a clean Windows environment was not recorded for this tag.

#### macOS codesign, notarization, and Gatekeeper

- Status: not verified
- Details: v0.2.2 macOS bundle artifacts were not Developer ID signed, notarized, or stapled at release time. `codesign -dv`, `notarytool`, `stapler validate`, Gatekeeper first-launch, and Finder Open With were not confirmed on a clean macOS environment for this tag.

#### GitHub Release install and updater roundtrip

- Windows: not verified — a fresh install from the v0.2.2 GitHub Release NSIS installer and an in-app update via the published `latest.json` were not completed on a clean machine.
- macOS: not verified — a fresh install from the v0.2.2 GitHub Release DMG and an in-app update via the published `latest.json` were not completed on a clean machine.

## v0.2.1 (2026-05-26)

### Release

- Fixed the macOS release build by importing the Tauri event emitter trait used by Finder open-file handling.
- Consolidated the release checklist into `docs/RELEASE.md` and documented the Optional Loader Pack release check.
- Added USD load timing diagnostics used during release performance validation.

## v0.2.0 (2026-05-25)

### MMD サポートの本格化

- MMD (MikuMikuDance) モデルの Tauri シェル上でのプレビューを有効化。
- VMD モーションファイルのドロップ再生と Ammo.js 物理シミュレーションに対応。
- アウトライン・アルファ描画、組み込みトゥーンテクスチャの解決、ローカルテクスチャのキャッシュを追加。
- MMD 専用ライティングプリセットを適用し、MMD 例示ビューアとの見た目を揃えた。
- モデルスケールの保持とディフューズテクスチャの正しい反転表示を修正。
- アウトラインメッシュのワイヤーフレーム表示と変形後プロキシ表示を追加。
- MMD ボーン・モーフ・マテリアルの詳細メタデータ検査パネルを整備。
- MMD 診断情報を Warnings カードに統合し、アダプタを optional 依存に分離。

### ビューアー

- メッシュワイヤーフレームオーバーレイを追加（unlit マテリアル使用）。
- USD ペイロードをデフォルトで読み込むよう変更。
- ネイティブメニューバーを削除（不要 UI の整理）。

### パフォーマンス

- 階層選択ツリーのトラバーサルを削減し選択レスポンスを改善。
- ビューポート選択の処理量を削減。

### 診断・ビルド

- Tauri シェル外での native API 呼び出しをガード。
- Windows MSVC 環境の Tauri dev 起動エラーを修正。
- macOS Tauri スキーマを更新。

## v0.1.11 (2026-05-14)

### Loaders and preview

- Added Alembic static previews and animated geometry-cache playback.
- Added optional MMD preview support, then kept the experimental entry hidden from the default UI.
- Improved missing texture fallback behavior for FBX and other texture references.
- Added native USD instance-proxy support and kept heavy USD loads responsive.

### Viewer and diagnostics

- Added shared object inspection for non-USD formats and morph-target controls in the outliner.
- Added viewport toolbar presets, hover submenus, and normalized model scale controls.
- Added process memory and resource usage diagnostics, with clearer diagnostics resource rows.
- Split viewer warning presentation in diagnostics and simplified file-info disclosure.

### Build, release, and docs

- Bundled the macOS Alembic helper.
- Built the FLIP comparison helper during release bundling so Tauri's package binary scan has all expected binaries.
- Made local Windows update feed generation select the installer that matches the current release version.
- Signed the bundled macOS Alembic helper before notarization.
- Split the fast typecheck backend path.
- Moved planning docs under `docs/`, refreshed README / CLI notes, and added MIT license metadata.

## v0.1.10 (2026-05-07)

### Viewer and loaders

- Added VRM preview support through the loader registry.
- Improved optional loader error handling so missing optional formats are
  reported distinctly from real load failures.
- Made USD loading tolerate deferred payload-only stages and suppress
  warnings for nested payloads that resolve successfully.
- Tolerated Bistro FBX animation curve gaps during preview loading.

### Updates and release infrastructure

- Surfaced available app updates in the UI.
- Preferred the NSIS artifact in the public Windows updater manifest.
- Added macOS release guards so tagged releases fail before publishing if
  Developer ID / notarization secrets or `darwin-aarch64` updater metadata
  are missing.
- Recorded the current macOS signing-secret status and Apple Silicon release
  boundary in the distribution docs.

### Testing and docs

- Added a fixture regression catalog and private sample cases for Bistro and
  Kitchen Set coverage.
- Added private sample fetch targeting and documented the private glTF sample
  workflow.
- Documented optional loader pack strategy and non-USD Rust backend scope.

## v0.1.9 (2026-05-03)

### USD workflow

- Added USD variant-set switching, purpose filtering, payload
  load/unload controls, per-prim metadata inspection, relationship and
  attribute panels, layer-stack details, time-sample details, and USDA
  root-layer source preview.
- Improved USD preview parity with stable hierarchy selection keys,
  viewport-to-tree mesh selection sync, camera switching, light
  enumeration, bound-mesh material details, RGBA displayColor /
  displayOpacity handling, PointInstancer previews, and Z-up correction
  for synthetic up-axis nodes.
- Made the loader fail closed for composition-bearing USD files when a
  JavaScript fallback would otherwise hide unsupported composition
  semantics.

### Viewer and desktop

- Added Finder open-file handling on macOS.
- Added an auto-check-for-updates toggle.
- Added UE-style RMB + WASD fly camera controls.
- Refined the loading experience with a console-style loading screen,
  real loading-stage reporting, and diagnostics counts in the chrome.
- Reworked sidebar, properties, files, and animation playback controls
  against the design-system brushup.
- Added a 2D / 3D toggle for texture preview.

### Testing and release infrastructure

- Added headless shot/check commands, viewport snapshot regression
  tests, pixel comparison, and batch-load coverage.
- Added load-regression benchmark scripts and sample-fetch support for
  multi-file and zip-based reference models.
- Clarified macOS distribution boundaries and release requirements.

## v0.1.2 (2026-04-19)

### USD backend

- UsdPreviewSurface material pipeline covering scalar inputs
  (diffuseColor / metallic / roughness / opacity / emissiveColor),
  texture resolution (USDZ archive + filesystem search), normal maps,
  ORM-packed metallicRoughness texture, `wrapS` / `wrapT` sampler
  modes, `UsdTransform2d` → `KHR_texture_transform`, and alphaMode
  OPAQUE / MASK / BLEND (opacityThreshold).
- MaterialX shader-graph coverage: `ND_UsdPreviewSurface` /
  `ND_UsdPreviewSurface_surfaceshader`, `ND_image_color3 / color4 /
vector2 / vector3 / vector4 / float`, `ND_tiledimage_color3 / 4`,
  and the `ND_normalmap` wrapper.
- `GeomSubset` per-face material splitting (materialBind family).
- UsdSkel pipeline: skeleton extraction, per-vertex skinning, ARKit
  rigid-follow synthesis for meshes that author `skel:joints` without
  per-vertex indices, `UsdSkelAnimation` time-sampled TRS, and
  `UsdSkelBlendShape` morph targets with `blendShapeWeights`
  time-sampled animation.
- UsdLux DistantLight / SphereLight and UsdGeomCamera perspective
  cameras.
- `primvars:displayColor`: constant interpolation promotes to a
  dedicated material slot; per-vertex / faceVarying flows through
  glTF `COLOR_0`.
- Skeleton wrapper node preserves the Skeleton prim's composed world
  transform on skinned meshes, fixing a 100× scale mismatch between
  the chameleon's body and its branch on ARKit USDZ assets.

### Infrastructure

- Added `default-run = "yw-look"` in `src-tauri/Cargo.toml` so
  `cargo run` keeps targeting the Tauri binary alongside helper
  CLIs like `usd_to_glb`.

### Fixtures

- `samples/assets/usd/tiny_material.usda` — UsdPreviewSurface scalar
  authoring round-trip.
- `samples/assets/usd/tiny_alpha.usda` — alphaMode BLEND / MASK
  regression coverage.
- `samples/assets/usd/tiny_rigged_blend.usda` — blend-shape weight
  animation smoke test.

## v0.1.1 (2026-04-12)

### 3D Formats

- USD / USDA / USDC / USDZ support (GLB conversion via Rust backend)
  - PBR materials, texture embedding, skins, animations, variant sets
- COLLADA (.dae) loader

### Textures

- KTX2 loader
- Texture viewer improvements (gamma, exposure, tiling)

### Viewer

- FXAA post-processing
- Shadow rendering
- displayColor / per-vertex color support

### Desktop Integration

- Native menu bar
- In-app updater (GitHub Releases)
- File associations (3D models + textures)

### Infrastructure

- CI pipeline (lint, typecheck, Rust check, integration test, visual regression)
- Windows NSIS / MSI bundling

## v0.1.0

Initial release. Supports glTF, FBX, OBJ, PLY, STL and common image formats.
