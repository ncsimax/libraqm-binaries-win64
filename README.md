# libraqm-binaries-win64

Windows 11 (x64) 環境向けにビルドされた `libraqm.dll` およびその依存ライブラリ一式です。
Pythonの画像処理ライブラリ **Pillow (PIL)** で日本語の縦書きや複雑なレイアウト解析（`yomitoku` などで使用）を有効にするために必要です。

## 内容物 (bin/x64)
動作には以下の DLL すべてを同じフォルダに配置する必要があります。

- `libraqm.dll` （ビルド直後の `raqm.dll` をリネームしたもの）
- `freetype.dll`
- `fribidi-0.dll` （FriBidi 本体）
- `harfbuzz.dll` （HarfBuzz 本体）
- `harfbuzz-subset.dll` （HarfBuzz のサブセット機能。依存関係として必要な場合があります）

## ビルド環境
- OS: Windows 11 Pro (64-bit)
- Compiler: MSVC 2022 (Visual Studio 17.2022)
- Build Tool: CMake, vcpkg

## インストール方法
1. 本リポジトリから DLL ファイル一式をダウンロードします。
2. 使用している Python の実行ファイル (`python.exe`) があるフォルダ、または仮想環境の `Scripts` フォルダ内にすべての DLL をコピーします。
3. 以下のコードを実行して、正常に認識されるか確認してください。

```python
from PIL import features
print(features.check("raqm"))  # True と表示されれば成功です



免責事項：
本バイナリは有志によってビルドされたものです。使用に伴ういかなる損害についても責任を負いかねますので、あらかじめご了承ください。各ライブラリのライセンスについては NOTICE ファイルをご確認ください。


Disclaimer:
This binary was built by volunteers. Please note that we cannot be held responsible for any damages that may arise from its use. Please refer to the NOTICE file for the licenses of each library.


