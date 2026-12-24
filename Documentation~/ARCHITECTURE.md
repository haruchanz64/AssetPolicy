# AssetPolicy Architecture

`AssetPolicy` (`com.haruchanz64.asset-policy`) is an Editor-only Unity package that audits and enforces Texture, 3D Model, and Audio import settings using `AssetPostprocessor` hooks, dry-run diff reports, and a UI Toolkit workbench.

## Assembly & Dependency Graph

```mermaid
flowchart TD
    Editor["AssetPolicy.Editor (Editor-only)"]
    Tests["AssetPolicy.Editor.Tests (Editor-only)"]
    Tests --> Editor
    Tests --> TestRunner["UnityEngine/Editor.TestRunner"]
```

| Assembly | Root Namespace | Platforms | References |
| --- | --- | --- | --- |
| `AssetPolicy.Editor` | `AssetPolicy.Editor` | `Editor` | None |
| `AssetPolicy.Editor.Tests` | `AssetPolicy.Tests` | `Editor` | `UnityEngine.TestRunner`, `UnityEditor.TestRunner`, `AssetPolicy.Editor` |

## Folder & Namespace Map

| Path | Responsibility |
| --- | --- |
| `Editor/Core/` | Policy data model (`AssetImportPolicyAsset`), path/glob matching (`AssetPathMatcher`), override wrapper (`RuleOverride<T>`), and rule contracts (`IAssetImportRule`). |
| `Editor/Pipeline/` | `AssetPostprocessor` integration (`AssetImportRulesPostprocessor`), per-asset processors (`TextureRuleProcessor`, `ModelRuleProcessor`, `AudioRuleProcessor`), auditor (`AssetComplianceAuditor`), and JSON/build-guard export (`ImportAuditExporter`). |
| `Editor/UI/` | UI Toolkit workbench (`AssetImportRulesWindow`) opened via `Tools/Asset Import Policy/Import Policy Workbench`. |
| `Editor/` | `QuickStartGuideWindow`. |
| `Tests/Editor/` | NUnit tests (`AssetPathMatcherTests`, `ImportRuleAuditTests`). |

## Core Execution Flow

1. A policy asset (`AssetImportPolicyAsset`) holds ordered rule configs (`TextureImportRuleConfig`, `ModelImportRuleConfig`, `AudioImportRuleConfig`), each carrying an `ImportEnforcementMode` and `RuleOverride<T>` fields so only explicitly enabled settings are touched.
2. When an asset is imported or re-imported, `AssetImportRulesPostprocessor` resolves the matching rules through `AssetPathMatcher` and dispatches to `TextureRuleProcessor`, `ModelRuleProcessor`, or `AudioRuleProcessor`.
3. Each processor compares the asset's current importer settings against the rule and produces `ImportDiffEntry` values. In audit/dry-run mode, `AssetComplianceAuditor` collects those entries into an `ImportComplianceReport` without modifying `.meta` files.
4. `ImportAuditExporter` serializes compliance reports for CI pipelines, and `ImportAuditBuildGuard` can block builds when non-compliant assets exist under enforcement settings.

## Key Types

| Type | Location | Role |
| --- | --- | --- |
| `AssetImportPolicyAsset` | `Editor/Core/AssetImportPolicyAsset.cs` | ScriptableObject storing texture, model, and audio rule lists plus platform overrides (`PlatformTextureOverrideConfig`). |
| `RuleOverride<T>` | `Editor/Core/RuleOverride.cs` | Wraps a value with an enabled flag so rules leave unrelated importer settings untouched. |
| `AssetPathMatcher` | `Editor/Core/AssetPathMatcher.cs` | Matches Unity asset paths against include/exclude path and pattern rules. |
| `IAssetImportRule` | `Editor/Core/IAssetImportRule.cs` | Contract for custom rule evaluators returning `AssetAuditItem` and `ImportDiffEntry` records. |
| `AssetComplianceAuditor` | `Editor/Pipeline/AssetComplianceAuditor.cs` | Runs dry-run audits across project assets and aggregates `ImportComplianceReport`. |
| `AssetImportRulesPostprocessor` | `Editor/Pipeline/AssetImportRulesPostprocessor.cs` | `AssetPostprocessor` entry point applying or reporting matching rules during import. |
| `ImportAuditExporter` / `ImportAuditBuildGuard` | `Editor/Pipeline/ImportAuditExporter.cs` | Exports audit reports and enforces compliance before builds. |
| `AssetImportRulesWindow` | `Editor/UI/AssetImportRulesWindow.cs` | Workbench window for authoring policies, previewing diffs, and fixing violations. |

## Extension Points

- Implement `IAssetImportRule` in an Editor assembly to add custom validation checks that emit `ImportDiffEntry` items.
- Use `RuleOverride<T>` when adding new fields to rule config classes so existing policy assets keep untouched properties neutral.

## Editor Tooling & Tests

- **Menu item:** `Tools/Asset Import Policy/Import Policy Workbench`
- **Tests:** `AssetPathMatcherTests`, `ImportRuleAuditTests` (EditMode NUnit).
