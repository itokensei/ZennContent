---
title: "（仮）Tagless Final の Final は圏論の Final か？ AI の答えを Lean で確かめた"
emoji: "🏁"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["lean4", "圏論", "関数型プログラミング", "taglessfinal", "ai"]
published: false
publication_name: "nextbeat"
---

# はじめに

友人から「Tagless Final はいいぞ」と勧められました。Tagless Final は、DSL（小さな言語）の書き方の一つで、構文木をデータとして作る「Initial」なやり方と対比されます。

Initial と Final が並んでいれば、大学院まで圏論を学んできた身としては、始対象（initial object）と終対象（terminal object。final object とも呼ばれます）を連想します。構文木は始代数なので、その双対の終余代数（final coalgebra）のことかもしれません。気になったので、Google 検索の AI モードに「Tagless Final はなぜそう呼ばれている？」と聞いてみました（2026年11月頃）。その答えの一部です。

> 圏論という数学の概念における「最終対象（Terminal/Final object）」に由来しています。

ところが問い直すと、AI は前言を翻しました。その訂正にも出典はありません。

そこで、Tagless Final の「Final」は圏論の Final（終対象・終余代数）なのか、違うなら数学的には何なのかを、原典を読んだうえで Lean 4 で証明を書いて確かめることにしました。確かめた結果、少なくとも一階の言語（通常の代数的データ型）では、Tagless Final も Initial と同じ始代数を別の形で表したものでした。

前提として、圏・関手・始対象・余極限くらいの言葉は既知とします。コードは Lean 4（v4.26.0）で書きました。エラーを見せるための1か所を除き、記事中のコードはすべて型検査を通しています。

# Tagless Final とは

## 整数と足し算だけの言語

整数リテラルと足し算だけからなる小さな言語を考えます。`1 + (2 + 3)` のような式が書けて、それを「計算する」「文字列にする」など、いくつかの方法で解釈したいとします。

## 構文木を作ってから解釈する（Initial）

Initial なやり方では、構文木をデータ型として定義します。

```lean
inductive Expr where
  | literal : Int → Expr
  | add : Expr → Expr → Expr
```

`literal` は整数リテラル、`add` は足し算です。たとえば `.add (.literal 1) (.literal 2)` が `1 + 2` です。

解釈は、構文木を再帰的に畳み込む関数として書きます。「整数をどう解釈するか」と「足し算をどう解釈するか」の組を、解釈（インタプリタ）としてまとめておきます。

```lean
structure ExprAlg (Y : Type) where
  literal : Int → Y
  add : Y → Y → Y

def fold {Y : Type} (alg : ExprAlg Y) : Expr → Y
  | .literal n   => alg.literal n
  | .add a b => alg.add (fold alg a) (fold alg b)

def evalAlg : ExprAlg Int    := ⟨id, (· + ·)⟩
def showAlg : ExprAlg String := ⟨toString, fun a b => s!"({a} + {b})"⟩

def e1 : Expr := .add (.literal 1) (.add (.literal 2) (.literal 3))

#eval fold evalAlg e1  -- 6
#eval fold showAlg e1  -- "(1 + (2 + 3))"
```

構文木というデータが先にあって、解釈は後から渡します。これが **Initial** なやり方です。

## 解釈を受け取る関数として書く（Final）

Tagless Final では構文木を作らず、式を「解釈を受け取って、その解釈での結果を返す関数」として直接書きます。

```lean
def f1 {Y : Type} (alg : ExprAlg Y) : Y :=
  alg.add (alg.literal 1) (alg.add (alg.literal 2) (alg.literal 3))

#eval f1 evalAlg  -- 6
#eval f1 showAlg  -- "(1 + (2 + 3))"
```

同じ `1 + (2 + 3)` ですが、`f1` は `Expr` の木を作りません。渡された解釈 `alg` を使って、その場で値を組み立てるだけです。こちらが **Final** なやり方です。

## 何がうれしいのか

どちらのやり方でも、解釈は後から何個でも足せます。新しい `ExprAlg` の値を1つ作るだけです。ここでの `Y` を型構成子 `F[_]` に一般化すると、Scala や Haskell でよく見る形になります。`F` に `IO` を渡せば本番用、`Id` や `State` を渡せばテスト用、という使い方もこの延長にあります。

違いが出るのは構文を足すときです。Initial で引き算を足すには `Expr` を書き換えて、既存の解釈すべてに場合分けを足す必要があります。Final なら、引き算を持つ別の `structure` を用意すれば、既存の式やコードには手を入れずに済みます。

## なぜ Tagless なのか

名前の前半の Tagless にも触れておきます。上の例には整数しか出てこないので、型を区別する必要がありません。ところが、整数と真偽値と関数を持つ言語を Initial で書こうとすると、事情が変わります。構文木を一つのデータ型にまとめると、評価結果も「整数か、真偽値か、関数か」の印（タグ）を付けた値で返すしかありません。足し算のたびに、実行時にタグを確かめることになります。

原論文はこの問題を扱っていて、要旨にこうあります。

> We have built the first family of tagless interpretations for a higher-order typed object language in a typed metalanguage (Haskell or ML) that require no dependent types, generalized algebraic data types, or postprocessing to eliminate tags.

Final のやり方なら、解釈の型を `Y : Type → Type` に広げて、整数の式は `Y Int`、真偽値の式は `Y Bool` のように、対象言語の型をそのまま解釈の型に反映できます。そのためタグを持ち出さずに済みます。これが Tagless の意味です。この記事で追うのは、名前の後半の Final のほうです。

# 「Final」の由来

## 2回目の答え

最初の答えは冒頭のとおり「圏論の最終対象に由来」でした。そこで「Tagless Final が圏論的な Final ってどういうこと？」と聞き直すと、今度はこう返ってきました。

> 結論から言うと、「Tagless Finalの『Final』は、厳密な圏論の『最終対象（Final Object）』そのものではない」というのが、原著論文の著者であるOleg Kiselyov氏らによって明かされている事実です。
>
> 「（データ構造を構築する）Initial（初期）アプローチの対義語として、ふさわしいからFinal（最終）と呼ぶことにした」

著者の発言として鉤括弧で引用していますが、出典はありません。

## 原典を見ると

著者の一人である Oleg Kiselyov 氏のサイトには、次のように書かれています。

> Although the paper itself does not use the name `tagless-final', it gives a hint about its origins, which by now may be regarded as historical accidents.

> The name `tagless-final' seems to have arose spontaneously, and stuck.

論文のタイトルは "Finally Tagless, Partially Evaluated" で、Finally という語は入っていますが、`tagless-final` という呼び名は論文には出てきません。この呼び名は自然に広まって定着したもので、由来は「歴史的な偶然」とのことです。同じページには、二つの表現が対で名付けられたことも書かれています。

> to be labeled, for historical reasons, `initial' and `final'.

Initial と対になっている、という点では AI の2回目の答えは外れていません。ただ、著者の発言として引いた「対義語として、ふさわしいからFinalと呼ぶことにした」という文は、原典のどこにも見当たりませんでした。「ユーモア」という話もありません。訂正後の答えは、もっともらしい引用を作って著者の言葉にしていたことになります。

論文が由来の「ヒント」を与えているとありますが、それが何を指すのかは書かれていません。まず考えられるのはタイトルの "Finally" です。もう一つは、要旨のこの一文かもしれません。

> we represent object terms not in an initial algebra but using the coalgebraic structure of the lambda-calculus.

「始代数（initial algebra）ではなく」とあるので、Initial との対比が名前の背景にあるのでしょう。「coalgebraic」という語からは終余代数を連想します。AI の最初の答えも、このあたりから出てきたのかもしれません。

ちなみに Tagless についても、AI は最初「型安全のため」と説明し、一階の言語なら型ごとにデータ型を分ければ済むと指摘すると撤回しました。前の章で見たとおり高階の言語では分けられないので、最初の説明は半分当たっていたことになります。

# 構文木は始代数

名前の由来は分かりました。残るのは、Final の表現が数学的に Final なのかどうかです。高階の言語は扱いが重くなるので、以降は一階の例題の言語に絞って確かめます。

## F-代数と始代数

圏 $\mathcal{C}$ 上の関手 $L : \mathcal{C} \to \mathcal{C}$ に対し、対象 $Y$ と射 $\beta : LY \to Y$ の組 $(Y, \beta)$ を **$L$-代数** と呼びます。$L$-代数の射 $h : (Y, \beta) \to (Z, \gamma)$ は、$h \circ \beta = \gamma \circ Lh$ を満たす射 $h : Y \to Z$ です。$L$-代数の圏 $\mathbf{Alg}(L)$ の始対象を **始代数** と呼びます。

例題の言語では、集合の圏 $\mathbf{Set}$ 上で

$$
LX = \mathbb{Z} + X \times X
$$

とします。余積の普遍性から、射 $LY \to Y$ は「$\mathbb{Z} \to Y$ と $Y \times Y \to Y$ の組」と同じです。後者をカリー化すれば `Y → Y → Y` なので、Lean の `ExprAlg Y` は $L$-代数そのものです。そして `Expr` は $L$ の始代数で、任意の $L$-代数への唯一の射が `fold` です（次の節の Adámek の定理で裏付けます）。

## 始代数の存在と Adámek の定理

始代数はいつでも存在するわけではありません。たとえば冪集合関手 $\mathcal{P}$ には始代数がありません。始代数 $(A, \alpha)$ の構造射 $\alpha$ は同型になる（Lambek の補題）ので、もし存在すれば $\mathcal{P}A \cong A$ となり、Cantor の定理に反します。

Lean で、任意の型構成子 `f` について「自由モナド」を定義しようとすると、拒否されます。

```lean
inductive Free (f : Type → Type) (a : Type) where
  | pure : a → Free f a
  | roll : f (Free f a) → Free f a
-- error: (kernel) arg #3 of 'Free.roll' contains a non valid occurrence
--        of the datatypes being declared
```

Lean は、定義しようとしている型が引数の「正の位置」にしか現れないこと（strict positivity）を構文的に検査します。`f` は型変数で中身が分からないので、この検査を通せません。もし許すと、`f := fun Y => Y → Prop` とおけます。すると `roll : (Free f a → Prop) → Free f a` が単射になり、Cantor の対角線論法から矛盾する型が作れてしまいます。

Haskell では `data Free f a = Pure a | Roll (f (Free f a))` が普通に書けますね。Haskell はこの検査をしませんし、その型は集合ではなく、停止しない計算も値に含む意味論で解釈されます。

始代数が存在するための十分条件の一つに、Adámek の定理があります。ここで $\omega$-余極限とは、$X_0 \to X_1 \to X_2 \to \cdots$ という可算の鎖の余極限のことです。

:::message
**Adámek の定理**　圏 $\mathcal{C}$ が始対象 $0$ と $\omega$-余極限を持ち、関手 $L$ が $\omega$-余極限を保つとする。このとき、鎖

$$
D : 0 \xrightarrow{\;!\;} L0 \xrightarrow{\;L!\;} L^2 0 \xrightarrow{\;L^2 !\;} \cdots
$$

の余極限 $A = \operatorname{colim} D$ は $L$ の始代数になる。
:::

証明の流れを書いておきます。ここは AI に問い返しながら、自分で組み立て直しました。

$L$ は $\omega$-余極限を保つので、$LA \cong \operatorname{colim} LD$ です。$LD$ は $L0 \to L^2 0 \to \cdots$ で、これは $D$ から先頭の $0$ を除いたものです。先頭の1項を除いても余極限は変わらないので、$\operatorname{colim} LD \cong \operatorname{colim} D = A$ となり、同型 $\alpha : LA \cong A$ が得られます。

任意の $L$-代数 $(Y, \beta)$ に対しては、$f_0 = \,! : 0 \to Y$、$f_{n+1} = \beta \circ L f_n$ とおくと、$D$ からの余錐になります。余極限の普遍性から $f : A \to Y$ が一つに決まります。これが $L$-代数の射であることと一意性も、同じく普遍性から従います。

多項式関手 $LX = \mathbb{Z} + X \times X$ は $\omega$-余極限を保つので、この定理が使えます。$L^n 0$ は深さ $n$ 未満の構文木の全体（リテラルだけの木を深さ 0 と数えます）で、その和集合が有限の深さの構文木全体、つまり `Expr` です。

## 自由モナドの構成

Scala や Haskell では、Tagless Final はよく Free モナドと比べられます。Free モナドは構文木を作る Initial 側の代表で、これも始代数として作れます。

関手 $T$ と対象 $X$ に対し、関手 $H_X(Y) = X + TY$ を考えます。$T$ が $\omega$-余極限を保てば $H_X$ も保つので、Adámek の定理から始代数が存在します。それを $FX$ と書くと、Lambek の補題から

$$
FX \cong X + T(FX)
$$

となります。左の入射 $X \to FX$ がモナドの単位 $\eta$ で、Haskell の `Pure` です。右の入射 $T(FX) \to FX$ が `Roll` です。

モナドの積 $\mu : F(FX) \to FX$ は、始代数の普遍性から得られます。$FX$ は $[\mathrm{id}, \mathrm{roll}] : FX + T(FX) \to FX$ によって $H_{FX}$-代数になるので、始代数 $F(FX)$ からそこへの唯一の射を $\mu$ とします。プログラムで言えば、葉に置かれた木を差し込んで平らにする操作（代入）です。

例題の $L$ について、Lean で具体的に書くとこうなります。`var` が葉（変数）です。

```lean
inductive Term (X : Type) where
  | var : X → Term X
  | literal : Int → Term X
  | add : Term X → Term X → Term X

def Term.bind {X Y : Type} : Term X → (X → Term Y) → Term Y
  | .var x,   k => k x
  | .literal n,   _ => .literal n
  | .add a b, k => .add (a.bind k) (b.bind k)

def Term.join {X : Type} (t : Term (Term X)) : Term X := t.bind id  -- μ
```

## Expr は「変数のない項」

変数の集合を空にした $F0$ は、変数を含まない構文木の全体です。実際、`Term Empty` と `Expr` は同型です。

```lean
def toExpr : Term Empty → Expr
  | .var x   => nomatch x
  | .literal n   => .literal n
  | .add a b => .add (toExpr a) (toExpr b)

def ofExpr : Expr → Term Empty
  | .literal n   => .literal n
  | .add a b => .add (ofExpr a) (ofExpr b)

theorem to_of (e : Expr) : toExpr (ofExpr e) = e := by
  induction e <;> simp [ofExpr, toExpr, *]

theorem of_to (t : Term Empty) : ofExpr (toExpr t) = t := by
  induction t with
  | var x => exact nomatch x
  | literal n => rfl
  | add a b iha ihb => simp [toExpr, ofExpr, iha, ihb]
```

Initial 側は名前のとおり始代数でした。Free モナドも、変数ごとに始代数をとったものです。

# Final 側も始代数だった

## Böhm-Berarducci エンコーディング

Final の書き方で、式 `f1` の型は「どんな `Y` とどんな `ExprAlg Y` を渡されても `Y` を返す」でした。この型そのものに名前をつけます。

```lean
def Church : Type 1 := (Y : Type) → ExprAlg Y → Y
```

数式で書けば $\forall Y.\, ((LY \to Y) \to Y)$ です。自然数のチャーチ数 $\forall Y.\,((Y \to Y) \to Y \to Y)$ を一般の関手に広げたもので、型付きラムダ計算の文脈では **Böhm-Berarducci エンコーディング** と呼ばれます。Kiselyov 氏も、通常の代数的データ型については Tagless Final の表現は Böhm-Berarducci エンコーディングの一種だと書いています。

> Thus, for ordinary algebraic data types, the tagless-final representation is a form of the Boehm-Berarducci encoding

Lean で書くと、`Church` は `Type` ではなく `Type 1` に入ります。`Type` 全体を量化しているからです。System F（や `RankNTypes` を使った Haskell）は非可述的（impredicative）なので同じ型が `Expr` と同じ宇宙に収まりますが、可述的な Lean の `Type` ではそうなりません。

## 構文木と関数を行き来する

構文木から関数へは `fold` を部分適用すれば移れます。関数から構文木へは、構文木自身のコンストラクタを解釈として渡せば移れます。

```lean
def toChurch (e : Expr) : Church := fun _ alg => fold alg e
def fromChurch (c : Church) : Expr := c Expr ⟨.literal, .add⟩
```

構文木を関数にして、また構文木に戻すと元に戻ることは、帰納法で証明できます。

```lean
theorem fold_ctor (e : Expr) : fold ⟨.literal, .add⟩ e = e := by
  induction e with
  | literal n => rfl
  | add a b iha ihb => simp [fold, iha, ihb]

theorem from_to (e : Expr) : fromChurch (toChurch e) = e := fold_ctor e
```

逆に、関数を構文木にしてまた関数に戻す向きは、このままでは証明できません。`Church` の値 `c` が、渡された `Y` によって振る舞いを変えないこと、つまり **パラメトリシティ** が必要になるからです。これを仮定として渡すと証明が通ります。

```lean
def IsHom {Y Z : Type} (β : ExprAlg Y) (γ : ExprAlg Z) (h : Y → Z) : Prop :=
  (∀ n, h (β.literal n) = γ.literal n) ∧ (∀ a b, h (β.add a b) = γ.add (h a) (h b))

theorem to_from (c : Church)
    (param : ∀ (Y Z : Type) (β : ExprAlg Y) (γ : ExprAlg Z) (h : Y → Z),
      IsHom β γ h → h (c Y β) = c Z γ) :
    toChurch (fromChurch c) = c := by
  funext Y β
  apply param Expr Y ⟨.literal, .add⟩ β (fold β)
  exact ⟨fun _ => rfl, fun _ _ => rfl⟩
```

仮定 `param` は「代数の射 `h` と可換である」という条件です。System F で定義できる項は関係的パラメトリシティ（Reynolds）を満たし、関係として関数 `h` のグラフをとるとこの条件が出てきます（Wadler の自由定理）。一方、Lean の中ではパラメトリシティは証明できません。さらに古典論理の公理を使うと、`Y` が何かで場合分けする `Church` の値（反例）まで書けてしまいます。仮定として外に出したのはそのためです。

## 極限で見る

この「代数の射と可換な族」を圏論の言葉で書き直してみます。

忘却関手 $U : \mathbf{Alg}(L) \to \mathbf{Set}$ を考えます。$U$ の極限 $\lim U$ の元とは、各 $L$-代数 $(Y, \beta)$ に元 $x_{(Y,\beta)} \in Y$ を一つずつ選んだ族のことです。ただし、任意の代数の射 $h : (Y, \beta) \to (Z, \gamma)$ について $h(x_{(Y,\beta)}) = x_{(Z,\gamma)}$ を満たすものに限ります。パラメトリシティを満たす `Church` の値は、まさにこの族です。

:::message
**命題**　$(A, \alpha)$ が始代数なら、$\lim U \cong A$（$L$-代数として）。
:::

**証明**　$a \in A$ に対し、$x_{(Y,\beta)} = \mathrm{fold}_\beta(a)$ とおきます。代数の射 $h$ に対して、$h \circ \mathrm{fold}_\beta$ と $\mathrm{fold}_\gamma$ はどちらも始代数からの射なので一致します。よってこれは族の条件を満たします。逆に族 $x$ に対しては、始代数自身での値 $x_{(A,\alpha)} \in A$ をとります。

- $a$ から族を作って戻すと $\mathrm{fold}_\alpha(a)$ です。$\mathrm{fold}_\alpha = \mathrm{id}$ なので $a$ に戻ります。
- 族 $x$ から $x_{(A,\alpha)}$ をとって族を作り直すと、$\mathrm{fold}_\beta(x_{(A,\alpha)})$ です。$\mathrm{fold}_\beta$ は代数の射なので、族の条件から $x_{(Y,\beta)}$ に等しくなります。

最後に、$\lim U$ には成分ごとの演算（$\mathrm{literal}$ は各成分で $\beta$ の $\mathrm{literal}$、$\mathrm{add}$ は各成分で $\beta$ の $\mathrm{add}$）で $L$-代数の構造が入ります。代数の射 $h$ は $h(\beta.\mathrm{add}(x, y)) = \gamma.\mathrm{add}(hx, hy)$ を満たすので、こうしてできた族もまた族の条件を満たします。$\mathrm{fold}_\beta$ が代数の射であることから、上の全単射はこの構造を保ちます。□

Lean の `from_to` が前者、`to_from` が後者にあたります。後者で族の条件を使ったところで、Lean では仮定 `param` を使っています。

一般に、添字の圏が始対象 $i$ を持てば、その上の関手 $G$ の極限は $G(i)$ に一致します。上の命題はその特別な場合です。$\mathbf{Alg}(L)$ は大きな圏なので、一般にはその上の極限が集合になる保証はありませんが、ここでは始対象があるおかげで $UA$ に一致します。

同じことを米田の補題でも言えます。始対象 $A$ から出る射はただ一つなので、表現関手 $\mathrm{Hom}(A, -)$ は一点集合への定数関手です。したがって $\lim U = \mathrm{Nat}(\mathrm{Hom}(A, -), U)$ で、上の命題は（共変版の）米田の補題 $\mathrm{Nat}(\mathrm{Hom}(A, -), U) \cong UA$ の特別な場合とも読めます。

## 終余代数との違い

極限は錐の圏の終対象なので、その意味では $\lim U$ も「Final」です。ただ、それは錐の圏での話で、名前の由来とも終余代数とも関係ありません。

終余代数とは集合の大きさで区別できます。$L$ の終余代数は、無限の深さも許す構文木の全体で、これは非可算集合です。一方、始代数（有限の木の全体）は可算なので、両者は同型になりません。なお、Haskell の意味論（CPO）では始代数と終余代数が一致してしまうので、この区別は $\mathbf{Set}$ で考えたときの話です。

## 原典の答え

Kiselyov 氏のサイトにも、一階の言語について次の一文があります。

> both final and initial representations are initial algebras, and hence isomorphic.

自分で確かめた結果と一致しています。

論文の要旨にあった「not in an initial algebra」は、高階の言語についての記述です。一階の言語に限れば、「始代数ではない」とされた表現も、始代数の別の表し方になっていました。

# おわりに

Tagless Final の「Final」は、圏論の終対象や終余代数を指して付けられた名前ではありませんでした。呼び名は論文の外で広まったもので、著者は「歴史的な偶然」と書いています。Initial と対になるラベルで、背景には論文タイトルの "Finally" や「始代数ではない表現」という対比があったようです。

数学的には、少なくとも一階の言語では、Initial も Final も同じ始代数の表し方でした。Initial は始代数（構文木）そのもので、Final はパラメトリシティを満たすものに限れば忘却関手の極限 $\lim U$ です。始代数があれば両者は $L$-代数として同型になります。Lean では、片道は帰納法で、もう片道はパラメトリシティを仮定して証明できました。無限の木を含む終余代数とは同型になりません。高階の言語でどうなるかは、今回は追えていません。

AI の答えは、最初は誤りで、訂正後も著者の発言を作っていました。Tagless の説明では、正しかった内容を指摘に押されて引っ込めてもいます。とはいえ、問答の相手としては役に立ちました。Adámek の定理の証明や自由モナドの構成は、AI に問い返しながら思い出したものです。AI が肯定しても訂正しても、そのまま受け取らずに原典と証明で確かめる、というのが今回の教訓でした。

# 参考文献

- J. Carette, O. Kiselyov, C. Shan, "Finally Tagless, Partially Evaluated: Tagless Staged Interpreters for Simpler Typed Languages", *Journal of Functional Programming* 19(5):509–543, 2009.
- O. Kiselyov, "Typed Tagless Final Interpreters", https://okmij.org/ftp/tagless-final/index.html
- O. Kiselyov, "Boehm-Berarducci encoding", https://okmij.org/ftp/tagless-final/course/Boehm-Berarducci.html
- C. Böhm, A. Berarducci, "Automatic Synthesis of Typed Lambda-Programs on Term Algebras", *Theoretical Computer Science* 39:135–154, 1985.
- J. Adámek, "Free algebras and automata realizations in the language of categories", *Commentationes Mathematicae Universitatis Carolinae* 15(4), 1974.
- J. C. Reynolds, "Types, Abstraction and Parametric Polymorphism", *Information Processing* 83, 1983.
- P. Wadler, "Theorems for free!", *FPCA* 1989.
