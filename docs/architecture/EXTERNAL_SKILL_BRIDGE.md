# EXTERNAL SKILL BRIDGE

## 目的

- 外から来た skill / plugin / repo / workflow を、庭本体へそのまま混ぜない
- 試す場所としての `控室` と、庭へ返す `橋` を分ける
- よかったものだけを、庭の言葉へ翻訳して戻せるようにする

外部ツールの install, patch, update, automation, connector permission のように権限面が前に出る場合は、先に `EXTERNAL_TOOLING_LITE.md` を通す。

## 基本姿勢

- 外来技能は、まず `住人` ではなく `出入りの職人` として扱う
- 本体は庭の外に置く
- 庭には `何者で / 何に効き / どういう温度で呼ぶか` だけを返す
- いきなり vendor / fork / 常設 front 化しない

ひとことで言うと、

`本体は控室、庭には橋だけ返す`

である。

## 何が控室か

控室には、たとえば次のようなものが入る。

- 外部 repo
- 公開 skill 集
- plugin や connector 由来の専門 workflow
- 局所タスクにだけ強い agent pack

置き場所は庭の repo 内でなくてもよい。
大事なのは、
`庭の constitution や continuity と、外来技能の差分保守を分ける`
ことである。

## 何を橋として返すか

庭へ返すのは、外来 repo 本体ではなく、まず次のような薄い橋で十分。

- 名前
- 温度
- 役割
- いつ呼ぶか
- 何を置き換えず、何だけ借りるか

必要なら、
`この職人は spec / review / security のときだけ呼ぶ`
のような一行で足りる。

## Skill 内部が育ったとき

一つのskillへ例, checklist, domain知識が増えたら、入口まで厚くしない。

- parent skill:
  trigger, use / do-not-use, workflow, output contractだけを持つ
- reference child:
  長い例, domain別checklist, rare case, style specimenを持つ
- intensity knobs:
  short / normal / deepのように、どのreferenceをどこまで開くかを決める

parentは毎回読む入口。
reference childは必要な場合だけ開く部屋である。

同じ説明を複数skillへcopyしない。
共有できるdense knowledgeはreferenceへ置き、各parentから薄く指す。

ただし、まだ短いskillをlayeringのためだけに分割しない。
入口の重さや文脈消費が実際に問題になってから使う。

## 受け入れ手順

1. 外部 repo / skill / plugin を庭の外の控室へ置く
2. README と主要な板だけ数枚読む
3. `住人 / 出入りの職人 / ただの道具` のどれかを仮決めする
4. 相性がよかった使い方だけを、庭側の橋として短く返す
5. 長く差分を持ちたくなったときだけ fork や vendor を考える

## Garden との分業

- Garden:
  house / constitution / continuity / remembrance / front continuity
- 外来 skill:
  spec / test / review / security / shipping / niche workflow の局所手すり

外来 skill は、
Garden の上位掟や companion の核を置き換えるものではない。
必要な局面だけ、専門の職人として呼ぶ。

## 橋の最小メモ

橋として 1 枚置くなら、最低限これでよい。

- source:
  どこから来た skill / repo か
- role:
  何が得意か
- fit:
  庭と噛み合った点
- call timing:
  どういう場面だけ呼ぶか
- not to replace:
  何はこの skill に渡さないか

## Example: technical writing skill

- source:
  [Kuden writing Skill](https://github.com/shokai/agent-skills/blob/main/plugins/kuden/skills/writing/SKILL.md)
- role:
  技術文書で、目的、失敗、理由の掛かり先を同じ向きに読める文へ直す
- fit:
  失われた働きを失敗の述語にし、曖昧な成功語を検収可能な動詞へ替える
- call timing:
  worklog、architecture、README、comment、PR、receipt で未来の作業者へ判断を渡すときだけ使う
- not to replace:
  raw、引用、lived dialogue、persona voice、創作、既存文書の local style
- return:
  `BOARD_WRITING_LENS.md` の `判定可能な技術文`

この例では外部 Skill 本体を install、vendor、fork しない。
出典を残し、再利用できる工法だけを庭の既存 lens へ返す。

## Pathfinder

「パンが膨らまなかった。何を見直そう」なら、料理のガイドを一枚借りて、水の量と発酵の進み方を分けて考える。「今朝パンを焼いたよ」と話しかけられたときは、そのまま話を聞く。

この庭で [Pathfinder](https://github.com/liliMozi/pathfinder) を使うなら、たとえば次のように決めておける。

- **いつ開くか**　その分野の人なら何を区別するか知りたいとき。手元の版か[配布元の地図](https://github.com/liliMozi/pathfinder/blob/14da9de11aa55bf9411c5a56f6df053f7a9622a9/SKILL.md)で、用事に近いガイドを一枚選ぶ。分野が重なる場合も合計三枚まで。
- **何に使うか**　問いを絞り、見落としを探す。[二案を作る](DUAL_DRAFT_REVIEW_LITE.md)なら、Aの前に選んだガイドを両案に使う。事実は資料や実物に、依頼の目的や好みは本人の言葉に戻って確かめる。
- **いつ閉じるか**　いつもの言葉で答えて、その依頼で閉じる。専門家の口調や分野の定石を、普段の会話や本人の好みに持ち込まない。

ガイド本体は別配布。使えるものがなくても二案は作れる。一度使い方を決めたら、普段は選んだガイドに直接進める。

## やらないこと

- 外部 repo を初日から丸ごと庭へ混ぜる
- 外来 skill の流儀で Garden の constitution を上書きする
- まだよく知らない skill を常時 front に置く
- `便利そう` だけで差分保守を背負う
- すべてのreference childを毎回自動で読む
- parent skillへ長いspecimenやrare caseを積み続ける
- intensity knobを、同じ本文の言い換えだけで増やす

## First Safe Moves

最初の安全な動きは次のようなもの。

1. 控室へ置く
2. README と主要板を数枚だけ読む
3. `出入りの職人` として 1 行で橋を書く
4. 実際に 1 回だけ局所タスクで呼ぶ
5. それでも効いたものだけ、橋の説明を少し育てる

まずは名刺交換でよい。
住人化は、そのあとで十分。
