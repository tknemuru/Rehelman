# .NET 8 + Unity 6.3 LTS 移行調査レポート

## 概要

Rehelman プロジェクトを以下の2点について移行するための技術調査を実施した。

1. **Reluca と同じ .NET 8 / Visual Studio 2022 環境で動作させる**
2. **Hermann.Client.NativeClient を現行 Unity LTS（Unity 6.3 LTS）で動作させる**

## 現状分析

### Rehelman（現状）

| 項目 | 現状 |
|------|------|
| .NET | .NET Framework 4.6 / 4.6.1 |
| Unity | 2017.4.1f1（2017年リリース、サポート終了済み） |
| プロジェクトファイル | `.csproj` が存在しない（ソースコードのみ） |
| System.Reactive | v3.0（.NET 8 非対応） |
| Accord.NET | ML用（開発停止済み、.NET 8 非対応） |
| DI | 自作 `SimpleContainer` |
| テスト | MSTest（`[TestClass]` / `[TestMethod]`） |

### Reluca（合わせたい先）

| 項目 | 値 |
|------|------|
| .NET | net8.0 |
| Visual Studio | 2022（v17.8） |
| プロジェクト形式 | SDK-style .csproj |
| C# 機能 | ImplicitUsings, Nullable 有効 |
| テスト | MSTest v3.1.1 |

### Unity 6.3 LTS（現行 LTS）

| 項目 | 値 |
|------|------|
| バージョン | 6000.3.x（2025年12月リリース） |
| C# | C# 9.0（Roslyn） |
| .NET API | .NET Standard 2.1（推奨）/ .NET Framework 4.8 |
| ランタイム | Mono / IL2CPP（CoreCLR は未導入） |
| サポート期限 | 2027年12月（標準）/ 2028年12月（延長） |

## 核心的な課題

共有ライブラリ（Hermann / Hermann.Api / Hermann.Ai）が2つの異なるランタイムから参照される。

- 非 Unity プロジェクト → .NET 8.0
- NativeClient → Unity 6.3 LTS → .NET Standard 2.1

この互換性の溝をどう埋めるかが設計上の最大の論点である。

加えて、Accord.NET が開発停止済みで .NET 8 に対応していないため、AI モジュールの ML ライブラリ置き換えが必要。

## ベストプラクティス

### マルチターゲット戦略

.NET の公式ガイダンスでは、複数ランタイムから消費されるライブラリは `netstandard2.1` をターゲットにするか、マルチターゲット（`net8.0;netstandard2.1`）にすることが推奨されている。Unity が .NET Standard 2.1 を公式サポートしているため、共有ライブラリを `netstandard2.1` にすれば .NET 8 アプリからも Unity からも参照可能。

出典:

- [Microsoft: .NET Standard](https://learn.microsoft.com/en-us/dotnet/standard/net-standard)
- [Unity Manual: .NET profile support (6000.3)](https://docs.unity3d.com/6000.3/Documentation/Manual/dotnet-profile-support.html)

### Accord.NET → ML.NET

Accord.NET は 2019年頃に開発停止。Rehelman での使用は `OrdinaryLeastSquares` による `MultipleLinearRegression` が中心であり、ML.NET の `SdcaRegression` や `OlsRegression` で同等機能を実現できる。ML.NET は .NET Standard 2.0 以上をサポートしており、Unity からも利用可能。

出典:

- [ML.NET Documentation](https://learn.microsoft.com/en-us/dotnet/machine-learning/)

### System.Reactive

v6.x が .NET Standard 2.0+ をサポートしており、.NET 8 / Unity 双方で利用可能。

## 提案

### 推奨案: 共有ライブラリを `netstandard2.1` ターゲットで新規 .csproj を作成し、段階的に移行する

理由: `netstandard2.1` は .NET 8 と Unity 6.3 LTS の両方から消費可能な最大公約数であり、マルチターゲットよりもシンプルで保守コストが低い。.NET 8 固有の機能を共有ライブラリで使いたいケースは現時点でないため、マルチターゲットの複雑さは不要と判断する。

### 構成

```
Rehelman.sln (VS 2022 / SDK-style)
│
├── Hermann/Hermann.csproj                    → netstandard2.1
├── Hermann.Ai/Hermann.Ai.csproj              → netstandard2.1
├── Hermann.Api/Hermann.Api.csproj            → netstandard2.1
│
├── Hermann.Tests/Hermann.Tests.csproj        → net8.0
├── Hermann.Ai.Tests/Hermann.Ai.Tests.csproj  → net8.0
├── Hermann.Api.Tests/Hermann.Api.Tests.csproj → net8.0
│
├── Hermann.Client.ConsoleClient/...csproj    → net8.0
├── Hermann.Client.LearningClient/...csproj   → net8.0
│
└── Hermann.Client.NativeClient/              → Unity 6.3 LTS プロジェクト（別管理）
    └── ビルド済み DLL を参照
```

### 移行ステップ

| # | 作業 | 内容 |
|---|------|------|
| 1 | .sln + .csproj 新規作成 | SDK-style プロジェクトファイルを一から作成。Reluca と同じ VS 2022 形式 |
| 2 | 共有ライブラリを `netstandard2.1` で構成 | Hermann / Hermann.Api / Hermann.Ai |
| 3 | System.Reactive 3.0 → 6.x に更新 | API 互換性は概ね維持されている。破壊的変更箇所は個別対応 |
| 4 | Accord.NET → ML.NET に置換 | `Hermann.Ai` の回帰分析部分。使用箇所は限定的（Learner, Evaluator, Provider, Generator の4ファイル） |
| 5 | テスト・クライアントを `net8.0` で構成 | MSTest v3 に更新。Reluca と同じパッケージバージョンに揃える |
| 6 | ビルド確認・テスト通過 | 既存テストがすべてパスすることを確認 |
| 7 | Unity プロジェクトを 6.3 LTS で再作成 | Unity Hub で新規プロジェクト作成し、Assets/Scripts をコピー |
| 8 | Unity プロジェクトへ DLL 組み込み | Hermann / Hermann.Api / Hermann.Ai のビルド成果物を Unity の Plugins/ に配置 |
| 9 | Unity C# スクリプトの API 差分対応 | Unity 2017 → 6.3 間の破壊的変更に対応 |

### Unity 2017 → 6.3 で想定される主な破壊的変更

- `UnityEngine.UI` → `com.unity.ugui` パッケージの明示参照が必要
- `UnityPackageManager/` → `Packages/` ディレクトリへのリネーム
- `Resources.LoadAll<T>()` は引き続き動作するが、Addressables への移行が推奨
- `MonoBehaviour` のライフサイクルメソッドは基本互換だが、廃止 API の個別確認が必要
- Input System の変更（旧 `Input.GetKey` は互換モードで動作可能）

### 代替案: マルチターゲット（`net8.0;netstandard2.1`）

共有ライブラリで将来的に .NET 8 固有の API（`Span<T>` の拡張、`INumber<T>` 等）を使いたい場合はマルチターゲットが選択肢になる。ただし現時点では YAGNI であり、必要になった時点で `netstandard2.1` からマルチターゲットに切り替えれば済む。

## 次のアクション

この移行は規模が大きいため、段階的に RFC を起こして進めることを推奨する。

- `.csproj` 作成 + .NET 移行の RFC（ステップ 1〜6）
- Unity 側の RFC（ステップ 7〜9）は別 RFC として分離
