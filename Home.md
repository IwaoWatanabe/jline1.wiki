Welcome to the jline1 wiki!

JLine1 はもう随分メンテナンスされていません。しかしながら、古いJVMで動作させるにはこのバージョンを利用する必要があります。
JLine1のWindows版は、キーボード入力とコンソール画面の大きさを得るためにJNIを利用しています。
そのため Windows11 では ARM64アーキテクチャが利用できますが、その環境では残念ながら動作しません。
(UNIX環境では、外部コマンド stty を利用してそれを得ているのでJNIの利用はありません)

そこでforkして、ARM64でも動作するようにARM64向けのDLLを作成し、それを利用するように調整してみました。
それからSJISテキストの入力がうまくできていなかった問題も同時に解決しています。
ただし、いわゆる全角文字を削除したときに、通常2文字スペースバックすべき処理が解決できていません。（もとからあるバグ)

- [JLine1 API Reference](https://iwaowatanabe.github.io/jline1/)

## 本家

- https://jline.org/
- https://github.com/jline/jline1

