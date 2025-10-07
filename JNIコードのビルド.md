## JDKの導入

JNIに対応するC/C++のソースコードをビルドするには、JDKが必要になります。対象プラットフォームに対応するJDKを導入しましょう。

今回は以下を用意しました

- Intel 32bit版 JDK5
- ADM 64bit版 JDK6
- ARM 64bit版 JDK17

ビルド時にJDKに含まれるヘッダファイル(.h) や ライブラリ(.lib/.dll) ファイルが含まれるパスをコンパイラ・ドライバに指示する形になりますので、複数プラットフォームに対応してビルドするのであれば、それぞれに対応する複数のJDKを用意する必要があります。

## ARM 64bit版 の入手

Windows 10以後は `winget` コマンドを利用してJDKの導入が行えるのですが、`winget`ではCPUプラットフォームを指定して導入する標準的な方法がありません。
ARM64版 は [Microsoft Build of OpenJDK ダウンロードページ](https://learn.microsoft.com/en-us/java/openjdk/download) に移動して「Windows AArch64 / ARM64」セクションからZipファイルもしくは MSIファイルを入手して導入するのが無難です。

## ビルド例(amd64)

次に示すのは、64bit intelプロセッサ向けのビルド例です

```cmd
set JAVA_HOME=C:\Program Files\Zulu\zulu-6

clang -target x86_64-windows  -I"%JAVA_HOME%\include" -I"%JAVA_HOME%\include\win32" ^
 -shared -o jline-amd64.dll ^
 jline_WindowsTerminal.c
```

## ビルド例(arm64)

今回、ARM64版はクロスコンパイルする形でビルドしたため、ライブラリの場所やリンクエディタは個別に指定しています。

```cmd
set JDK_HOME=C:\dd\jdk-17.0.16+8
set MSVCVER=14.44.35207
set KITVER=10.0.26100.0

 clang --target=arm64-windows -I"%JAVA_HOME%\include" ^
 -I"%JAVA_HOME%\include\win32" ^
  -fuse-ld=lld-link ^
  -L"C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\%MSVCVER%\lib\arm64" ^
  -L"C:\Program Files (x86)\Windows Kits\10\Lib\%KITVER%\ucrt\arm64" ^
  -L"C:\Program Files (x86)\Windows Kits\10\Lib\%KITVER%\um\arm64" ^
-shared -o jline-aarch64.dll  ^
 jline_WindowsTerminal.c
```
