# コードレビューのベストプラクティス

PR の出し方と、指摘の伝え方を扱う。

> 必須の CI 検査は [`ci-cd/github-actions.md`](../ci-cd/github-actions.md) #1、PR のタイトルとリリースノートは [`ci-cd/release-strategy.md`](../ci-cd/release-strategy.md) #1、AI が書いたテストの確認は [`testing/test-strategy.md`](../testing/test-strategy.md) #5 を参照。

## ルール

### 1. PR は 1 つの目的に絞り、仕様と検証結果を付けて出す

PR は、単独で理解でき、検証でき、戻せる単位にする。説明には、目的・変えないもの・確かめた方法と結果を書く。人が書いた PR にも、AI が書いた PR にも同じ基準を使う。

**根拠**:
- レビューする人は、差分から「何が変わったか」は読めるが、「何のためか」「なぜ別の方法にしなかったか」は読めない。書かれていないと、推測で承認することになる
- 行数だけで分割を決めない。生成されたファイルの更新は長くても軽く、認可の 10 行の変更は重い。仕様を変えるコードと、それを確かめるテストは同じ PR に入れる
- 大きな機能は、順にマージできる段階に分ける。前の段階に依存する PR は、マージ先を前のブランチにして、順番を説明に書く。GitHub には、この積み重ねを扱う `gh stack` がある
- 検証は、実行したコマンドと結果を書く。「テスト済み」だけでは、何を確かめたのか分からない。確かめていないことも書く
- レビューは、正しさと安全性（仕様、認可、失敗したときの動き）から見る。そこに問題があれば、名前や構成の指摘より先に伝える

**コード例**:
```markdown
<!-- Good: .github/pull_request_template.md -->
## 目的

<!-- 解決する問題と、Issue へのリンク -->

## 変えないもの

<!-- 対象外にしたこと。検討してやめた方法があれば、その理由 -->

## 確かめたこと

<!-- 実行したコマンドと結果。画面の変更なら、前後の画像 -->

## 特に見てほしいところ

<!-- 自信がない箇所、確かめていないこと -->
```

```markdown
<!-- Bad: 差分を見れば分かることだけで、目的も検証も分からない -->
EmailField.tsx と validation.ts を修正しました。テスト済みです。
```

**アンチパターン**:
- AI が作った PR を、作らせた本人が読まずにレビューへ出す。説明できない変更は、レビューの前に直すか消す

**出典**:
- [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html) (Google、1 つにまとまった小さな変更と、テストを一緒に入れること) ※2026-12-31 確認
- [Writing good CL descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html) (Google) ※2026-12-31 確認
- [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) (Google) ※2026-12-31 確認
- [Stacked pull requests CLI commands](https://docs.github.com/en/pull-requests/reference/stacked-prs-cli-commands) (GitHub) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. レビューのコメントには、対応が必須かどうかを付ける

コメントの先頭に、マージ前に必ず直すものか、任意の提案かを書く。整形や未使用の変数のように機械で分かることは、コメントではなく CI に任せる。

**根拠**:
- 重要度がないと、書いた人は軽い提案まで必須だと受け取り、マージが遅れる。逆に、本当に危険な指摘が埋もれる
- 必須の指摘には、起きる問題と条件を書く。好みと区別でき、直し方も選べる
- 同じ指摘を何度もするなら、lint の規則か、文書にする
- ラベルは少なくてよい。Conventional Comments の形式を使うなら、`nitpick:` や `issue (blocking):` のように書く

**コード例**:
```markdown
<!-- Good -->
issue (blocking): `save()` の結果を待っていないので、失敗しても「保存しました」と表示されます。

suggestion (non-blocking): この判定は 3 か所にあります。関数にまとめると、条件の変更が 1 回で済みます。

question: この上限は、API の制限と画面の都合のどちらで決まっていますか？
```

```markdown
<!-- Bad: 直す必要があるのか、何が問題なのか分からない -->
ここ、ちょっと微妙かもしれません。
```

**出典**:
- [Conventional Comments](https://conventionalcomments.org/) (ラベルと blocking / non-blocking) ※2026-12-31 確認
- [How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html) (Google、重要度を示すこと) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 高
**最終更新**: 2026-12-31

---
