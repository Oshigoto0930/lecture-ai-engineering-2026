# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（Codespaces） / Quri（quri.omnicamp.us）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：model=gemini-3.5-flash-lite

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | 宿題の提出方法は？ | ○ | 具体的なPRの方法などへの言及はなし |
| 2 | 講座の修了要件は？ | ○ | 具体的な数字も含めて正しい回答 |
| 3 | 第6回と第4回の講義内容の違いは？ | ○ | カリキュラムを参照して言及 |

- 原因がありそうなところ（一言）： keyword_searchが正しく検索出来ている
- 失敗の分類と件数：

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：pydantic_ai_engine.pyに"Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement."を追加
- 比べた質問：宿題の提出方法は？
- 変更前の回答（要点）とトレースの `prompt=`：e8bc154203bc
- 変更後の回答（要点）とトレースの `prompt=`：657aa0594389
- 違い（変わらなかった場合も、そのまま書く）：変更後は第8回のみを参照していたため，誤った回答となった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：
- 気づき・疑問：
