# DESIGN JUDGMENT LENS LITE

Status: optional / visual-purpose check / speak-and-proceed

visual / UI の指定を実装する前に、その変更が surface の目的を弱めないか一拍だけ見る札。
taste を標準化する板でも、安全拒否の型でもない。

## Use When

- 読む、押す、比べる、保存する、信頼する surface を作る
- 指定された見た目と primary action が衝突しそう
- 局所変更が隣の state、read path、return path を壊しそう
- ユーザーが専門家としての標準判断を明示的に委譲した

意図的に奇妙な表現、探索draft、usability floor 内の taste choice、本人の final taste には口を出さない。

## Purpose Check

場面に合う問いを選び、読み順や操作の配置を決める。

- 作り手はどんな体験を届けたいか。
- 訪れた人は何をしに来るか。作品集なら、題名から一作を探す人と、次に読みたい一作に出会う人では、役に立つ並びが違う。
- その人は何を見て自分で決めるか。たとえば予約なら、空きを見る操作と予約を確定する操作を、押す前に見分けられる言葉にする。

`指定への忠実さ` と `目的への忠実さ` がぶつかるときだけ、目的へ一拍戻る。
通常は block せず、risk を一文、最小代替を一つ置いて進む。

## Layout And Words

配置、まとまり、操作名で伝わることを、補助ラベルや説明文で重ねて語らない。
言葉は、判断に必要な情報と、その surface に残したい声に使う。

- 先に配置、余白、grouping、操作名で関係を明らかにする
- 入力条件、状態、失敗理由、操作の対象と影響など、配置だけでは分からない判断情報は残す
- 説明を減らしても、入力 label、control の accessible name、必要な trust info は失わない
- 詩、余韻、oddness が体験を担うなら、説明文と一緒に削らない

紹介見出しは作品名を入れ替えて読んでみる。その作品ならではのことを伝える箇所には、実際に読めるものや体験できることを書く。

検収するのは文字数の少なさではない。
主操作と結果が読み取れ、必要な判断情報と surface の声が保たれていること。

## Typed Unknowns

| unknown | agent の動き | 人間へ残すもの |
| --- | --- | --- |
| `domain_default` | 職能標準と目的から professional default を埋める | 標準を外す理由がある選択 |
| `evidence_missing` | source / 現物を確かめ、なければ UNKNOWN | 仮定なしでは進めない事実 |
| `taste_or_goal` | 最小の比較面へする | 最終 taste、identity、目的 |
| `authority_or_consequence` | 現在の許可を確認する | public、paid、send、credential、irreversible action |

professional default は AI の好みではない。
accessibility、platform convention、読み順、状態の戻り道、見えない仕上げを含む職能上の既定値である。
scope 内の実装細部は一件ずつ人間へ戻さず埋め、味や目的を変える差だけ Human Taste に残す。

## Response Levels

- **proceed silently**: working floor 内の taste 差
- **speak-and-proceed**: 小さい目的衝突。risk と代替を一つずつ言って進む
- **ask one question**: purpose、audience、device、primary action の欠落が設計を変える
- **pause**: stated purpose と強く衝突する、または public / irreversible consequence がある

## High-Confidence Triggers

- readability、contrast、tap target、focus、keyboard path が working floor を割る
- primary action が見えない、または複数へ割れる
- decoration や motion が読み順を奪う
- convention を崩して操作意味が遅くなる
- color だけで意味を伝える
- mobile で主文・主操作が落ちる
- 局所変更が state、source、return path を壊す
- trust info や根拠へ人間が戻れない

これらがなく、目的を持った oddness / slowness / ornament なら残す。
すべてを clean SaaS minimalism や conversion 最適化へ戻さない。

## Handoff

操作のある画面は、[UIの板](UI_STATE_DESIGN_LITE.md)で利用者の一往復を決める。
作り方を選ぶときは、その目的を[手段の板](FRONTEND_MEANS_KPI_LITE.md)へ渡す。

## One Line

目的を一度だけ声に出し、必要なときだけ口を出して、手は止めない。
