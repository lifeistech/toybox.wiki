## ファイル構成
- プロジェクトのルートディレクトリの中に1toyにつき1project作成
- 新しくtoyを作成する場合
  - mainからブランチを切って新しくprojectを作成
  - プロジェクト名は大文字ではじめる

## ブランチの命名規則
| ブランチ名 | 命名規則 |
| --- | --- |
| `main` |  |
| `feature/hogehgoe` | 機能追加 |
| `fix/hogehoge` | 不具合修正 |



## コミットの単位
- addは編集しているフォルダを指定する(不要な別ブランチの空フォルダが含まれてしまうため)
- プロジェクト作成とコードを書く部分は分ける
- 複数の機能がある場合は機能もコミットを分ける


## コミットメッセージ
- `feat:hogehoge(nihongo)`
- `fix:hogehoge(nihongo)`
- `remove:hogehoge(nihongo)`
- `refactor:hogehoge(nihongo)`
- 実務では英語を求められる場合もあるが、日本語で良い


## PR
- 完成していないものはdraft pull requestにする
- PROpenの前にstoryboardはibtool --upgradeをかけておいて綺麗にしておく
  - `% find . -name "*.storyboard" | xargs -IFILE xcrun ibtool --upgrade FILE --write FILE`
- reviewerは
  - コードを書く場合 `@nokonoko2057`, `@masakazozaki`, `@kyoya1123`を指定
  - README, コメントを書く場合 `@masakazozaki`, `@kyoya1123`を指定
  - 2日以上reviewされない場合はslackでメンション 
- developmentにissueを指定
- タイトルはわかりやすく
- mergeは全員のApproveが出てから
- reviewで指摘された箇所を直したら、修正完了した事をreviewerにメンションしてコメント(指摘のコメントに対して個別に対応した事を報告する)
- 完成していないPRはDraft PRにしてPRにする
- 見た目に関する議論ではスクリーンショットを貼る
- reviewerは、最後にapproveした人がmerge

## コーディング規約
- [コーディング規約](https://github.com/lifeistech/toybox/wiki/%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E8%A6%8F%E7%B4%84)
  - 理解しやすくするために、意識していることが書かれてます。コードのサンプルを作成時もこちらをご覧ください。
