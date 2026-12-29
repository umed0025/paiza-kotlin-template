> [!IMPORTANT]
> このリポジトリはアーカイブ済みです。アーカイブ中は Dependabot の脆弱性検知が動かず、警告も表示されません。使う時はアーカイブを解除し、Settings で Dependabot alerts が有効かを確認してください。表示された脆弱性に対応してから使ってください。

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
