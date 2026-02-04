Welcome to the jline1 wiki!

JLine1 はもう随分メンテナンスされていません。しかしながら、古いJVMで動作させるにはこのバージョンを利用する必要があります。
こちらのビルド定義では 1.3 以後で利用できるようにしています。調整すればそれ以前でも動作するものと考えますが、手元では試していません。

JLine1のWindows版は、キーボード入力とコンソール画面の大きさを得るためにJNIを利用しています。
そのため Windows11 では ARM64アーキテクチャが利用できますが、その環境では残念ながら動作しません。
(UNIX環境では、外部コマンド stty を利用してそれを得ているのでJNIの利用はありません)

そこでforkして、ARM64でも動作するようにARM64向けのDLLを作成し、それを利用するように調整してみました。
それからSJISテキストの入力がうまくできていなかった問題も同時に解決しています。
ただし、いわゆる全角文字を削除したときに、通常2文字スペースバックすべき処理が解決できていません。（もとからあるバグ)

- [JLine1 API Reference](https://iwaowatanabe.github.io/jline1/)

## JLine1の利用

こちら `gradlew`を含めていますので、 修正しないで利用するだけであれば、 環境変数 `JAVA_HOME` に JDK7 もしくは JDK8 をパスを指定して、`publish` タスクを起動することで、Mavenローカル・リポジトリに配布されます。あとは `dependencies` ブロックの `implementation` で手軽に利用できるようになります。

```
dependencies {
  implementation "org.jline:jline:1.1.0"
}
```

それからビルド済の DLL を含めていますので、JNIに手を入れない範囲の修正であれば、こちらのリポジトリを clone するだけで、ご利用いただけます。
もし手元でJNIのビルドにもチャレンジしたいなら wikiの [LLVMの説明ページ](https://github.com/IwaoWatanabe/jline1/wiki/LLVM%E3%81%A8Windows-SDK%E3%81%AE%E5%85%A5%E6%89%8B%E3%81%A8%E8%A8%AD%E5%AE%9A)を参照ください。

## 本家

- https://jline.org/
- https://github.com/jline/jline1
- https://sourceforge.net/projects/jline/  ←　ここで開発が始まった


