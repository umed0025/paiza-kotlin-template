> [!IMPORTANT]
> このリポジトリはアーカイブ済みです。アーカイブ中は Dependabot の脆弱性検知が動きません。使う時はアーカイブを解除し、最新の状態で脆弱性をスキャンして、対応を済ませてから使ってください。

# 概要

* paiza 問題 を解くためのテンプレート

# 想定環境

* Intellij IDEA

# 前提知識

* テストケース実行方法

# 使用方法

* clone して使用する
    * private repositoryで管理すること。
* paiza の問題を確認
    * `jp.osilver.paiza.challenges.template.t001` パッケージをコピーして使う。
    * コピー後のパッケージ名修正
    * テストクラスの下のテキストファイルを編集
    * `Main.kt` を実装
    * テスト実行して通ることを確認
    * paiza に `Main.kt` の `package` 部分を除いたものを貼り付けて提出。
