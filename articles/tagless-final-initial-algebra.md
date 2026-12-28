---
title: "Tagless Final の由来を圏論と Lean 4 で検証してみた"
emoji: "🏁"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["lean4", "圏論", "関数型プログラミング", "taglessfinal", "ai"]
published: false
publication_name: "nextbeat"
---

# はじめに

友人から副作用をドメインから分離する方法として Tagless Final を勧められました。Tagless Final は DSL の書き方の一つですが、やたらカッコいい名前をしています。Tagless Final がどのような手法でなぜ有益なのか調べると同時に、その名前の由来について雑に AI に聞いてみたところ、興味深い返答をしてきました（回答の一部を抜粋、強調は筆者）。

> 2\. なぜ「Final（ファイナル）」なのか？
>
>プログラミング言語の解釈（エンコーディング）の設計手法には、大きく分けてInitial（初期）とFinal（最終）の2つがあります。
>
>• Initial（初期エンコーディング）:
>代数的なデータ型（ケースクラスや列挙型など）を使って、最初に「データ構造（構文木）」そのものを構築します。その後に、それを解釈する関数（インタプリタ）を別で実装します。
>
>• Final（最終エンコーディング）:
>データ構造を先に作らず、関数（代数）のインターフェース（インターフェースや型クラス）を先に定義します。値はそのインターフェースの「評価結果そのもの」として表現されます。**圏論という数学の概念における「最終対象（Terminal/Final object）」に由来しています。**

圏論を学んできた身としては、最後の一文で圏論の概念に関わりがあるのかと大変ワクワクしたのですが、深掘りして質問するとどうやらハルシネーションだったようです。

では、Tagless Final には数学的にどのような意味があるのでしょうか。この手法の元になったのは Carette・Kiselyov・Shan の論文 "Finally Tagless, Partially Evaluated"[^carette] です。論文[^carette]では、抽象構文木を用いた Initial な方法との対比で、Final と呼んでいるようです（1.3節）。

> We call this approach final (in contrast to initial), because we represent each object term not by its abstract syntax but by its denotation in a semantic algebra.

また、著者の一人の Oleg Kiselyov 氏が、自身のサイトの [Tagless-Final Style](https://okmij.org/ftp/tagless-final/index.html)[^tagless] のページで解説を公開しています。これによると、Final な方法と Initial な方法は、同じ始代数（initial algebra）を別の形で表したものです。

> In the case of a first-order DSL, which can be described by an algebraic signature, both final and initial representations are initial algebras, and hence isomorphic.

本記事では、Tagless Final について簡単に説明した上で、単純な言語を例に、Initial な方法と Final な方法が、どちらも同じ始代数を表していることを確かめます。圏論の基本的な知識がある方を対象とし、圏・関手・自然変換・（余）極限・モナドは説明を省いています。コード例は Lean 4 で書いていて、いくつかの主張には証明もつけました。

# Tagless Final とは

## 整数と足し算だけの言語

整数リテラルと足し算だけからなる小さな言語を考えます。`1 + (2 + 3)` のような式が書けて、それを「計算する」「文字列にする」など、いくつかの方法で解釈したいとします。

## 抽象構文木を作ってから解釈する（Initial）

Initial な方法では、抽象構文木をデータ型として定義します。

```lean
inductive Expr where
  | literal : Int → Expr
  | add : Expr → Expr → Expr
```

`literal` は整数リテラル、`add` は足し算です。たとえば `.add (.literal 1) (.literal 2)` が `1 + 2` です。

解釈は、抽象構文木を再帰的に畳み込む関数として書きます。「整数をどう解釈するか」と「足し算をどう解釈するか」の組を、解釈（インタプリタ）としてまとめておきます。

```lean
structure ExprAlg (Y : Type) where
  literal : Int → Y
  add : Y → Y → Y

def fold {Y : Type} (alg : ExprAlg Y) : Expr → Y
  | .literal n => alg.literal n
  | .add a b => alg.add (fold alg a) (fold alg b)

def evalAlg : ExprAlg Int    := ⟨id, (· + ·)⟩
def showAlg : ExprAlg String := ⟨toString, fun a b => s!"({a} + {b})"⟩

def e1 : Expr := .add (.literal 1) (.add (.literal 2) (.literal 3))

#eval fold evalAlg e1  -- 6
#eval fold showAlg e1  -- "(1 + (2 + 3))"
```

抽象構文木というデータが先にあって、解釈は後から渡します。これが **Initial** な方法です。

## 解釈を受け取る関数として書く（Final）

Tagless Final では抽象構文木を作らず、式を「解釈を受け取って、その解釈での結果を返す関数」として直接書きます。

```lean
def f1 {Y : Type} (alg : ExprAlg Y) : Y :=
  alg.add (alg.literal 1) (alg.add (alg.literal 2) (alg.literal 3))

#eval f1 evalAlg  -- 6
#eval f1 showAlg  -- "(1 + (2 + 3))"
```

同じ `1 + (2 + 3)` ですが、`f1` は `Expr` の木を作りません。渡された解釈 `alg` を使って、その場で値を組み立てるだけです。こちらが **Final** な方法です。

## 何がうれしいのか

どちらの方法でも解釈は後から足せて、新しい `ExprAlg` の値を作るだけです。ここでの `Y` を型構成子 `F[_]` とすると、Scala や Haskell でよく見る形になります。`F` に `IO` を渡せば本番用、`Id` や `State` を渡せばテスト用、という使い方もこの延長にあります。

違いが生じるのは構文を足すときです。Initial な方法で引き算を足すには、`Expr` と `fold` を書き換えて、既存の解釈すべてに引き算の扱いを足す必要があります。Final な方法なら、引き算を持つ別の `structure` を用意すれば、既存の式やコードには手を入れずに済みます。

## 補足：Tagless の意味

ちなみに Tagless とは、その式がどんな型の値（整数か真偽値かなど）に評価されるのかを、実行時のタグで区別する必要がない、くらいの意味です。Tagless Final の書き方では、GADT や依存型といった高度な型システムの機能を使わずに、コンパイル時に型検査で区別できます。

上の例には整数しか出てこないので、型を区別する必要がありません。ところが、整数と真偽値を持つ言語を Initial な方法で書こうとすると、事情が変わります。GADT や依存型を使わずに抽象構文木を一つのデータ型にまとめると、評価結果に「整数か、真偽値か」のタグを付けて返すしかありません。

```lean
inductive ExprWithBool where
  | intLiteral : Int → ExprWithBool
  | boolLiteral : Bool → ExprWithBool
  | add : ExprWithBool → ExprWithBool → ExprWithBool
  | ifThenElse : ExprWithBool → ExprWithBool → ExprWithBool → ExprWithBool

-- 評価結果は「整数」か「真偽値」かのタグ付きの値
inductive Value where
  | int : Int → Value
  | bool : Bool → Value
  deriving Repr

-- タグが合わなければ none
def evalTagged : ExprWithBool → Option Value
  | .intLiteral n => some (.int n)
  | .boolLiteral b => some (.bool b)
  | .add a b => do
    match ← evalTagged a, ← evalTagged b with
    | .int x, .int y => some (.int (x + y))
    | _, _ => none
  | .ifThenElse c t e => do
    match ← evalTagged c with
    | .bool true => evalTagged t
    | .bool false => evalTagged e
    | _ => none

#eval evalTagged (.add (.intLiteral 1) (.intLiteral 2))   -- some (Value.int 3)
#eval evalTagged (.add (.intLiteral 1) (.boolLiteral true)) -- none
```

Final な方法なら、解釈の型を `Y : Type → Type` に広げて、整数の式は `Y Int`、真偽値の式は `Y Bool` のように、対象言語の型をそのまま解釈の型に反映できます。そのためタグを持ち出さずに済みます。

# Initial な方法について

Initial な方法の抽象構文木が、全体として始代数をなすことを、まず確かめましょう。

## $L$代数と始代数

圏 $\mathcal{C}$ 上の関手 $L : \mathcal{C} \to \mathcal{C}$ に対し、対象 $Y$ と射 $\beta : LY \to Y$ の組 $(Y, \beta)$ を **$L$代数** と呼びます。$L$代数の射 $h : (Y, \beta) \to (Z, \gamma)$ は、$h \circ \beta = \gamma \circ Lh$ を満たす射 $h : Y \to Z$ です。$L$代数の圏 $\mathbf{Alg}(L)$ の始対象を **始代数** と呼びます。

例題の言語では、集合の圏 $\mathbf{Set}$ 上で

$$
LX = \mathbb{Z} + X \times X
$$

とします。余積の普遍性から、射 $LY \to Y$ は「$\mathbb{Z} \to Y$ と $Y \times Y \to Y$ の組」と同じです。後者をカリー化すれば `Y → Y → Y` なので、Lean の `ExprAlg Y` は $L$代数そのものです。そして `Expr` は $L$ の始代数で、任意の $L$代数への唯一の射が `fold` です。

## 始代数の存在と Adámek の定理

始代数はいつでも存在するわけではありません。始代数が存在するための十分条件の一つに、Adámek の定理[^adamek]があります。

:::message
**Adámek の定理**　圏 $\mathcal{C}$ が始対象 $0$ と $\omega$-余極限を持ち、関手 $L$ が $\omega$-余極限を保つとする。このとき、鎖

$$
D : 0 \xrightarrow{\;!\;} L0 \xrightarrow{\;L!\;} L^2 0 \xrightarrow{\;L^2 !\;} \cdots
$$

の余極限 $A = \operatorname{colim} D$ は $L$ の始代数になる。

ここで $\omega$-余極限とは、$X_0 \to X_1 \to X_2 \to \cdots$ という可算の鎖の余極限のことである。
:::

:::details 証明の概略
$L$ は $\omega$-余極限を保つので、$LA \cong \operatorname{colim} LD$ です。$LD$ は $L0 \to L^2 0 \to \cdots$ で、これは $D$ から先頭の $0$ を除いたものです。先頭の1項を除いても余極限は変わらないので、$\operatorname{colim} LD \cong \operatorname{colim} D = A$ となり、同型 $\alpha : LA \cong A$ が得られます。

任意の $L$代数 $(Y, \beta)$ に対しては、$f_0 = \,! : 0 \to Y$、$f_{n+1} = \beta \circ L f_n$ とおくと、$D$ からの余錐になります。余極限の普遍性から $f : A \to Y$ が一つに決まります。これが $L$代数の射であることと一意性も、同じく普遍性から従います。
:::

多項式関手 $LX = \mathbb{Z} + X \times X$ は $\omega$-余極限を保つので、この定理が使えます。$L^n 0$ は深さ $n$ 未満の抽象構文木の全体（リテラルだけの木を深さ 0 と数えます）で、その和集合が有限の深さの抽象構文木全体、つまり `Expr` です。

## 自由モナドの構成

Initial な方法の例に、自由モナド（Free モナド）があります。命令を抽象構文木として組み立ててから、あとでインタプリタで解釈する方法です。この抽象構文木全体も、変数の集合ごとに始代数として作れることを見ていきます。

関手 $T$ と対象 $X$ に対し、関手 $H_X(Y) = X + TY$ を考えます。$T$ が $\omega$-余極限を保てば $H_X$ も保つので、Adámek の定理から始代数が存在します。それを $FX$ と書くと、Adámek の定理の証明で見たとおり、構造射は同型なので

$$
FX \cong X + T(FX)
$$

となります。左の入射 $X \to FX$ がモナドの単位 $\eta$ で、右の入射を $\mathrm{roll} : T(FX) \to FX$ と書きます。

モナドの積 $\mu : F(FX) \to FX$ は、始代数の普遍性から得られます。$FX$ は $[\mathrm{id}, \mathrm{roll}] : FX + T(FX) \to FX$ によって $H_{FX}$代数になるので、始代数 $F(FX)$ からそこへの唯一の射を $\mu$ とします。プログラムで言えば、葉に置かれた木を差し込んで平らにする操作（代入）です。

例題の $L$ について、Lean で具体的に書くとこうなります。`var` が葉（変数）です。

```lean
inductive Term (X : Type) where
  | var : X → Term X
  | literal : Int → Term X
  | add : Term X → Term X → Term X

def Term.bind {X Y : Type} : Term X → (X → Term Y) → Term Y
  | .var x, k => k x
  | .literal n, _ => .literal n
  | .add a b, k => .add (a.bind k) (b.bind k)

def Term.join {X : Type} (t : Term (Term X)) : Term X := t.bind id  -- μ
```

## Expr は「変数のない項」

変数の集合を空にした $F0$ は、変数を含まない抽象構文木の全体です。実際、`Term Empty` と `Expr` は同型です。

```lean
def toExpr : Term Empty → Expr
  | .var x => nomatch x
  | .literal n => .literal n
  | .add a b => .add (toExpr a) (toExpr b)

def ofExpr : Expr → Term Empty
  | .literal n => .literal n
  | .add a b => .add (ofExpr a) (ofExpr b)

theorem to_of (e : Expr) : toExpr (ofExpr e) = e := by
  induction e <;> simp [ofExpr, toExpr, *]

theorem of_to (t : Term Empty) : ofExpr (toExpr t) = t := by
  induction t with
  | var x => exact nomatch x
  | literal n => rfl
  | add a b iha ihb => simp [toExpr, ofExpr, iha, ihb]
```

Initial な方法の抽象構文木は、全体として始代数をなしていました。自由モナドも、変数の集合 $X$ ごとに始代数をとったものです。

# Final な方法について

## Böhm-Berarducci エンコーディング

Final な方法では、式 `f1` の型は「どんな `Y` とどんな `ExprAlg Y` を渡されても `Y` を返す」でした。この型そのものに名前をつけます。

```lean
def Church : Type 1 := (Y : Type) → ExprAlg Y → Y
```

数式で書けば $\forall Y.\, ((LY \to Y) \to Y)$ です。自然数のチャーチ数 $\forall Y.\,((Y \to Y) \to Y \to Y)$ を一般の関手に広げたもので、型付きラムダ計算の文脈では **Böhm-Berarducci エンコーディング**[^bohm] と呼ばれます。Kiselyov 氏も、[Boehm-Berarducci Encoding](https://okmij.org/ftp/tagless-final/course/Boehm-Berarducci.html)[^bb-page] のページで、通常の代数的データ型については Tagless Final の表現は Böhm-Berarducci エンコーディングの一種であると述べています。

> Thus, for ordinary algebraic data types, the tagless-final representation is a form of the Boehm-Berarducci encoding …

## Final な方法の関数も全体として始代数をなす

`Church` の上に、`literal` と `add` を定義します。

```lean
def Church.literal (n : Int) : Church := fun _ β => β.literal n
def Church.add (c d : Church) : Church := fun Y β => β.add (c Y β) (d Y β)
```

Final な方法で書いた `f1` は、渡された解釈の演算を組み合わせて値を作るだけで、解釈の型 `Y` の中身には触れません。この性質を式で書いた次の条件で、`Church` の値を絞ります。`Church` の値 $c$ に、型 $Y$ と $L$代数の構造 $\beta$ を渡した結果を $c_Y(\beta)$（Lean では `c Y β`）と書きます。どんな $L$代数の射 $h : (Y, \beta) \to (Z, \gamma)$ に対しても、$h(c_Y(\beta)) = c_Z(\gamma)$ が成り立つことです。この条件を自然性と呼び、自然性を満たす値の集まりを `NChurch` とします。

```lean
def IsNatural (c : Church) : Prop :=
  ∀ {Y Z : Type} (β : ExprAlg Y) (γ : ExprAlg Z) (h : Y → Z),
    (∀ n, h (β.literal n) = γ.literal n) →
    (∀ a b, h (β.add a b) = γ.add (h a) (h b)) →
    h (c Y β) = c Z γ

def NChurch : Type 1 := { c : Church // IsNatural c }
```

`literal` と `add` は自然性を保つので、`NChurch` も $L$代数になります。Lean では、`Church` がすべての型 `Y` にわたる関数なので、`NChurch` は1つ上の階層の型（`Type 1`）になります。そのため `ExprAlg NChurch` とは書けず、演算を個別に定義しています。

```lean
def NChurch.literal (n : Int) : NChurch :=
  ⟨Church.literal n, fun _ _ _ hl _ => hl n⟩

def NChurch.add (c d : NChurch) : NChurch :=
  ⟨Church.add c.1 d.1, fun β γ h hl ha => by
    show h (β.add _ _) = γ.add _ _
    rw [ha, c.2 β γ h hl ha, d.2 β γ h hl ha]⟩
```

`Expr` と `NChurch` の間に、写像を作ります。`toN` は、`Expr` の式を「代数を受け取ったら `fold` する関数」に変えます。`fold` は $L$代数の射と可換なので（`fold_hom`）、`toN e` は自然性を満たします。逆向きの `fromN` は、抽象構文木を作る代数を渡して `Expr` に戻します。

```lean
def exprAlg : ExprAlg Expr := ⟨.literal, .add⟩

theorem fold_hom {Y Z : Type} (β : ExprAlg Y) (γ : ExprAlg Z) (h : Y → Z)
    (hl : ∀ n, h (β.literal n) = γ.literal n)
    (ha : ∀ a b, h (β.add a b) = γ.add (h a) (h b)) (e : Expr) :
    h (fold β e) = fold γ e := by
  induction e with
  | literal n => exact hl n
  | add a b iha ihb => simp [fold, ha, iha, ihb]

def toN (e : Expr) : NChurch :=
  ⟨fun _ β => fold β e, fun β γ h hl ha => fold_hom β γ h hl ha e⟩

def fromN (c : NChurch) : Expr := c.1 Expr exprAlg
```

`toN` は演算を保ちます。

```lean
theorem toN_literal (n : Int) : toN (.literal n) = NChurch.literal n := rfl

theorem toN_add (a b : Expr) : toN (.add a b) = NChurch.add (toN a) (toN b) := rfl
```

行って戻ると、元に戻ります。`fromN_toN` は `Expr` についての帰納法で示します。`toN_fromN` は、`c` の自然性を射 `fold β` に使うだけです。

```lean
theorem fromN_toN (e : Expr) : fromN (toN e) = e := by
  induction e with
  | literal n => rfl
  | add a b iha ihb => rw [toN_add]; exact (congrArg (Expr.add · _) iha).trans (congrArg _ ihb)

theorem toN_fromN (c : NChurch) : toN (fromN c) = c := by
  obtain ⟨c, hc⟩ := c
  apply Subtype.ext
  funext Y β
  exact hc exprAlg β (fold β) (fun _ => rfl) (fun _ _ => rfl)
```

したがって `NChurch` は $L$代数として `Expr` と同型で、前章で見たとおり `Expr` は始代数なので、`NChurch` も始代数です。

`fold_hom` と `toN_fromN` を合わせると、`Church` の値が `Expr` のどれかの式に対応することと、自然性を満たすことは同値です。自然性は、`Expr` の式に対応する値を特徴付ける条件になっています。

# おわりに

AI は、Tagless Final の「Final」を圏論の終対象に由来すると答えました。論文[^carette]によれば、Final は Initial との対比で付けられた名前です。数学的にも、Final な方法の関数は、全体として Initial な方法の抽象構文木と同じ始代数をなしていて、終対象は出てきませんでした。

Initial な方法の抽象構文木が全体として始代数をなすことは、Adámek の定理から分かります。Final な方法の関数は、自然性を課すと、全体として抽象構文木と同型な始代数をなします。

当たり前ですが、専門的な内容になるほど AI が正しい回答をしているのか判断することが難しくなります。何度も問い直したり、情報源を出させたり、証明を書かせたりするようにしましょう。

[^carette]: J. Carette, O. Kiselyov, C. Shan, "Finally Tagless, Partially Evaluated: Tagless Staged Interpreters for Simpler Typed Languages", *Journal of Functional Programming* 19(5):509–543, 2009.
[^tagless]: O. Kiselyov, "Tagless-Final Style", https://okmij.org/ftp/tagless-final/index.html
[^bb-page]: O. Kiselyov, "Boehm-Berarducci Encoding", https://okmij.org/ftp/tagless-final/course/Boehm-Berarducci.html
[^bohm]: C. Böhm, A. Berarducci, "Automatic Synthesis of Typed Lambda-Programs on Term Algebras", *Theoretical Computer Science* 39:135–154, 1985.
[^adamek]: J. Adámek, "Free algebras and automata realizations in the language of categories", *Commentationes Mathematicae Universitatis Carolinae* 15(4), 1974.
