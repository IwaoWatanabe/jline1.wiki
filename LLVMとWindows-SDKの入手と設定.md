ARM64のDDLの再ビルドのために、LLVM/Clang と Windows SDKを利用しました。
開発者の手元においてビルドは x68環境で行い、ARM64はクロスコンパイルしました。動作確認は Windows 11 ARM64マシンで行いました。

## LLVMの導入

LLVMの導入は wingetでできます。ただしこれが完了した状態では、基本ツールが入るだけでライブラリやクロスコンパイル関連は含まれません。

```cmd
winget install --scope machine LLVM.LLVM
```

その後 `C:\Program Files\LLVM\bin` にパスを通るように調整します。作業時にコマンドプロンプトから次のコマンドを流すのでもよいです。

```cmd
set PATH=%PATH%;C:\Program Files\LLVM\bin
title Work for LLVM
```

## Windows SDKの導入

Windows SDK の導入も少々複雑です。まずは winget でインストーラを入手します。

```cmd
winget install -e --id Microsoft.VisualStudio.2022.BuildTools
```
こちらが完了すると、「Visual Studio Installer」 が利用できるようになります。

<img width="1500" height="937" alt="image" src="https://github.com/user-attachments/assets/f8e6f8db-b73b-42cc-aa00-032aeef930ac" />

その後「Visual Studio Build Tools 2022」の横の「変更」ボタンを押下し、次の図のように 「個別のコンポーネント」のタブシートを選択して、利用するツールを選択していきます。

- MSVC v143 - VS 2022 C++ ARM64/XX ビルドツール　関連（たくさんある）
- v143 ビルドツールのC++/CLIサポート
- v143 ビルドツール用 C++モジュール(x64/x86/ARM64)関連
- Windows用 C++ Clang コンパイラ
- Windows用 C++ CMake ツール
- Windows 10 SDK または Windows 11 SDK


<img width="1500" height="937" alt="image" src="https://github.com/user-attachments/assets/29582bc4-a550-40fe-9d41-1b69bc2fa33f" />


## ツール導入確認

以上のツールの導入が完了していれば、`clang` コマンドが利用できるようになります。
パラメータに C/C++ のソースコードを指定することでコンパイル処理が始まります。

対象アーキテクチャ(CPU種別)は、`--target`オプションで調整できます。 `-c` オプションは ソースコードをコンパイルするまでの指定で、ライブラリとのリンクは行わない指示になります。いったんこの状態でコマンドを流し、ツールの導入確認を行います。

```
clang --target=arm64-windows -c your_jni_code.cpp -o your_jni_code.o
```

ターゲット名としては、以下が指定できます。

ターゲット名|対象
-----------|---------
x86_64-windows | Intel 64bit版 (AMDも含む）
i686-windows | Intel 32bit版
arm64-windows | ARM64版 


## 参考資料

- https://llvm.org/
- https://en.wikipedia.org/wiki/LLVM [ja](https://ja.wikipedia.org/wiki/LLVM)
- [LLVMに関する解説1](https://zenn.dev/timoneko/articles/eaeea1a6c58b26)







