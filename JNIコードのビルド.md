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

