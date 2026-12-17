# XamDockManager – ドックされたペイン同士の間のSplitterの幅を変更する方法

XamDockManager で、ドックされたペイン同士の間にある Splitter の幅を変更するサンプルです。

詳しい解説は、KB 記事「[XamDockManager – ドックされたペイン同士の間のSplitterの幅を変更する方法](https://kb.jp.infragistics.com/?p=9144)」を参照してください。

`XamDockManager.Resources` に `DockedPaneSplitter` を対象にした `Style` を追加し、Setter で `MinWidth` と `MinHeight` を設定しています。

## ポイント

- [MainWindow.xaml](KB9144_WpfApp1/MainWindow.xaml): `DockedPaneSplitter` 用の `Style` で、`MinWidth` と `MinHeight` を 40 に設定しています。

## 実行方法

Visual Studio でソリューション `KB9144_WpfApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows で、NuGet パッケージ `Infragistics.WPF.DockManager` 22.1.71 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
