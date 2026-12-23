---
title: "（仮）Tagless Final の Final は圏論の Final か？ AI の答えを Lean で確かめた"
emoji: "🏁"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["lean4", "圏論", "関数型プログラミング", "taglessfinal", "ai"]
published: false
publication_name: "nextbeat"
---

# はじめに

友人から副作用をドメインから分離する方法としてTagless Finalを勧められました。Tagless Final はDSLの書き方の一つですが、やたらカッコいい名前をしています。Tagless Finalがどのような手法でなぜ有益なのか調べると同時に、その名前の由来について雑にAIに聞いてみたところ、興味深い返答をしてきました。

> 2. なぜ「Final（ファイナル）」なのか？
>プログラミング言語の解釈（エンコーディング）の設計手法には、大きく分けてInitial（初期）とFinal（最終）の2つがあります。
>• Initial（初期エンコーディング）:
>代数的なデータ型（ケースクラスや列挙型など）を使って、最初に「データ構造（構文木）」そのものを構築します。その後に、それを解釈する関数（インタプリタ）を別で実装します。
>• Final（最終エンコーディング）:
>データ構造を先に作らず、関数（代数）のインターフェース（インターフェースや型クラス）を先に定義します。値はそのインターフェースの「評価結果そのも>の」として表現されます。圏論という数学の概念における「最終対象（Terminal/Final object）」に由来しています。

圏論を学んできた身としては、最後の一文で圏論の概念に関わりがあるのかと大変ワクワクしたのですが、深掘りして質問するとどうやらハルシネーションだったようです。では、Tagless Final は数学的に何なのか。この手法の元になったのは Carette・Kiselyov・Shan の論文 "Finally Tagless, Partially Evaluated"（2009）で、著者の一人の Oleg Kiselyov 氏が自身のサイトで解説を公開しています。そこには、Final 側は Initial 側と同じ始代数を別の形で表したものだ、と書かれていました。

> both final and initial representations are initial algebras, and hence isomorphic.

本記事では、Tagless Final について簡単に説明した上で、Initial 側の自由モナドが実際に始代数（initial algebra）になっていることを確かめます。前提として、圏・関手・始対象・余極限くらいの言葉は既知とします。数学的な主張は、Lean 4（v4.26.0）のコードでも書いて、意味をつかめるようにしています。記事中のコードはすべて型検査を通していて、証明を補強するものです。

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

ちなみに Tagless についても、AI は最初「型安全のため」と説明し、一階の言語なら型ごとにデータ型を分ければ済むと指摘すると撤回しました。

# 構文木は始代数

名前の由来は分かりました。ここからは数学の話です。高階の言語は扱いが重くなるので、以降は一階の例題の言語に絞ります。

## F-代数と始代数

圏 $\mathcal{C}$ 上の関手 $L : \mathcal{C} \to \mathcal{C}$ に対し、対象 $Y$ と射 $\beta : LY \to Y$ の組 $(Y, \beta)$ を **$L$-代数** と呼びます。$L$-代数の射 $h : (Y, \beta) \to (Z, \gamma)$ は、$h \circ \beta = \gamma \circ Lh$ を満たす射 $h : Y \to Z$ です。$L$-代数の圏 $\mathbf{Alg}(L)$ の始対象を **始代数** と呼びます。

例題の言語では、集合の圏 $\mathbf{Set}$ 上で

$$
LX = \mathbb{Z} + X \times X
$$

とします。余積の普遍性から、射 $LY \to Y$ は「$\mathbb{Z} \to Y$ と $Y \times Y \to Y$ の組」と同じです。後者をカリー化すれば `Y → Y → Y` なので、Lean の `ExprAlg Y` は $L$-代数そのものです。そして `Expr` は $L$ の始代数で、任意の $L$-代数への唯一の射が `fold` です（次の節の Adámek の定理で裏付けます）。

## 始代数の存在と Adámek の定理

始代数はいつでも存在するわけではありません。なお、始代数 $(A, \alpha)$ の構造射 $\alpha$ は同型になります（Lambek の補題）。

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

# Final 側について

## Böhm-Berarducci エンコーディング

Final の書き方で、式 `f1` の型は「どんな `Y` とどんな `ExprAlg Y` を渡されても `Y` を返す」でした。この型そのものに名前をつけます。

```lean
def Church : Type 1 := (Y : Type) → ExprAlg Y → Y
```

数式で書けば $\forall Y.\, ((LY \to Y) \to Y)$ です。自然数のチャーチ数 $\forall Y.\,((Y \to Y) \to Y \to Y)$ を一般の関手に広げたもので、型付きラムダ計算の文脈では **Böhm-Berarducci エンコーディング** と呼ばれます。Kiselyov 氏も、通常の代数的データ型については Tagless Final の表現は Böhm-Berarducci エンコーディングの一種だと書いています。

> Thus, for ordinary algebraic data types, the tagless-final representation is a form of the Boehm-Berarducci encoding

## Final 側も始代数になる

Kiselyov 氏のサイトの解説（Algebras）では、Final の値のうち、演算から帰納的に作られるものだけを集めた集合を考え、それが始代数になることを論じています。例題の言語 $L$ で、同じことを確かめます。

まず、`Church` の上に演算を定義し、それで閉じた最小の部分集合を `TFc` とします。

```lean
def Church.literal (n : Int) : Church := fun _ β => β.literal n
def Church.add (c d : Church) : Church := fun Y β => β.add (c Y β) (d Y β)

-- TFc：literal と add で閉じた最小の部分集合（nothing else is in TFc）
inductive InTFc : Church → Prop
  | literal (n : Int) : InTFc (Church.literal n)
  | add {c d : Church} : InTFc c → InTFc d → InTFc (Church.add c d)

def TFc : Type 1 := { c : Church // InTFc c }

-- 1. TFc は literal と add で閉じている（L-代数の演算）
def TFc.literal (n : Int) : TFc := ⟨Church.literal n, .literal n⟩
def TFc.add (c d : TFc) : TFc := ⟨Church.add c.1 d.1, .add c.2 d.2⟩
```

任意の $L$-代数 $(Y, \beta)$ に対して、`c` に `Y` と `β` を渡す写像 $h_\beta$ は、演算を保ちます。

```lean
def TFc.hom {Y : Type} (β : ExprAlg Y) (c : TFc) : Y := c.1 Y β

theorem hom_literal {Y : Type} (β : ExprAlg Y) (n : Int) :
    TFc.hom β (TFc.literal n) = β.literal n := by
  rfl

theorem hom_add {Y : Type} (β : ExprAlg Y) (c d : TFc) :
    TFc.hom β (TFc.add c d) = β.add (TFc.hom β c) (TFc.hom β d) := by
  rfl
```

演算を保つ写像 `TFc → Y` は、$h_\beta$ ただ一つです。`TFc` の値が帰納的に作られていることを使って、帰納法で示します。

```lean
theorem hom_unique {Y : Type} (β : ExprAlg Y) (g : TFc → Y)
    (gl : ∀ n, g (TFc.literal n) = β.literal n)
    (ga : ∀ c d, g (TFc.add c d) = β.add (g c) (g d)) :
    ∀ c, g c = TFc.hom β c := by
  intro ⟨c, hc⟩
  induction hc with
  | literal n => exact gl n
  | add hc hd ihc ihd => exact (ga ⟨_, hc⟩ ⟨_, hd⟩).trans (by rw [ihc, ihd]; rfl)
```

したがって `TFc` は始代数です。3章で見たとおり `Expr` も始代数なので、両者は同型になります。実際に、往復すると元に戻ります。

```lean
def toTFc : Expr → TFc
  | .literal n => TFc.literal n
  | .add a b => TFc.add (toTFc a) (toTFc b)

def fromTFc (c : TFc) : Expr := TFc.hom ⟨.literal, .add⟩ c

theorem from_to (e : Expr) : fromTFc (toTFc e) = e := by
  induction e with
  | literal n => rfl
  | add a b iha ihb => exact (congrArg (Expr.add · _) iha).trans (congrArg _ ihb)

theorem to_from (c : TFc) : toTFc (fromTFc c) = c := by
  obtain ⟨c, hc⟩ := c
  induction hc with
  | literal n => rfl
  | add hc hd ihc ihd =>
    show TFc.add (toTFc (fromTFc ⟨_, hc⟩)) (toTFc (fromTFc ⟨_, hd⟩)) = _
    rw [ihc, ihd]; rfl
```

ここでの Final の値は、帰納的に作られたものに限っています。`Church` 型のすべての値がこの範囲に入るかどうかは、この証明では扱っていません。

# おわりに

Tagless Final の「Final」は、圏論の終対象を指して付けられた名前ではありませんでした。呼び名は論文の外で広まったもので、著者は「歴史的な偶然」と書いています。Initial と対になるラベルです。

数学的には、Initial 側の自由モナドは実際に始代数でした。Final 側も始代数と同型になることは、原典に書かれています。高階の言語でどうなるかは、今回は追えていません。

AI の答えは、最初は誤りで、訂正後も著者の発言を作っていました。Tagless の説明では、正しかった内容を指摘に押されて引っ込めてもいます。とはいえ、問答の相手としては役に立ちました。Adámek の定理の証明や自由モナドの構成は、AI に問い返しながら思い出したものです。AI が肯定しても訂正しても、そのまま受け取らずに原典と証明で確かめる、というのが今回の教訓でした。

# 参考文献

- J. Carette, O. Kiselyov, C. Shan, "Finally Tagless, Partially Evaluated: Tagless Staged Interpreters for Simpler Typed Languages", *Journal of Functional Programming* 19(5):509–543, 2009.
- O. Kiselyov, "Typed Tagless Final Interpreters", https://okmij.org/ftp/tagless-final/index.html
- O. Kiselyov, "Boehm-Berarducci encoding", https://okmij.org/ftp/tagless-final/course/Boehm-Berarducci.html
- O. Kiselyov, "Algebras", https://okmij.org/ftp/tagless-final/Algebra.html
- C. Böhm, A. Berarducci, "Automatic Synthesis of Typed Lambda-Programs on Term Algebras", *Theoretical Computer Science* 39:135–154, 1985.
- J. Adámek, "Free algebras and automata realizations in the language of categories", *Commentationes Mathematicae Universitatis Carolinae* 15(4), 1974.
