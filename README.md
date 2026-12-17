# .NET Core 3 環境で UltraGrid を利用する方法

.NET Core 3 の Windows Forms アプリで UltraGrid を使うサンプルです。
.NET Core 3 の Windows Forms デザイナーは、当時は UltraGrid に対応していませんでした。
そのためこのサンプルでは、NuGet パッケージ `Infragistics.WinForms.WinGrid` を参照し、デザイナーを使わずにコードで UltraGrid を初期化してフォームに配置しています。

詳しい解説は、KB 記事「[.NET Core 3 環境で UltraGrid を利用する方法](https://kb.jp.infragistics.com/?p=1984)」を参照してください。

## ポイント

- [UltraGrid_NetCore.csproj](UltraGrid_NetCore/UltraGrid_NetCore.csproj): ターゲットフレームワーク `netcoreapp3.0` で、`Infragistics.WinForms.WinGrid` 19.2.134 を `PackageReference` で参照しています。
- [Form1.cs](UltraGrid_NetCore/Form1.cs): `InitializeGrid` メソッドで `UltraGrid` を生成して外観を設定し、`Form1_Load` でデータを割り当てて `Dock = Fill` にしています。

## 実行方法

Visual Studio でソリューション `UltraGrid_NetCore.sln` を開いて実行してください。
ターゲットフレームワークは netcoreapp3.0 で、NuGet パッケージは `Infragistics.WinForms.WinGrid` 19.2.134 です。パッケージの復元には、Infragistics の NuGet フィードが必要な場合があります。
`dotnet build` でビルドできることを確認しています (netcoreapp3.0 はサポート終了の警告が出ます)。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
