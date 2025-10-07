ARM64のDDLの再ビルドのために、LLVM/Clang と Windows SDKを利用しました。
開発者の手元においてビルドは x68環境で行い、ARM64はクロスコンパイルしました。動作確認は Windows 11 ARM64マシンで行いました。

## LLVMの導入

LLVMの導入は wingetでできます。ただしこれが完了した状態では、基本ツールが入るだけでライブラリやクラスコンパイル関連は含まれません。

```cmd
winget install --scope machine LLVM.LLVM
```

その後 `C:\Program Files\LLVM\bin` にパスを通るように調整します。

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

## ツール導入確認



clang --target=arm64-windows -c your_jni_code.cpp -o your_jni_code.o






<img width="1500" height="937" alt="image" src="https://github.com/user-attachments/assets/29582bc4-a550-40fe-9d41-1b69bc2fa33f" />


