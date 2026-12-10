---
title: C++26 静的リフレクション
author: onihusube
date: 2026/12/30
geometry:
  width: 188mm
  height: 263mm
#coverimage: cover.jpg
#backcoverimage: backcover.jpg
titlecolor:
  color1:
    r: 0.7882
    g: 0.6745
    b: 0.9092
    c: 0.25
    m: 0.3
    y: 0.0
    k: 0.0
  color2:
    r: 0.6
    g: 0.0
    b: 0.6
    c: 0.3
    m: 0.95
    y: 0.0
    k: 0.0
okuduke:
  revision: 初版
  printing: ねこのしっぽ
---
\clearpage

# はじめに

## リフレクションとは

リフレクションとは、プログラムがその実行時に自分自身についての情報を取得して、それを基に動作することができる機能の事です。特に、自分自身のソースコードやその意味解析後（AST）の情報を読み取り、それを基にソースコードやプログラム要素そのものをプログラミングすることができるようになります。

リフレクションは、動的なコード生成、メタプログラミングをサポートする強力な機能です。

現代のC++（C++23まで）ではテンプレートメタプログラミングがその基礎を強力に支えており、通常なら言語サポートを必要とするような機能をライブラリレベルで実装することができるなど、その威力の程はご存じだと思われます。

しかし、テンプレートメタプログラミングにはそれゆえの限界があります

- コンパイル負荷が高い
- 型指向である事
- 言語構造へのクエリ手段が不足している
- アノテーション機能の欠如
- メタデータの取り扱い手段の困難

など。

テンプレートメタプログラミングはテンプレートという本来別の機能のために偶然生じた仕様や実装の抜け穴を利用しているもので、どこかでその壁にぶつかることになります。テンプレートメタプログラミングの文脈内でそれを超えようとすることには、テンプレート機能及び周辺言語機能の複雑化や実装可能性などいくつもの困難があります。

リフレクション機能はその困難を超えるためのもので、メタプログラミングや動的コード生成のための専用の機能です。テンプレートメタプログラミングによる限界を克服し、現代C++のコード内で更に強力なメタプログラミングを可能にします。

## 静的リフレクション

C++26で導入されるリフレクション機能は静的リフレクション機能であり、リフレクションを利活用できるのはコンパイル時になります。対して、JavaやC#などが備えているリフレクション機能は動的リフレクションで、実行時にもリフレクションを利用できます。

動的なリフレクションにおいては、実行時にソースコードやそのASTについての情報を残しておく必要があります。JavaやC#のような中間言語にコンパイルされる言語やJavascriptのようなスクリプト言語においてはその性質上容易に達成できるため、動的リフレクションとしてリフレクション機能を自然に利用することができました。

機械語に直接コンパイルされる言語、特にC++のようにゼロオーバーヘッドを原則とする言語ではそのようなコストは通常受け入れられないため、動的リフレクション機能は利用できないか、外部のコードジェネレーターのようなものを頼ることになります。

一方で、C/C++の場合はマクロやテンプレートといった機能を活用して、コンパイル時にメタプログラミングを行うことがある意味で一般的でした。プリプロセッサメタプログラミングやテンプレートメタプログラミングは黒魔術と揶揄されるほど複雑かつ難解であるものの、通常のプログラミングでは達成できないような事を実現することができました。

静的リフレクションはこの流れをくむもので、コンパイル時にコンパイラから取得できるソースコードとその解析情報を使用してメタプログラミング・コード生成を行うものです。動的リフレクションと完全に同等なことが可能なわけではありませんが、静的リフレクションの実現性や実力についてはプリプロセッサメタプログラミングおよびテンプレートメタプログラミングの実績が証明になっています。

C++26で導入されるのは主にコンパイル時に自身について問い合わせるための機能と、それを用いてソースコードを生成する最小の機能です。C++のリフレクション機能はこれで完成というわけではなく、これを核として発展させていくための最初の一歩となるものです。

これはC++26 Contractsと同様に、最小の機能セットから導入することで言語機能として採用するためにかかる負荷（委員会における議論やレビューのコスト）を抑えることで必要な機能を素早く導入するとともに、段階的に進化させていくことを目指すものです。

## 本書独自の訳語について

C++26 静的リフレクションにおいては、リフレクション（reflection、reflect）という言葉が複数の意味を持って使用されています。直訳するとリフレクション（機能そのもの）、リフレクション演算子（`^^`）、リフレクト式（`^^int`）、リフレクション（`std::meta::info`型の値）などになりますが、日本語においては非常に曖昧になります。

そこで、大きく3種類のリフレクションという言葉の用法について区別するために、本書では独自に訳語を定義して使用しています。

1. 機能としてのリフレクション: （静的）リフレクション機能
2. 操作としてのリフレクション: 掬映（きくえい）、掬映演算子、掬映式
3. 値としてのリフレクション: 映象（えいしょう）、`int`の映象、映象の値

「掬映」の着想は、唐の詩人・于良史（うりょうし）の五言律詩『春山夜月（しゅんざんやげつ）』の一節からです。「掬水月在手　弄花香満衣」という承句で、「水を掬すれば月手に在り、花を弄すれば香衣に満つ」と読みます。[^1]

水をすくうと、手のひらの水に月が映ります。月は空にあるまま、その姿が手元にもある。`^^int`によって`int`という型を表す値が手元に得られる様子は、この情景とマッチしています。そこで、詩の「掬」と、鏡に姿が映ることを表す「鏡映」の「映」を合わせて、この操作を「掬映」と名づけました。その操作で手元に得られる値には、対象の姿を映しそれを象（かたど）るという意味を込めて、「映象」と名づけています。

C++26 静的リフレクション機能にはもう一つスプライス（splice）という重要な機能があります。これはリフレクションの値（映象）が表現しているものをソースコードの特定位置で使用するものです。例えば、`constexpr auto r = ^^int;`に対して`using T = [:r:];`の`[:r:]`は`int`型を示します。

こちらはそのままカタカナ語としてスプライスとしても曖昧さなどの問題はないのですが、本書ではスプライスという言葉に象嵌（ぞうがん）という訳語を当てています。

こちらにあえて訳語を当てているのは、地の一部に別の素材をぴたりとはめ込む工芸の象嵌が、スプライス式の有様と非常にマッチしているためです。`using T = [:r:];`の場合、`using`宣言の左辺に`r`が表現する`int`という型がぴたりと収まります。象嵌という言葉は、これ以上ないほどにこの動作を表現できていると思います。

また、掬映・映象・象嵌と並べると「映」と「象」の字が一字ずつ次の語に受け渡されるのも、これらの3つの概念の関係性に合っており、この訳を気に入っている理由です。

本書以外では現時点で使用されていない用語なので慣れるまでは戸惑うかもしれませんが、慣れると違和感が無くなるのではないかと思います。

[^1]: 水を掬すれば月手に在り、花を弄すれば香衣に満つ | 妙心寺（https://www.myoshinji.or.jp/tokyo-zen-center/howa/h30_4）より引用

## 注意など

本書はC++26をベースとして記述されています。そのため、C++23までに導入されている機能については特に導入バージョンについて触れず、既知のものとして詳しい解説なども行いません。

文中では基本的に`std::`を省略していませんが、文脈上明らかな場合などに一部で`std::`を省略することがあります。また、通常の関数の表記（`func()`）に対してメンバ関数の表記（`.member_func()`）は先頭に`.`を付加して区別します。

## サンプルコードのお約束

- ヘッダのインクルード/インポートは基本的に省略し、サンプルコードの最初で`import std;`しているものとします。
- 主題と関係ないところを`...`で省略していることがあります。
- 行の末尾コメントで`ok/ng`と表示することで、それがコンパイル可能かどうかを示しています。`// ok`はコンパイルが通り未定義動作がないこと、`// ng`はコンパイルエラーとなることをそれぞれ表しています。

コードブロック中で標準出力を行っている時、直後のブロックでその出力例を示していることがあります。例えば次のようになっています

```cpp
int main() {
  std::cout << "hello world!";
}
```
```{style=planetext}
hello world!
```

　

標準ライブラリ中での宣言を例示する際、コードブロックの見た目を分けて表示しています（上と左の線が二重線 + 角丸）。例えば次のようになっています

```{style=cppstddecl}
// std::vectorの宣言例
namespace std {
  template<class T, class Allocator = allocator<T>>
  class vector;
}
```

\clearpage

# `^^`

リフレクションの出発点はまずソースコードについての情報をクエリすることにあります。C++26 静的リフレクション機能ではそのために、ソースコードの構成要素をプログラムコードから扱うことのできる中間形式としての値に持ち上げて、ソースコード情報のクエリはこの値に対して統一的に専用のメタ関数（後述）によって行います。

このソースコードの構成要素を表現する値を取得する操作は、`^^`演算子によって行います。

```cpp
constexpr auto refl = ^^int;
```

`^^`演算子は単項演算子であり、対象のソースコード構成要素の前に指定します。`^^`がそのオペランドに対して作用することで、そのソースコード構成要素（エンティティ）を表現するものを値として取得します。このように取得した値は、定数式内ではあるものの通常のC++コードから通常の値とほぼ同じように扱うことができます。

リフレクション演算子の結果は対象のエンティティを表現する値を返します。これはリフレクションの対象に関わらず`std::meta::info`という単一の型を持ちます。先ほどの例の`refl`は`int`型を表現する値です。

既に3つのものをリフレクションと呼んでおり紛らわしいのでここで区別のためにも訳語を導入しておきます。

まず、`^^`の事を本書では**掬映（きくえい）**（掬映演算子、掬映操作、掬映）と呼びます。そして、掬映操作によって得られるものの事を**映象（えいしょう）**（`int`の映象、映象の型、映象値）と呼びます。この言葉の選択についての解説は一章を参照してください。

`^^`の演算子としての優先順位は上から3番目で右結合です。C++26での制限として、`^^`のオペランドには一般の式を置くことができず、置けるのは何らかの名前に限定されています。

```cpp
int a = 0;

^^::;                   // グローバル名前空間を指定
^^std::filesystem;      // ネストした名前空間を指定
^^std::template vector; // std::vector（テンプレート）を指定
^^int;                  // 型名を指定
^^a;                    // 変数名を指定
```

なお、掬映演算子のオペランドをかっこで囲むことはできません。

```cpp
^^(int);        // ng
^^(std)::list;  // ng
^^(a == b);     // ng
(^^int);        // ok
```

掬映演算子のオペランドは評価されないオペランド（unevaluated operand）であるため、その式は評価されません。これにより、変数名などを指定する掬映操作においてその値ではなくその名前が示す直接のものの映象が取得されます。

```cpp
void f();
int a = 0;
constexpr int N = 1;

^^a;  // a（id式）の評価結果である0ではなく、aそのものの掬映
^^f;  // f（id式）の評価結果である関数ポインタではなく、fそのものの掬映
^^N;  // 同上
```

名前を指定する式は規格ではid式（id-expression）という式であり、その式の評価結果は変数名や構造化束縛ならそれが示す値になり、関数名なら関数ポインタの値になります。しかし、掬映演算子のオペランドは評価されないため、掬映操作はその値の映象ではなく名前が示すエンティティそのものの映象を取得します。

なお、値の映象は`std::meta::reflect_constant()`や`std::meta::reflect_object()`などのメタ関数（後述）を使用することで取得することができます。

その他のタイプの式については構文規則の制限により`^^`のオペランドとしてパースされないことや掬映が禁止されていることなどによって、C++26では指定することができません。

## 掬映式の文法について

掬映式（`^^...`）は文法では`reflect-expression`として定義され、`reflect-expression`は`unary-expression`のうちの一つとして既存文法に追加されます。

これにより、`^^`演算子の優先順位は上から3番目で、前置インクリメント演算子や他の単項演算子（`+`や`*`など）と同じです。C++26時点においては優先度3以上の演算子は次のものです

1. nested-name-specifier
    - スコープ解決演算子: `::`
2. postfix-expression
    - 後置インクリメント・デクリメント演算子: `a++`, `a--`
    - 関数スタイルキャスト: `int()`
    - 関数呼び出し演算子: `f()`
    - 添え字演算子: `a[]`
    - メンバアクセス演算子: `o.m`、`p->m`
3. unary-expression
    - 前置インクリメント・デクリメント演算子: `++a`, `--a`
    - 単項プラス/マイナス演算子: `+a`、`-a`
    - 論理NOT/ビットNOT演算子: `!b`、`~b`
    - Cスタイルキャスト: `(int)a`
    - 間接参照演算子: `*p`
    - アドレス演算子: `&a`
    - リフレクション演算子: `^^a`
    - `sizeof`
    - `co_await`
    - `new`、`new[]`
    - `delete`、`delete[]`

これ以外の演算子は`^^`よりも優先度が低いため、`^^`の後にくる場合は`^^`の方が先に結合します。また、結合は右結合（右から左）であり、優先順位3のもの同士の間ではより右側にあるものが先に結合します。

そして、`reflect-expression`が受理する文法がかなり制限されていることで、優先順位2と3の演算子による式が`^^`の後に続くような記述は禁止されます。

```
reflect-expression:
  ^^ ::
  ^^ reflection-name
  ^^ type-id
  ^^ id-expression
```

この4つの形式のオペランドがそれぞれ何を表すのかは後述しますが、一般の式は含まれずほぼ何らかの名前を指定することしかできません。

この結果、C++26時点の掬映演算子は一般の式に対して直接作用できないようになっています。上記の演算子の中で実際に優先順位が有効なのはスコープ解決演算子のみです。

```cpp
^^S::I;      // ok、オペランドはS::I
^^std::list; // ok、オペランドはstd::list
^^a++;       // ng、^^aに続く++としてパースされる
^^p->m;      // ng、^^pに続く->mとしてパースされる
^^f();       // fが型名（関数名ではない）ならok
^^!a;        // ng、受理する文法がない
^^a == b;    // (^^a) == bとしてパースされる（bが映象ならok）
^^^^a;       // ng、受理する文法がない
```

前述のように`^^`のオペランドを直接かっこでくくることはできません。

このように、掬映演算子の結合と優先順位はそのほかの演算子におけるそれとは少し異なる挙動を取ります。これは式の掬映を防止するための規則であり、C++26時点では式の掬映に関する仕様を確定させないための措置です（それが何を表しどういう意味を持つべきかはC++29以降の検討事項）。

掬映式（`reflect-expression`）のパースに関しては最長一致であり、`reflect-expression`を構成しうる可能な限り長い文字列をパースします。

```cpp
^^int() const noexcept; // ok、オペランドは関数型（noexceptまで含める）
^^int && true;          // ng、(^^int&&)に続くtrueとしてパースされる
^^int & true;           // ng、(^^int&)に続くtrueとしてパースされる
^^int &&&& true;        // ng、int&&&&は有効な型ではない
```

また、掬映式のオペランドがテンプレートである時にそれに続いて`<`が出現する場合、その掬映式はテンプレートの特殊化の掬映となる必要があり、そうならない場合はエラーになります。

```cpp
// テンプレート
template<bool>
struct X {};

// 比較演算子を用意する
consteval bool operator<(std::meta::info, X<false>) { return false; }

consteval void g(X<false> xv) {
  ^^X < xv;       // ng、テンプレートをオペランドとする^^の後に<が現われる
  (^^X) < xv;     // ok、^^Xとxvの<比較
  ^^X<true>;      // ok、テンプレート特殊化X<true>の掬映
  ^^X<true> < xv; // ok、^^X<true>とxvの<比較
}
```

これは、C++の構文規則においてテンプレート名に続く`<`を特別扱いしている事との整合性を取り、パースが曖昧にならないようにするための制限です。

次からは、`reflect-expression`の4つの文法それぞれが受理する構文形式毎に、何が掬映されるのかを見ていきます。

## `^^ ::`の形式

この形式の掬映式はグローバル名前空間を表す映象を取得します。

```cpp
constexpr auto r = ^^::;
```

この形式に合致するものはこのほかにありません。

## `^^ reflection-name`の形式

この形式の掬映式は名前空間やクラスにネストした名前に対する映象を取得します。

`reflection-name`は次のような文法として定義されています

```
reflection-name:
  nested-name-specifier(opt) identifier
  nested-name-specifier `template` identifier
```

`nested-name-specifier`は`::`によってネストしてアクセスされる名前を表し、`identifier`はいわゆる識別子名で変数名やクラス名のような名前を表します。

1つ目の規則において`nested-name-specifier(opt)`（省略可能）となっていることで名前単体（グローバル名前空間指定を省略する場合など）をオペランドとする`^^`もマッチしますが、それは他の形式にもマッチするため、どの形式が採用されるかは構文規則だけでは決まらず名前が表すものによって決定されます。

したがって、`^^a`のような掬映式の効果を決定するためにはまず名前探索を必要とし、その名前探索が何を見つけるかによってその種類ごとに結果が決定されます。文法形式のマッチ自体もこの名前探索の結果によって決まります。

その名前探索において、`using`宣言によって導入されている名前が見つかった場合不適格（エラー）となります。ここでの`using`宣言は現在のスコープに別のスコープの名前を取り込む`using`の使用法のことで、`using namespace`やエイリアス宣言ではありません。

```cpp
using std::string;    // using宣言
using namespace std;  // usingディレクティブ
using I = int;        // エイリアス宣言
```

```cpp
namespace A {
  void f();
}
namespace B {
  using A::f;
}

struct S1 { 
  struct S {};
  void g();
};
struct S2 : S1 { 
  using S1::S;
};

consteval void example() {
  ^^B::f;   // ng、using宣言の掬映
  ^^S2::S;  // ng、using宣言の掬映
  ^^S2::g;  // ok、gはusing宣言によって導入されていない
}
```

また、`using enum`も`using`宣言の一種です。

```cpp
enum class E {
  e1,
  e2,
};

consteval void example() {
  using enum E;

  ^^e1;   // ng、using宣言の掬映
}
```

これにより、C言語のライブラリをC++のライブラリとしている標準ヘッダ（`<cstring>`や`<cstdint>`など）においては、どうやらほとんどの標準ライブラリ実装がCの宣言を`using`宣言によって`std`名前空間に取り込んでいる事によって、そのような宣言に対する掬映がエラーになります。

```cpp
^^std::int32_t; // ng、using宣言の掬映
^^std::memcpy;  // ng、using宣言の掬映
```

本書執筆時点では少なくともlibc++/libstdc++のどちらにおいてもエラーになります。

このような`using`宣言の問題がない場合に掬映式の結果がどうなるかは、そのオペランド（まずは`reflection-name`）の名前に対する名前探索結果で何が見つかるかによって変化します。

### 名前空間エイリアス

名前探索によって名前空間エイリアスが見つかった場合、掬映式の結果はその名前空間エイリアスを表現する映象です。

```cpp
namespace Alias = std;

namespace A {
  namespace C = std::chrono;
}

consteval void example() {
  // どちらも名前空間エイリアスを表現する映象を得る
  auto r1 = ^^Alias;
  auto r2 = ^^A::C;
}
```

エイリアス先の名前空間ではなく、名前空間エイリアスそのものの映象であることに注意してください。

この時、名前に対して複数のエイリアス名が見つかる場合、そのエイリアスの宣言された親のスコープ（ターゲットスコープ）はすべて同一である必要があります。

```cpp
namespace A {
  namespace Alias = std; // ターゲットスコープはnamespace A
}

namespace B {
  namespace Alias = std; // ターゲットスコープはnamespace B
  using namespace A;
}

namespace C {
  namespace Alias = std; // ターゲットスコープはnamespace C
  namespace Alias = std; // ターゲットスコープはnamespace C
}

consteval void example() {
  auto r1 = ^^B::Alias; // ng、異なるスコープで定義された同名のエイリアスの掬映
  auto r2 = ^^C::Alias; // ok、ターゲットスコープは同一
}
```

### 名前空間

名前探索によって名前空間が見つかった場合、掬映式の結果はその名前空間を表現する映象です。

```cpp
namespace A::B::C {
}

consteval void example() {
  // どちらも名前空間を表現する映象を得る
  auto r1 = ^^std;
  auto r2 = ^^A::B::C;
}
```

### コンセプト

名前探索によってコンセプトが見つかった場合、掬映式の結果はそのコンセプトを表現する映象です。

```cpp
consteval void example() {
  // どちらもコンセプトを表現する映象を得る
  auto r1 = ^^std::integral;
  auto r2 = ^^std::ranges::range;
}
```

型を指定したコンセプト名はこの形式では受理できず（`identifier`で終わる必要があるため）別の形式（`^^ type-id`）で受理されますが、それは型名ではなく式であるため掬映式のオペランドとして不適格になります。

```cpp
consteval void example() {
  auto r = ^^std::integral<int>; // ng、式の掬映
}
```

### テンプレート

名前探索によってテンプレートが見つかった場合、掬映式の結果は次のようになります

1. 注入されたクラス名（`injected-class-name`）が見つかった場合
    1. `reflection-name`が`nested-name-specifier template identifier`の形式ならば、掬映式の結果はその注入されたクラス名が指定するクラステンプレートを表現する映象
    2. それ以外の場合、注入されたクラス名を型名として解釈した時に曖昧でなければ、掬映式の結果はその注入されたクラス名が指定するクラステンプレートの特殊化を表現する映象
2. オーバーロード集合が見つかった場合
    - そのオーバーロード集合には単一の関数テンプレート`F`の宣言のみが含まれている必要があり、その場合は掬映式の結果は`F`を表現する映象
3. クラステンプレート/変数テンプレート/エイリアステンプレートのいずれかが見つかった場合
    - 掬映式の結果はそのテンプレートを表現する映象

なお、名前探索によって部分的特殊化や明示的特殊化が見つかることはありません。

1の注入されたクラス名とは、クラステンプレートの定義内で使用できるテンプレートパラメータを省略したクラステンプレート名の事です。

```cpp
template<typename T>
struct B {};

template<typename T>
struct C : B<T> {};

struct D : C<int> {
  void example() {
    // 1-1 
    constexpr auto r1 = ^^C::template B; // ok、Bの映象
    // 1-2 
    constexpr auto r2 = ^^C::B;          // ok、B<int>の映象
  }
};
```

`D::example()`内では、`D`、`C`、`C::B`という名前が注入されたクラス名になります。

この例において`r1`が表現するのは特殊化前のクラステンプレートそのもので、`B<int>`ではありません。一方で、`r2`が表現するのは特殊化されたクラス`B<int>`であり、これはテンプレートの映象ではありません。

2のオーバーロード集合の掬映は、オーバーロード集合そのものではなくあくまでそこに含まれる単一の関数の映象を取得します。

```cpp
template<typename T>
void f(T);    // 宣言1
template<typename T>
void f(T) {}  // 宣言2（再宣言）

template<typename T>
void g(T&) {} // オーバーロード1
template<typename T>
void g(T*) {} // オーバーロード2

consteval void example() {
  auto r1 = ^^f; // ok、関数テンプレートfの映象
  auto r2 = ^^g; // ng、オーバーロード集合に複数のgが含まれている
}
```

3はそのままで、テンプレートの掬映はテンプレートの映象を取得します。

```cpp
consteval void example() {
  auto r1 = ^^std::vector;        // ok、クラステンプレートの映象
  auto r2 = ^^std::is_void_v;     // ok、変数テンプレートの映象
  auto r3 = ^^std::pmr::vector;   // ok、エイリアステンプレートの映象
  auto r4 = ^^S<int>::template f; // ok、メンバ関数テンプレートの映象
}
```

注入されたクラス名ではない`nested-name-specifier template identifier`の形式も2か3のいずれかによって映象の値が決定されます。

```cpp
template<typename T>
struct S {
  template<typename U>
  void f();

  template<typename U>
  struct S2{};
};

consteval void example() {
  auto r1 = ^^S<int>::template f;   // ok、メンバ関数テンプレートの映象
  auto r2 = ^^S<int>::template S2;  // ok、メンバクラステンプレートの映象
}
```

### 型エイリアス（型テンプレートパラメータ）

名前探索によって型エイリアスが見つかった場合、掬映式の結果は次のようになります

1. 見つかった宣言のいずれかがテンプレートパラメータ`T`である場合、`T`の基礎エンティティを表現する映象
2. それ以外の場合、名前探索で見つかった全ての宣言のターゲットスコープが同一であるなら、その型エイリアスを表現する映象

型エイリアスの掬映は、エイリアス先の型ではなく型エイリアスそのものを表す映象を取得します。

```cpp
namespace A {
  using T = int;
}
namespace B {
  using T = int;
}

using namespace A;
using namespace B;

consteval void example() {
  auto r1 = ^^A::T; // ok、型エイリアスTの映象
  auto r2 = ^^T;    // ng、Tは異なるターゲットスコープを持つ
}
```

1のテンプレートパラメータに関する規則は、規格上は型テンプレートパラメータもそのスコープ内で型エイリアスとして扱われていることによります。すなわち、型テンプレートパラメータの掬映はテンプレートパラメータの映象ではなくテンプレートパラメータに指定された型の映象を取得します。

```cpp
template<typename T>
consteval void example() {
  auto r1 = ^^T;  // テンプレートパラメータ（型エイリアス）ではなく型の映象

  static_assert(^^T == ^^int);  // ✅ Tがintで置換される場合
}

int main() {
  example<int>();
}
```

映象の比較については後で解説しています、ここでは同じものを表現していれば`true`と考えてください。

なお、ここでの型エイリアスは`using`によるものだけではなく、`typedef`によるものも含まれます。

```cpp
typedef struct X {} Y;
typedef struct Z {} Z;  // 同名エイリアス

consteval void example() {
  auto r1 = ^^Y; // ok、型エイリアスYの映象
  auto r2 = ^^Z; // ok、型エイリアスZの映象（型の映象ではない）
}
```

### クラス・列挙型名

名前探索によってクラス（構造体・共用体）か列挙型の名前が見つかった場合、掬映式の結果はその型を表現する映象です。

```cpp
struct S {};
union U {};
enum E1 {};
enum class E2 {};

consteval void example() {
  auto r1 = ^^S;  // ok、クラス（構造体）Sの映象
  auto r2 = ^^U;  // ok、クラス（共用体）Uの映象
  auto r3 = ^^E1; // ok、列挙型E1の映象
  auto r4 = ^^E2; // ok、列挙型E2の映象
}
```

ここでのクラスとは`class`によって定義されるものだけでなく、構造体および共用体も含みます。

### 無名共用体のメンバ

名前探索によって無名共用体のメンバ名が見つかった場合、掬映式の結果はそのメンバを表現する映象です。

```cpp
struct S {
  // 無名共用体
  union {
    int a;
  };
  
  void example() {
    constexpr auto r1 = ^^a; // ok、無名共用体のメンバaを表す映象
  }
};

consteval void example() {
  auto r2 = ^^S::a;  // ok、無名共用体のメンバaを表す映象
}
```

無名共用体のメンバはその共用体のターゲットスコープに注入されるという特殊な性質を持っているため、`^^ id-expression`の形式とは区別して扱われます。

### それ以外の場合

名前探索の結果がここまでのいずれにも該当しない場合、その掬映式は`^^ reflection-name`の形式ではなく`^^ id-expression`の形式として扱われます。こちらの詳細は後述します。

## `^^ type-id`の形式

この形式の掬映式は型名に対する映象を取得します。

`type-id`は以前からある文法規則でそこそこ複雑なのでここでは深掘りしませんが、CV修飾付きの型名（基本型やクラス型、関数型、配列型、各種ポインタ型など）にマッチする文法です。

この形式の掬映式の結果は、`type-id`に指定されているものの種類によって次のようになります

1. `type-id`がプレースホルダ型の場合、不適格
2. `type-id`が`nested-name-specifier(opt) template(opt) simple-template-id`という形式であり、その末尾の名前がエイリアステンプレートを指す場合、その型エイリアスの映象
3. それ以外の場合、`type-id`が指定する型の映象

1のプレースホルダ型というのは`auto`や`decltype(auto)`などの事で、`^^auto`などはコンパイルエラーになります。

2はエイリアステンプレートの特殊化に対するもので、エイリアステンプレートを特殊化した名前に対する掬映は型エイリアスとしての映象を取得します。

```cpp
namespace N {
  template<typename T>
  using Vec = std::vector<T>;
}

consteval void example() {
  auto r1 = ^^N::Vec<int>;  // ok、型エイリアスの映象
  auto r2 = ^^N::Vec;       // ok、エイリアステンプレートの映象
  auto r3 = ^^N::template Vec<int>;  // ok、型エイリアスの映象
}
```

`r1`が2の規則が指定するエイリアステンプレートを特殊化した型エイリアスの映象です。これはエイリアステンプレートの映象`r2`とは異なるものです。`r3`は冗長な指定ですが、2の規則の前段の条件に合致する記述の例です。

3に該当するのは、`^^ reflection-name`の形式でカバーされていない型名が指定された場合です。これには関数型や配列型、クラステンプレートの特殊化などに加えて、組み込み型も含まれます。

```cpp
consteval void example() {
  auto r1 = ^^void(int);        // ok、関数型の映象
  auto r2 = ^^void(*)(int);     // ok、関数ポインタ型の映象
  auto r3 = ^^int[];            // ok、配列型の映象
  auto r4 = ^^int(&)[5];        // ok、配列参照型の映象
  auto r5 = ^^std::vector<int>; // ok、クラステンプレートの特殊化の映象
  auto r6 = ^^long long;        // ok、long long型の映象
  auto r7 = ^^int&;             // ok、参照型の映象
}
```

少し変わったところだと、型パックのインデックスアクセスもここでカバーされます。

```cpp
template<typename... Ts>
void f(Ts... pack) {
  constexpr auto r = ^^Ts...[0];  // ok、型の映象
}
```

パックのインデックスアクセスはC++26で導入された機能で、このようにパラメータパックに対して定数値によるインデックスアクセスを行えます。

## `^^ id-expression`の形式

この形式の掬映式は変数名に対する映象を取得します。

`id-expression`とは変数名を指定する式であり、式が評価されると変数の値を示すものです。

まず初めに、`id-expression`に指定されている名前が次のものである場合、その掬映式は不適格となります。

1. 初期化キャプチャで宣言された変数
2. 関数ローカルな事前定義変数（function-local predefined variable）
    - 規格上のものは`__func__`のみ
3. `requires`式によって導入されたローカルパラメータ
4. ラムダ式内部からその外側で定義されたローカルなものの名前を指定している場合

```cpp
template<typename T>
  requires requires(T t) {
    ^^t;  // ng、requires式のローカルパラメータ
  }
void example(int p) {
  int l = 0;

  [i = l] {
    constexpr auto r1 = ^^i;  // ng、初期化キャプチャ
    constexpr auto r2 = ^^l;  // ng、ラムダ式外のローカル変数
    constexpr auto r3 = ^^p;  // ng、ラムダ式外のローカル変数
  };

  constexpr auto r1 = ^^__func__; // ng、関数ローカルな事前定義変数
}
```

これら以外のオペランドに対する掬映式の結果は、その名前の種類によって決定されます。

### 関数

`id-expression`に指定されている名前が関数名である場合でその関数がオーバーロードされていなければ、掬映式の結果はその関数を表現する映象です。このとき、その関数が`delete`されていてもその関数の映象を取得できます。

```cpp
void f();
void g() = delete;

consteval void example() {
  auto r1 = ^^f; // ok、関数f()の映象
  auto r2 = ^^g; // ok、削除されている関数g()の映象
}
```

オーバーロードされている関数名に対する掬映はコンパイルエラーになります。

```cpp
void f(int);
void f(double);

consteval void example() {
  auto r = ^^f; // ng、f()はオーバーロードされている
}
```

関数テンプレートでも同様でしたが、関数オーバーロードの集合を表現するような映象を取得することはできません。

### 変数等

`id-expression`に指定されている名前が何らかの変数の名前である場合、掬映式の結果はその変数そのもの（値ではなく）を表現する映象です。この何らかの変数とは次のものです

- 変数
- 構造化束縛
- 列挙子
- 非静的メンバ変数

```cpp
auto f() -> std::pair<int, double> {
  return { 0, 2.0 };
}

enum E {
  e = 0,
};

int G = 0;

consteval void example() {
  int l = 0;
  auto [s, _] = f();

  auto r1 = ^^G;  // ok、グローバル変数
  auto r2 = ^^l;  // ok、ローカル変数
  auto r3 = ^^s;  // ok、構造化束縛
  auto r4 = ^^e;  // ok、列挙子
}

class S {
  int m_;

  inline static int N = 0;

  void example() {
    constexpr auto r5 = ^^m_; // ok、メンバ変数
    constexpr auto r6 = ^^N;  // ok、静的変数
  }
};
```

非静的メンバ変数の掬映においては、そのオペランドにおいて暗黙的な`this`経由のアクセスに変換されず直接的にメンバ変数名をオペランドとして参照します。すなわち、上記例の`^^m_`は`^^(*this).m_`のように書き換えられているわけではありません。

### ここまでのいずれにも当てはまらない場合

どの形式のどのパターンにも当てはまらない場合、その掬映式は不適格です。例えば、式としてのコンセプトや定数テンプレートパラメータ（NTTP）名、値パックのパックインデックス式などが該当します。

パックインデックス結果の掬映は型パックの場合にのみ許可されており、値パックに対して掬映できません。これは、値パックのインデックスアクセスが定数式であることと`^^`のオペランドが評価されないことが衝突するのを回避するためのようです。

```cpp
template<typename... Ts>
void f(Ts... pack) {
  constexpr auto r = ^^pack...[0];  // ng、値パックのインデックスアクセス結果の掬映
}
```

定数テンプレートパラメータ（およびコンセプト）も定数式であることが理由で許可されていないようです。

```cpp
template<int N>
consteval void f() {
  auto r = ^^N; // ng、定数テンプレートパラメータの掬映
}
```

これらのものでも将来的に掬映可能になる可能性はあります。一般の式がそうですが、C++26のリフレクション機能としてはまだその掬映が何を表すべきかを決定できていないものが多くあり、そのようなものはコンパイルエラーになるようにされています。

ただし、掬映式から取得できないものの映象であっても、後述するメタ関数を使用して取得できるものがいくつかあります。例えば、すでに言及した値・オブジェクトに対する映象や、関数引数などがあります。

## `std::meta::info`

掬映式の結果、映象の型は`std::meta::info`という単一の型です。この型は`<meta>`ヘッダにおいて次のように定義されています

```cpp{style=cppstddecl}
namespace std::meta {
  using info = decltype(^^::);
}
```

`std::meta::info`型はその値として掬映式の結果となるソースコードの構成要素を表現するもの（映象）を保持します。

`std::meta::info`はその値が表現するものによらず単一の型を維持し、これは型指向のテンプレートメタプログラミングと大きく異なる点です。処理対象のものの情報が型などに露出せず、インスタンス化のような手順を必要としません。リフレクション処理に関与する関数はテンプレートにする必要がなく、`std::meta::info`を引数に取る単一の関数として実装できます。

`std::meta::info`型は次のような特性を持ちます

- 不透明型
- スカラ型
- デフォルト構築可能
- 同値比較可能

`std::meta::info`は不透明型であり、公開されたメンバ関数は持たず（規定されず）型の具体的な構造は隠蔽されています。これによって、言語構造のコンパイラ実装への依存を回避するとともに、言語の将来の進化・拡張を妨げないようになっています。この型の実装詳細はコンパイラ実装に委ねられていますが、おそらくASTへの何らかの参照を保持するような実装になるのではないかと思われます。

デフォルト構築された`std::meta::info`は空の映象（null reflection）となります。これは何も表現しない映象です。

```cpp
consteval void example() {
  std::meta::info r{};  // ok、空の映象
}
```

これは`std::meta::info`をクラスの非静的メンバとして保持した時に、そのクラスのデフォルト構築可能性を妨げないようにするための性質です。

`std::meta::info`の値同士は`==`（`!=`）演算子による同値比較が可能で、次のいずれかの場合に`true`になります

1. 両オペランドが空の映象の場合
2. 両オペランドがテンプレート引数として等価な値を表現している場合
3. 両オペランドが同一のオブジェクトを表現している場合
4. 両オペランドが同一のエンティティを表現している場合
5. 両オペランドが同一のアノテーションを表現している場合
6. 両オペランドが同一の直接の基底クラス関係を表現している場合
7. 両オペランドが等しいデータメンバ記述を表現している場合

いずれにも該当しない場合は`false`になり、他の型との比較は定義されていません。

この比較の例を挙げるには、掬映式の直接の結果に加えて後述するメタ関数によるクエリ結果も交える必要があります。そのため、ここではメタ関数の一部を先取りして使用し、その際簡単な説明のみを行います。

まず最初の空の映象の場合、空の映象同士の間でのみ`true`となり、それ以外の映象との間の比較は`false`になります。

```cpp
consteval void example1(std::meta::info not_null) {
  // 空の映象同士は同値
  static_assert(std::meta::info() == std::meta::info());

  // 空の映象は空ではない映象とは同値にならない
  static_assert(not_null != std::meta::info()); // not_nullは空ではない映象とする
}
```

順番が前後しますが次に、4の同一のエンティティについての比較は、映象が同じものを掬映している場合に`true`となります。

```cpp
// 型の映象の比較
static_assert(^^int == ^^int);
static_assert(^^int != ^^const int);
static_assert(^^int != ^^int&);

using namespace std::meta;

// 型エイリアスの映象の比較
using Alias = int;
static_assert(^^int != ^^Alias);
static_assert(^^int == dealias(^^Alias));

// 名前空間エイリアスの映象の比較
namespace AliasNS = ::std;
static_assert(^^::std != ^^AliasNS);
static_assert(^^:: == parent_of(^^::std));
```

エンティティというのは規格用語ですが、おおむね何らかの宣言によって名前を付けて導入することができるものの事を指します。

`std::meta::dealias()`はエイリアスを表現する映象に対して、エイリアスを解除した（エイリアス先の）ものを表現する映象を取得するメタ関数で、`std::meta::parent_of(r)`は`r`の表現するものが所属するスコープの映象を取得するメタ関数です。

`^^ id-expression`の形式の掬映式から得られる映象の場合、`id-expression`が指定するもの（エンティティ）が同一である映象間のみが`true`となります。

```cpp
int x;
int x2;
struct S { static int y; };

static_assert(^^x == ^^x);
static_assert(^^x != ^^x2);
static_assert(^^x != ^^S::y);
static_assert(^^S::y == static_data_members_of(^^S)[0]);
```

`std::meta::static_data_members_of()`はクラス・構造体を表現する映象からその静的メンバ変数に関する映象の`std::vector`を取得するメタ関数です。

2は`std::meta::reflect_constant()`や`std::meta::constant_of()`で得られる定数値の映象の比較についてで、これはその値の等価性による比較になります。

```cpp
using namespace std::meta;

static_assert(reflect_constant(10) == reflect_constant(10));
static_assert(reflect_constant(10) != reflect_constant(11));
static_assert(reflect_constant(10) != reflect_constant(10u)); // 型が異なる

constexpr int i = 42, j = 42;

static_assert(^^i != ^^j);  // 異なるエンティティである
static_assert(constant_of(^^i) == constant_of(^^j));  // 値は同じ
```

この2つの関数の違いは少し複雑なので後述します。

この場合の値の比較は通常の比較とは異なり、テンプレート引数として等価（template-argument-equivalent）である必要があります。これは定数テンプレートパラメータ（NTTP）の等価性と同じもので、その値に加えて型も同一である必要があります。

3は`std::meta::reflect_object()`で得られるオブジェクトの映象の比較についてで、この場合同じオブジェクトの映象間のみが`true`となります。

```cpp
int i = 42, j = 42;

static_assert(reflect_object(i) == reflect_object(i));
static_assert(reflect_object(i) != reflect_object(j));
static_assert(reflect_object(i) != ^^i);  // 変数の映象とオブジェクトの映象は異なる
```

5のアノテーションはリフレクション機能の一部として導入されているもので、各種の宣言に対してユーザーが注釈を指定しそれを取得できるようにする仕組みです。詳細は後述しますが、このアノテーションの等価性は同じアノテーションを表現する場合に等値となります。

```cpp
[[=1]] void f();
[[=1]] void g();

using namespace std::meta;

static_assert(annotations_of(^^f) == annotations_of(^^f));
static_assert(annotations_of(^^f) != annotations_of(^^g));
```

6の直接の基底クラス関係（direct base class relationship）とは、あるクラス型についてそのクラスが直接的に継承しているクラス型の組（順序対）の事です。これは`std::meta::bases_of()`メタ関数によって取得することができ、この直接の基底クラス関係を表す映象同士の比較は同じ組となっている場合に`true`となります。

```cpp
struct B {};
struct D1 : B {};
struct D2 : D1 {};

consteval void example() {
  using namespace std::meta;

  // これらはstd::vector<std::meta::info>型
  auto dbcr1 = bases_of(^^D1, access_context::unchecked());
  auto dbcr2 = bases_of(^^D2, access_context::unchecked());

  contract_assert(dbcr1.size() == 1);  // ✔️
  contract_assert(dbcr2.size() == 1);  // ✔️ 直接継承している基底クラスのみが含まれる

  contract_assert(dbcr1[0] == dbcr1[0]); // ✔️
  contract_assert(dbcr1[0] != dbcr2[0]); // ✔️
}

int main() {
  example();
}
```

`bases_of()`は`std::meta::info`の`std::vector`を返すのですが、コンパイル時の`std::vector`の使用時は実行時に残らない（コンパイル中に破棄される）ようにする必要があるため、この例では`consteval`関数内で`contract_assert`（C++26からの契約アサーション）を使用しています。

最後のデータメンバ記述（data member description）とは`std::meta::data_member_spec()`メタ関数によって取得できるもので、後述する`std::meta::define_aggregate()`を使用する際のメンバ変数の詳細を指定するものです。これは、型・名前・アラインメント・ビットフィールド幅・`[[no_unique_address]]`指定・アノテーションの6つ組になっており、これらの指定が完全に一致する場合に2つのデータメンバ記述（を表現する映象）は等値になります。

```cpp
using namespace std::meta;

// これらもmeta::info型の値
constexpr auto dmd1 = data_member_spec(^^int, { .name = "a" });
constexpr auto dmd2 = data_member_spec(^^int, { .name = "b" });
constexpr auto dmd3 = data_member_spec(^^int, { .name = "a", .alignment = 4 });

static_assert(dmd1 == dmd1);
static_assert(dmd1 != dmd2);  // 名前が異なる
static_assert(dmd1 != dmd3);  // アラインメント指定が異なる
```

データメンバ記述および`std::meta::define_aggregate()`の詳細は後述します。

### `std::meta::info`が保持できるもの

映象には掬映式から取得できるもの以外にもメタ関数から取得できるものがあり、それらすべてが`std::meta::info`型の値として取り扱われます。`std::meta::info`型の値である映象は、C++26では次のものを表現することができます

- スカラ型の値
- 静的記憶域期間のオブジェクト
- 変数
- 構造化束縛
- 関数
- 関数引数
- 列挙子
- アノテーション
- 型エイリアス
- 型
- クラスメンバ
- 無名のビットフィールド
- クラステンプレート
- 関数テンプレート
- 変数テンプレート
- エイリアステンプレート
- コンセプト
- 名前空間エイリアス
- 名前空間
- 直接の基底クラス関係
- データメンバ記述

```cpp
int arr[] = {1, 2, 3};
auto [a1, a2, a3] = arr;
[[=1]] void fn(int n);
enum Enum { A };
using Alias = int;
struct B {};
struct S : B {
  int mem;
  int : 0;
};
template<auto> struct TCls {};
template<auto> void TFn();
template<auto> int TVar;
template<auto N> using TAlias = TCls<N>;
template<auto> concept Concept = requires { true; };
namespace NS {};
namespace NSAlias = NS;

constexpr auto ctx = std::meta::access_context::current();

constexpr auto r1 = std::meta::reflect_constant(42);     // 値（42）
constexpr auto r2 = std::meta::reflect_object(arr[1]);   // オブジェクト
constexpr auto r3 = ^^arr;                               // 変数
constexpr auto r4 = ^^a3;                                // 構造化束縛
constexpr auto r5 = ^^fn;                                // 関数
constexpr auto r6 = std::meta::parameters_of(^^fn)[0];   // 関数引数
constexpr auto r7 = ^^Enum::A;                           // 列挙子
constexpr auto r8 = std::meta::annotations_of(^^fn)[0];  // アノテーション
constexpr auto r9 = ^^Alias;                             // 型エイリアス
constexpr auto r10 = ^^S;                                // 型
constexpr auto r11 = ^^S::mem;                           // クラスメンバ
constexpr auto r12 = std::meta::members_of(^^S, ctx)[1]; // 無名ビットフィールド
constexpr auto r13 = ^^TCls;                             // クラステンプレート
constexpr auto r14 = ^^TFn;                              // 関数テンプレート
constexpr auto r15 = ^^TVar;                             // 変数テンプレート
constexpr auto r16 = ^^TAlias;                           // エイリアステンプレート
constexpr auto r17 = ^^Concept;                          // コンセプト
constexpr auto r18 = ^^NSAlias;                          // 名前空間エイリアス
constexpr auto r19 = ^^NS;                               // 名前空間
constexpr auto r20 = std::meta::bases_of(^^S, ctx)[0];   // 直接の基底クラス関係
constexpr auto r21 =
  std::meta::data_member_spec(^^int, {.name="member"});  // データメンバ記述
```

このリストは将来にわたって固定化されたものではなく、C++29以降で順次拡張されていく予定です。

### 保持可能な値の制限

`std::meta::reflect_constant()`や`std::meta::constant_of()`を使用すると式（定数式）の値の映象を取得することができます。この定数値の映象もまた`std::meta::info`型の値となりますが、`std::meta::info`が保持できる値の型は構造的な型（structural type）に制限されています。

構造的な型は定数テンプレートパラメータ（NTTP）として使用可能な型の分類で、次のいずれかの型です

1. スカラ型
2. 左辺値参照型
    - ただし、`std::meta::info`は参照を保持できない
3. 次の条件を満たすクラス型
    - 全ての基底クラス及び非静的メンバ変数が`public`かつ非`mutable`、かつ
    - 全ての基底クラス及び非静的メンバ変数が構造的な型、もしくは構造的な型の配列
4. 一部の標準ライブラリ型
    - `std::string_view`
    - `std::span`
    - `std::tuple`
        - 要素型がすべて構造的な型である場合のみ

スカラ型は整数型や浮動小数点数型、ポインタ型、`std::meta::info`そのものなどが含まれます。

`std::meta::reflect_constant()`や`std::meta::constant_of()`の引数に渡す式はこれらの型（参照型を除く）の定数値となるものである必要があります。

```cpp
// 構造的な型
struct S {
  int n = 0;
};

// 構造的な型ではない
class NS {
  int n = 0;  // プライベートメンバ
};

consteval void example() {
  using namespace std::meta;

  constexpr int N = 0;

  info r1 = reflect_constant(10);     // ok
  info r2 = reflect_constant(N);      // ok
  info r3 = reflect_constant(^^int);  // ok
  info r4 = reflect_constant(S{});    // ok
  info r5 = reflect_constant(NS{});   // ng
}
```

### 関連名前空間

`std::meta::info`型は厳密にいえば型エイリアスであり、エイリアス先の型は明確に規定されたものではありません。このため、`std::meta::info`型の値を用いた関数呼び出し時のADLにおける関連名前空間が定義できないという問題があり、`std::meta::info`型の関連名前空間には`std::meta`が含まれることが明示的に指定されています

```cpp
#include <meta>

struct S {};
std::string name2 = std::meta::identifier_of(^^S);  // ok、修飾名呼び出し
std::string name1 = identifier_of(^^S);             // ok、ADL
```

`std::meta::identifier_of()`は映象が表現するものの名前文字列を取得するメタ関数です。引数に`std::meta::info`を取るため、ADLで呼び出すことができます。

なお、`std::meta::info`型の関連名前空間には`std::meta`以外の名前空間は含まれません。

### コンパイル時専用の値

`std::meta::info`型の値はコンパイル時専用の値（consteval only value）であり、定数式においてのみ使用することができ、実行時に持ち越すことができません。

これは、映象の値の表現方法が実装定義であり、コンパイル時にしか存在しないASTを参照するものである可能性があるなど、実行時に使用できるようにすると実装難易度の上昇や追加のコストなどの問題があるためです。

コンパイル時専用の値は次のいずれかです

1. 空ではない映象の値
2. `consteval`関数へのポインタ
3. 即値オブジェクトへのポインタ
4. 2、3の末尾の先（past the end）を指すポインタ

即値オブジェクト（immediate object）とは、そのオブジェクト内に次のいずれかが含まれているものです

- コンパイル時専用の値
- 即値オブジェクト/`consteval`関数を参照するもの

コンパイル時専用の値は`std::meta::info`の値（空ではないもの）のほかに、`consteval`関数ポインタや、`std::meta::info`をメンバに持つクラスのオブジェクトなどがあります。

そして、即値オブジェクト（コンパイル時専用の値）は次のいずれかの使用法がなされている必要があります

1. `constexpr`変数もしくは、そのサブオブジェクトに関連付けられている
2. テンプレートパラメータオブジェクトもしくは、そのサブオブジェクトに関連付けられている
3. 定数式の評価中に生存期間が満了するオブジェクト

テンプレートパラメータオブジェクトとは静的ストレージに配置された非`volatile`かつ`const`なオブジェクトのことで、クラス型のオブジェクトを定数テンプレートパラメータ（NTTP）に指定した時にNTTP値の背後に生成される実体となるオブジェクトの事です。ほぼクラス型のNTTPの事だと思って差し支えないはずです。テンプレートパラメータオブジェクトは独立しており、異なるNTTP値は異なるオブジェクトを示します。

```cpp
consteval int plus1(int x) { return x + 1; }

template <auto V>
struct C { };

auto a = plus1;           // ng、非constexpr変数
constexpr auto b = plus1; // ok
auto c = C<plus1>();      // ok、定数テンプレートパラメータに関連付けられている

auto d = ^^int;       // ng、非constexpr変数
auto e = C<^^char>(); // ok、定数テンプレートパラメータに関連付けられている
```

```cpp
struct S {
  std::meta::info r;
};

int main() {
  S s1{};             // ok、空の映象
  S s2{ .r = ^^int }; // ng、非constexpr変数
  constexpr S s3{ .r = ^^int }; // ok
}
```

定数式の評価中に生存期間が満了する場合とは、典型的には`consteval`関数内や`constexpr`変数の初期化式内での使用です。

```cpp
consteval bool f(std::meta::info r) {
  auto r2 = ^^int;
  return r == r2;
}

int main() {
  bool b = f(^^int);  // ok、定数式内での使用
}
```

即値オブジェクトやその参照は即時関数コンテキスト（immediate function context）内からのみ使用することができます。即時関数コンテキストとは`consteval`関数（一部の昇格される`constexpr`関数）の呼び出し式や呼び出し内、`if consteval { ... }`内、あるいは`constexpr`変数の初期化式のように定数式で実行されることが確実な場所の事です。

```cpp
consteval void f(std::meta::info r) {}
void g(std::meta::info r) {}
constexpr void h(std::meta::info r) {}

int main() {
  constexpr auto r = ^^f; // ok

  f(r); // ok
  g(r); // ng、実行時文脈
  h(r); // ng、constexpr関数呼び出し

  if consteval {
    auto r1 = r; // ok
  } else {
    auto r2 = r; // ng、確実な実行時文脈
  }

  constexpr auto r3 = r; // ok、確実なコンパイル時文脈
}
```

ここまでの例においても、このような制限を回避するために`consteval`関数や`constexpr`変数を使用していました。

また、このような性質によりコンパイル時専用の値はコンパイル時にのみ存在し、実行時バイナリに残りません。

## テンプレートパラメータへの依存

掬映式はそのオペランドがテンプレートパラメータに依存している場合、テンプレートパラメータに依存した式となります。

ただし、掬映式は値依存（value dependent）になる事はあっても型依存（type dependent）になる事はありません。

### 値依存と型依存

テンプレート内部のある式がテンプレートパラメータに依存しているとき、その式の依存度合いは値依存と型依存の2つに分けられます。すなわち

- 値依存: 式を定数式で評価した結果の定数値がテンプレートパラメータに依存している
- 型依存: 式の評価結果の型がテンプレートパラメータに依存している

どちらも、式の定数値あるいは型を計算しようとすると、テンプレートパラメータの具体的な型が必要になる状態の事です。

そして、値依存の式は依存するテンプレートのインスタンス化が発生するまで定数評価が遅延され、型依存の式は依存するテンプレートのインスタンス化が発生するまで型検査が遅延されます。

値依存の式を部分式として依存している式は値依存であり、型依存の式を部分式として依存している式は型依存になります。

### 値依存の掬映式

掬映式そのものは結果が常に`std::meta::info`型になるため、常に型非依存の式です。一方、掬映式の結果の映象が何を表現することになるのかはオペランド次第であるため、値依存になる可能性があります。

```cpp
template<typename T>
void f() {
  constexpr auto r = ^^T;
  // rの型はstd::meta::info
  // rの値はT次第
}
```

値依存の掬映式の評価は、そのテンプレートがインスタンス化される際まで遅延されます。

より正確には、掬映式は次の場合に値依存です

- `^^ reflection-name`の形式: 次のいずれかの場合
    - `reflection-name`の名前探索で、テンプレートであるエンティティに対応するスコープに存在している宣言が見つかる
    - `reflection-name`が依存修飾名
    - `reflection-name`が依存名前空間名
    - `reflection-name`がテンプレートパラメータ名
- `^^ type-id`の形式
    - `^^ type-id`が依存型（dependent type）である場合
- `^^ id-expression`の形式
    - `id-expression`が値依存である場合

直接的あるいは間接的にテンプレートパラメータに依存している場合という大雑把な理解でほとんどの場合に問題ないはずです。

```cpp
template<typename T>
struct S {
  using U = T;
  T m;

  void f(T a) {
    // 全て値依存の掬映式
    ^^T;
    ^^U;
    ^^m;
    ^^std::vector<T>;
    ^^a;
    ^^T::A;
  }
};
```

依存名前空間名については後述します。

\clearpage

# アノテーション

アノテーションは、ソースコード上で何らかの宣言に付与してリフレクション機能を通してそれをコンパイル時に取得し読み取ることができるようにする機能です。他の言語ではユーザー定義属性や単に属性として導入されていることがあります。

アノテーションを用いることで、ソースコード上のエンティティに対してユーザーが任意のメタデータを指定し、それをリフレクション機能によるメタプログラミングにおいて活用することができます。

C++26のアノテーションは属性構文を拡張した`[[=expr]]`の形式で、属性を置くことができる場所に付与できます。ただし付与できるものは制限されており、次の宣言に対してのみ付与可能です

1. クラス定義における基底クラスリスト内の各クラス名
2. 型
3. 型エイリアス
4. 変数
5. 関数
6. 非`void`型の関数引数
7. 名前空間
8. 列挙子
9. 非静的メンバ変数

ただし、クラスや関数の宣言のうち定義を伴わない`friend`宣言に対しては付与できません。

```cpp
// 関数と関数引数
[[=1]] void f();
void g [[=2]] ([[=3]] int a [[=0]]) {
  // 変数
  int n [[=4]] = 0;
  [[=4]] int m = 0;
}

// クラス
struct [[="a"]] S {
  // 非静的メンバ変数
  [[=5.0]]
  int m [[=0]];
  
  // 変数（静的メンバ）
  [[=-1.0]]
  inline static int N [[=4]] = 0;
};

// 基底クラス
struct D : [[=6]] S {};

// 型エイリアス
using A [[=1]] = S;

// 型エイリアス（エイリアステンプレート）
template<typename T>
using AT [[=true]] = std::vector<T>;

// 名前空間
namespace [[=7]] NS {}

// 列挙子
enum class E {
  e [[=0]] = 1,
};
```

属性の指定が実際にどこで可能なのかはC++の文法を紐解く必要があり、かなり複雑になるのでここでは深入りしません。上記例のように、基本的には名前の後ろになりますが、クラス（基底クラス指定も）と名前空間の場合は名前の前になり、関数および関数引数と変数（メンバ変数も含む）の場合は宣言の先頭でも指定することができます。

`[[=expr]]`の`expr`部分には定数式を記述することができ、その式は最終的に構造的な型の定数値に評価される必要があります。これはアノテーションの値が最終的に映象（`std::meta::info`型の値）として取得されることによる制限です。

例えば映象自体をアノテーションに指定することができます。

```cpp
template<typename T>
[[=^^T]]
void f(); // ok
```

アノテーションは繰り返すことができ、`[[=expr1, =expr2, ...]]`のように、カンマと`=`で区切って複数同時に付与できます。あるいは`[[]]`を複数指定することもできます。

```cpp
[[=1, ='a', =3.0]]
void f(); // ok

[[=1]][[=2]][[=3]]
void g(); // ok
```

アノテーションにおいてパラメータパックを展開することもでき、この場合パックの各要素を`elem`とすると`=elem`がカンマ区切りのリストとして展開されます。すなわち、`[[=pack...[0], =pack...[1], ...]]`のように書いた場合と同じになります。

```cpp
constexpr auto f() -> std::tuple<int, char, short> {
  return {1, '2', 3};
}

template<typename... Ts>
void example() {
  // 構造化束縛でのパック導入とconstexpr指定、C++26から
  constexpr auto [...pack] = f();

  // この2つのアノテーションは同じ指定となる
  int n1 [[=pack...]];
  int n2 [[=pack...[0], =pack...[1], =pack...[2]]];
}
```

属性とアノテーションは1つの`[[]]`の中に一緒に書くことはできず、分けて書く必要があります。この時、属性とアノテーションに順番はありません。

```cpp
[[nodiscard, = 1]]    // ng
int f();

[[nodiscard]][[= 1]]  // ok
int g();

[[= 1]][[nodiscard]]  // ok
int h();
```

## アノテーションのクエリ

このように宣言に対して付与されたアノテーションは、専用のメタ関数によってクエリすることができます。アノテーションに関連するメタ関数は次の3つです

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_annotation(info);

  consteval vector<info> annotations_of(info item);
  consteval vector<info> annotations_of_with_type(info item, info type);
}
```

`std::meta::is_annotation(r)`は引数の映象がアノテーションを表現している場合に`true`を返し、それ以外の場合は`false`を返す関数です。

アノテーションのクエリは主に`std::meta::annotations_of()`で行います。この関数は引数`item`が表現するものに対して付与されているアノテーションをすべて取得し、`std::vector`で返します。各アノテーションは`std::meta::info`の値として返されます。

```cpp
int f();

[[= 1]]
int g();

[[= 5]]
int h [[= 10]]();

consteval void example() {
  using namespace std::meta;

  std::vector<info> v1 = annotations_of(^^f);
  std::vector<info> v2 = annotations_of(^^g);
  std::vector<info> v3 = annotations_of(^^h);

  contract_assert(v1.empty());      // ✔️
  contract_assert(v2.size() == 1);  // ✔️
  contract_assert(v3.size() == 2);  // ✔️

  contract_assert(is_annotation(v2[0]));  // ✔️

  [[=1]] int x, y;

  static_assert(annotations_of(^^x)[0] == annotations_of(^^y)[0]);
}

int main() {
  example();
}
```

関数は何度も再宣言することができ、その都度アノテーションを付与することができます。そのような関数のアノテーションをクエリすると、その評価コンテキストから見えているすべての宣言に指定されたアノテーションをすべて集めたものを取得できます。

```cpp
[[= 1]]
void f();

[[= 2]]
void f [[= 3]]();

consteval void example() {
  using namespace std::meta;

  std::vector<info> v = annotations_of(^^f);

  contract_assert(v.size() == 4);  // ✔️
}

void f [[= 4]] ();

int main() {
  example();
}

void f [[= 5]] (); // example()の評価コンテキストからは見えない
```

この時、`annotations_of()`の返す`vector`の順序は基本的にそのアノテーションの登場順になります。例えば上記例の場合は`1, 2, 3, 4`の順番になります。ただし、翻訳単位が異なる場合で双方の翻訳単位のクエリ地点から見える宣言が異なる場合などはそれぞれ異なる順序になる場合があります。

`std::meta::annotations_of()`の引数にはアノテーションを付与できるものを表現した映象を渡さなければならず、それ以外の映象を渡すとエラーになります。

```cpp
consteval void example() {
  using namespace std::meta;

  auto [a, _] = std::pair{0, 1};

  annotations_of(^^std::integral);  // ng、コンセプトはアノテーションを付与できない
  annotations_of(^^a);              // ng、構造化束縛はアノテーションを付与できない
}

int main() {
  example();
}
```

この各アノテーションの映象は、`[[=expr]]`の`expr`を定数式で評価した結果の定数値を保持しています。アノテーションの映象から定数値を取り出すにはいくつか方法がありますが、一番簡単なのは`std::meta::extract<T>()`を使用することです。

```cpp
[[= 10]]
int f();

consteval void example() {
  using namespace std::meta;

  constexpr info r = annotations_of(^^f)[0];
  constexpr int N = extract<int>(r);

  static_assert(N == 10);
}
```

`std::meta::annotations_of_with_type()`は`std::meta::annotations_of(item, type)`の結果に対して、アノテーションの映象が表現する値が型の映象`type`と（`const`修飾を除いて）同じ型を持つものだけをフィルタした結果を返します。

```cpp
[[=1, =2, =3.0, ="4", = 5]]
int f();

consteval void example() {
  using namespace std::meta;

  std::vector<info> v = annotations_of_with_type(^^f, ^^int);

  contract_assert(v.size() == 3);           // ✔️
  contract_assert(extract<int>(v[0]) == 1); // ✔️
  contract_assert(extract<int>(v[1]) == 2); // ✔️
  contract_assert(extract<int>(v[2]) == 5); // ✔️
}

int main() {
  example();
}
```

`std::meta::extract()`も含めた各関数の詳細は後述します。

## その他の注意事項

### アノテーションを付与できない宣言

先ほど取り上げたアノテーションを付与できる宣言でも、次のいずれかに該当する場合その宣言にアノテーションを付与できません

1. 宣言のホストスコープがターゲットスコープと異なる
2. 定義の無い`friend`宣言

宣言のターゲットスコープとは、その宣言が置かれているスコープの事です。宣言のホストスコープもおおむねターゲットスコープと同じになるのですが、一部の宣言では異なることがあります。その分類には深入りしませんが、ここで該当するのはどうやらローカルスコープにおける`extern`変数の宣言のみです。

```cpp
void f() {
  extern int global [[=1]]; // ng
}
```

このような宣言は、別の翻訳単位で定義されている外部リンケージを持つグローバル変数をローカルスコープに持ち込むために有効です。しかし、そのローカル`extern`宣言にアノテーションを付与できません。

2の定義の無い`friend`宣言とは、関数`friend`宣言において定義を行わないものです。

```cpp
struct S {
  friend void f1 [[=1]] ();     // ng
  friend void f2 [[=1]] () {}   // ok、定義がある
};
```

クラスやクラステンプレートの`friend`宣言においては、属性が指定できないようになっているためそもそもアノテーションを付与できません。

```cpp
class C;

struct S {
  friend class [[=1]] C;  // ng、無効な属性（アノテーション）の配置
};
```

### 関数引数のアノテーション

関数引数に対するアノテーションは、関数引数とそれに対応する変数の両方に付与されます。

```cpp
void f([[=1]] int x);

void f([[=2]] int y) {
  using namespace std::meta;

  constexpr auto rp = parameters_of(^^f)[0];  // f()の第一引数の映象
  constexpr auto ry = variable_of(rp);        // ↑の引数に対応する変数の映象

  static_assert(ry == ^^y); // ryは変数（引数）yの映象である

  // f()の第一引数にはアノテーションが2つ付与されている
  static_assert(annotations_of(rp).size() == 2);    // `1`, `2`の2つ

  // 変数yにはアノテーションは1つ付与されている
  static_assert(annotations_of(ry).size() == 1);    // `2`のみ

  // f()の第一引数の2つ目のアノテーションは、変数yのアノテーションに等しい
  static_assert(annotations_of(rp)[1] == annotations_of(ry)[0]);
}
```

関数定義内でその関数のある引数に対応する変数は一つですが、関数の仮引数宣言は複数存在する場合があります。リフレクション機能では両者の映象を区別してそれぞれ取得することができ、関数引数に対するアノテーションはその両方に対して付与されます。

関数引数の映象に関する詳細は後述します。

### テンプレートとアノテーション

コンセプト以外のテンプレートの宣言にはアノテーションを付与することができますが、テンプレート特有の特性があります。

まず、テンプレートに付与したアノテーションはインスタンス化毎に異なるものになります。

```cpp
// 変数テンプレート
template<int>
int x [[=1]];

using namespace std::meta;

// 異なるインスタンス化のアノテーションは異なるアノテーション
static_assert(annotations_of(^^x<0>) != annotations_of(^^x<1>));
```

アノテーションの映象の等価性はその値（定数値）の等価性とは異なりますが、宣言されている場所が同一であれば同じアノテーションである訳でもありません。

「同じアノテーション」の定義は難しいですが、基本的にはあるアノテーション指定（`[[=expr]]`）によるアノテーションと同じアノテーションになるのは同じアノテーション指定によるもののみで、テンプレートの場合は同じアノテーション指定によるアノテーションでもインスタンス化毎に異なるアノテーションになります。

また、アノテーションにはほぼ任意の式を指定することができますが、これはテンプレートにおいて直接的なコンテキスト（immediate context）とみなされず、SFINAEの対象になりません。

```cpp
template<class T>
[[=T::type()]]
void f(T t);  // (1)

void f(int);  // (2)

void g() {
  f(0);         // ok、引数型がマッチするため(1)が選択される
  f('0');       // ng、(1)の候補検討時にアノテーション内の式においてハードエラー
}
```

\clearpage

# 標準ライブラリのメタ関数

リフレクション機能におけるソースコード情報の詳細なクエリはライブラリが用意する専用の関数で行います。これらの関数は映象（`std::meta::info`型）を受け取り、それが表現するものに関する処理を実行し、結果を表現する映象などを返します。また、すべての関数が`consteval`関数であり、コンパイル時にのみ使用可能です。

これらの関数はメタ関数（Metafunctions）と呼ばれます。メタ関数はすべて`<meta>`ヘッダ内で`std::meta`名前空間内に配置されています。

今までは型特性（type trait）の事をテンプレートメタプログラミングの文脈での関数とみなしてメタ関数と呼ぶことがありましたが、`std::meta::info`を受け取るこちらのメタ関数は本来の意味での関数です。メタプログラミングの文脈でのみ使用するという意味では両者は同じようなものなので、あえて同じ呼び名を使用しているのかもしれません。

この章では、文章中で`std::meta`名前空間を指定する際に`std::`を省略して`meta`から始めることにします。例えば`std::meta::info`は`meta::info`のようになります。また、サンプルコードでは先頭（暗黙の`import std;`のあと）で`using namespace std::meta`をしてあるものとして名前空間指定を省略します。

## エラーハンドリング

メタ関数の中には関数の仕様としてエラーを報告するものがあります。典型的には引数の`meta::info`が表現するものが必要なものと異なる場合です。

例えばここまで出てきた例の中だと、宣言の映象からアノテーションを取得する`meta::annotations_of()`は引数に取る映象がアノテーションを付与できるものを表現している必要があり、そうでない場合（コンセプトや構造化束縛など）はエラーになると説明していました。

```cpp
annotations_of(^^std::integral);  // ng、コンセプトはアノテーションを付与できない
```

このような場合のメタ関数のエラー報告は例外を使用して行われます。このために、C++26では例外送出（`throw`式）と捕捉（`try`-`catch`）の定数式対応が行われています。

したがって、メタ関数のエラーは`try`-`catch`でハンドルすることができます。

```cpp
consteval bool example() {
  try {
    annotations_of(^^std::integral);  // 例外を送出する
  } catch (...) {
    // ここにくる
    return true;
  }

  return false;
}

static_assert(example()); // ok、trueを返す
```

コンパイル時の例外送出と捕捉はほぼ実行時と同様に動作します。

捕捉されない例外が発生した場合、実行時はプログラムが終了されますが、コンパイル時はコンパイルエラーとなります。コンパイル中に送出された例外はすべて捕捉されなければなりません。したがって、メタ関数のエラーとはコンパイル時に例外が捕捉されなかったことによるコンパイルエラーです。

```cpp
consteval bool example() {
  annotations_of(^^std::integral);  // ng、捕捉されない例外が送出される

  return false;
}

static_assert(example()); // example()の定数実行過程でエラー
```

メタ関数が送出する例外オブジェクトの型は`meta::exception`という専用の例外型です。

```cpp
consteval bool example() {
  try {
    annotations_of(^^std::integral);  // 例外を送出する
  } catch (std::logic_error e) {
    return false;
  } catch (std::meta::exception e) {
    // ここにくる
    return true;
  }

  return false;
}

static_assert(example()); // ok、trueを返す
```

`meta::exception`は`std::exception`の派生クラスであり、次のようなインターフェースが定義されています

```cpp{style=cppstddecl}
namespace std::meta {
  class exception : public std::exception {
  private:
    optional<string> what_;     // 説明専用
    u8string u8what_;           // 説明専用
    info from_;                 // 説明専用
    source_location where_;     // 説明専用

  public:
    consteval exception(u8string_view what, info from,
                        source_location where = source_location::current()) noexcept;

    consteval exception(string_view what, info from,
                        source_location where = source_location::current()) noexcept;

    exception(const exception&) = default;
    exception(exception&&) = default;

    exception& operator=(const exception&) = default;
    exception& operator=(exception&&) = default;

    constexpr const char* what() const noexcept override;
    consteval u8string_view u8what() const noexcept;
    consteval info from() const noexcept;
    consteval source_location where() const noexcept;
  };
}
```

`meta::exception`のコンストラクタはすべて`consteval`であり、コンパイル時にしか構築できません。コンストラクタ引数の`what`にはエラー理由・詳細を表す文字列を指定し、`from`にはエラー送出元の関数の映象を指定します。`what`の文字列としては`char8_t`文字列（UTF-8文字列）にも対応しています。

ただし、`std::string_view`を受け取る方の文字列はUTF-8エンコーディングによる文字列に変換可能である必要があり、そうでない場合はコンパイルエラーになります（これは例外送出ではない）。`std::string_view`を受け取るコンストラクタでは、受け取った`what`を保持するとともに、それをUTF-8文字列に変換したものも保持します。

自分でメタ関数を作成する場合は、そのエラー報告のために`meta::exception`を手動で構築することになると思います。

メンバ関数の`.what()`と`.u8what()`はコンストラクタ引数の`what`由来の文字列をそれぞれ返します。標準のメタ関数から送出された例外でもエラー詳細の文字列が得られるはずですが、内容は実装定義です。

`.from()`と`.where()`もコンストラクタ引数で受け取ったものを返します。標準のメタ関数では`.from()`はその例外を送出した関数の映象を返し、`.where()`はその関数が呼び出されたソースコード地点に関する`std::source_location`の値を返します。

```cpp
#include <meta>

consteval bool example() {
  try {
    annotations_of(^^std::integral);  // 例外を送出する
  } catch (std::meta::exception e) {
    const auto from = e.from();
    const auto where = e.where();

    contract_assert(from == ^^annotations_of);  // ✔
    contract_assert(where.line() == 7);         // ✔

    return true;
  }

  return false;
}

static_assert(example()); // ok
```

`meta::exception`がどのようなメンバを持つのかは実装定義ですが`meta::info`の値をメンバに持つことにはなるはずなので、`meta::info`と同じくコンパイル時専用の値になり、実行時に持ち越すことはできないはずです。

この章でのメタ関数の説明における「エラーになる」という言葉は、この`meta::exception`を送出するという意味で使用します。ただし、メタ関数の評価に伴って送出される例外は必ずしも`meta::exception`だけではなく、標準ライブラリ内の他のものやユーザー提供のものを使用する場合にそれらが送出する例外はそのまま送出されます。

## アドレス取得可能な関数

標準ライブラリの関数（関数テンプレートも含む）はアドレス取得可能（addressable function）であると指定されているものを除いて、そのアドレスを取得することはできません。

さらに、アドレス取得可能と指定されている標準ライブラリの関数以外の関数（関数テンプレート）は、その関数自身あるいはその関数に関連するものに関する映象を取得できるかどうか、あるいはどのように取得できるかが未規定とされています。ここでの未規定はコンパイルエラーになる可能性も含みます。

アドレス取得可能ではない関数に関する映象は実装によっては取得できる場合もあるかもしれませんが、それは保証された動作ではなく、移植性（コンパイラ間、バージョン間）がありません。そのような動作に依存したプログラムは基本的に回避するべきです。

これによる影響は関数自身を掬映できない他に、`meta::members_of(^^std)`のような列挙や、関数引数の映象から`meta::has_identifier()`が何を返すかわからないことや`meta::identifier_of()`などによって識別子名を取得できないことなどがあります。

アドレス取得可能と指定されている標準ライブラリの関数は実際には非常に少なく（iostreamのマニピュレータくらい）、ほとんどの標準ライブラリ関数は映象を取得できないと思っておいた方がいいかもしれません。

```cpp
^^std::ranges::transform; // 動作は未規定
```

なお、`<meta>`で定義されているメタ関数は特に指定がない場合アドレス取得可能な関数です。

また関連して、標準ライブラリのクラス・クラステンプレート特殊化の`private`メンバに対するリフレクション映象を取得できるかどうか、あるいはどのように取得できるかも未規定とされています。

## 型特性とコンセプト

### `std::is_reflection`

早速`<meta>`にあるものではないですが、`<type_traits>`に関連する型特性として`std::is_reflection<T>`が追加されます。

```cpp{style=cppstddecl}
namespace std {
  template<class T>
  struct is_reflection;

  template<class T>
  constexpr bool is_reflection_v = is_reflection<T>::value;
}
```

これは、`T`が`meta::info`の場合のみ`value`が`true`となる型特性です。

```cpp
static_assert(std::is_reflection_v<int> == false);
static_assert(std::is_reflection_v<std::meta::info>);
```

### `meta::reflection_range`コンセプト

`reflection_range`コンセプトは`meta::info`の範囲を表すコンセプトです。

```cpp{style=cppstddecl}
namespace std::meta {
  template<class R>
  concept reflection_range =
    ranges::input_range<R> &&
    same_as<ranges::range_value_t<R>, info> &&
    same_as<remove_cvref_t<ranges::range_reference_t<R>>, info>;
}
```

`std::vector<meta::info>`が最も典型的な`reflection_range`の例です。

```cpp
static_assert(reflection_range<std::vector<info>>);
static_assert(reflection_range<std::initializer_list<info>>);
```

## オーバーロードされた演算子の映象の判別

```cpp{style=cppstddecl}
namespace std::meta {
  enum class operators {
    ...
  };
  using enum operators; // std::metaから直接アクセスできる

  consteval operators operator_of(info r);
  consteval string_view symbol_of(operators op);
  consteval u8string_view u8symbol_of(operators op);
}
```

`meta::operator_of(r)`は、`r`が演算子を表現している場合にそれを識別するための列挙値（`meta::operators`の値）を返す関数です。

この関数は`r`が演算子（関数または関数テンプレート）を表現していない場合にエラーになります。

`meta::symbol_of(op)`、`meta::u8symbol_of(op)`は、`meta::operators`の列挙値`op`からその演算子に対応する名前文字列を返す関数です。戻り値は`std::string_view`（`u8`の方は`std::u8string_view`）で返されます。

この関数は`op`の値が`meta::operators`の定義済みの列挙子ではない場合にエラーになります。

`meta::operators`列挙型には現在C++で使用可能かつオーバーロード可能な演算子に対応する列挙値が全て定義されており（あまりに長いのでここでは省略します・・・）、それに対応する演算子文字列が規定されています。

`meta::symbol_of(op)`などから得られる演算子文字列は、コード上でその演算子を使用する際の表記と同じものです（例えば`<<`や`==`など）。

```cpp
struct Point {
  int x, y;

  // 演算子オーバーロードの定義
  bool operator==(const Point&) const = default;
  Point operator+(const Point& rhs) const {
    return {x + rhs.x, y + rhs.y};
  }
};

// グローバル関数としての演算子オーバーロード
Point operator*(int scalar, const Point& p) {
  return {scalar * p.x, scalar * p.y};
}

int main() {
  // Point::operator==
  {
    constexpr info r_eq = ^^Point::operator==;
    constexpr operators op_eq = operator_of(r_eq);

    std::println("{}", symbol_of(op_eq));
  }
  // Point::operator+
  {
    constexpr info r_add = ^^Point::operator+;
    constexpr operators op_add = operator_of(r_add);
    
    std::println("{}", symbol_of(op_add));
  }
  // ::operator*
  {
    constexpr info r_mul = ^^operator*;
    constexpr operators op_mul = operator_of(r_mul);
    
    std::println("{}", symbol_of(op_mul));
  }
}
```
```{style=planetext}
==
+
*
```

`std`名前空間の演算子はすべてアドレス取得可能な関数ではないため、映象を取得できるかどうか、取得した際に何が得られるのかは未規定です。そのため、ここでの関数で使用できるかは分かりません。

演算子の映象を取得できるのはオーバーロード可能なものに限定されるため、そうでないもの（例えば`^^`）は取得できず、`meta::operators`列挙型にも対応する列挙子や演算子文字列は定義されていません。

## 識別子名の取得

これらの関数は、映象からその表現しているものがもつ名前を取得するものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool has_identifier(info r);

  consteval string_view identifier_of(info r);
  consteval u8string_view u8identifier_of(info r);

  consteval string_view display_string_of(info r);
  consteval u8string_view u8display_string_of(info r);

  consteval source_location source_location_of(info r);
}
```

> `meta::has_identifier(r)`

`meta::has_identifier(r)`は`r`が表現しているものが名前を持っている場合に`true`を返す関数です。この関数は主に、後続の`meta::identifier_of()`で名前文字列を取得できるかどうかを判定するのに使用します。

ここでの名前とは規格内で識別子（identifier）と呼ばれているもので、主に何らかの宣言によって導入される識別子が対象です。

何らかの宣言に対して付加された規格上の識別子ではないもの以外でも、次のものに対しては`false`を返します

- 名前のついていないもの
- テンプレートの特殊化
    - `std::vector`に対して`std::vector<int>`など
    - クラス、関数、変数、エイリアスすべて
- CV修飾の付加された型名
- コンストラクタ、デストラクタ、演算子オーバーロード、変換関数
- 複数の名前を持つ関数引数
- パラメータパック展開によって導入された変数や引数
- 構造化束縛宣言のパック導入によって導入された構造化束縛（パック名）

```cpp
static_assert(has_identifier(^^std));
// グローバル名前空間は名前がない
static_assert(has_identifier(^^::) == false);

static_assert(has_identifier(^^int) == false);
// CV修飾付きの型はfalse
static_assert(has_identifier(^^const int) == false);
static_assert(has_identifier(^^int volatile) == false);

// テンプレートはtrue
static_assert(has_identifier(^^std::vector));
// テンプレートの特殊化はfalse
static_assert(has_identifier(^^std::vector<int>) == false);

template<typename... Ts>
void example(Ts... pack) {
  constexpr auto r = ^^Ts...[0];  // ok、型の映象
  static_assert(has_identifier(r) == false);
}

int main() {
  example(0, 1);
}
```
```cpp
void f(int);

constexpr auto r = parameters_of(^^f)[0];

// 名前がない
static_assert(has_identifier(r) == false);

void f(int a);

static_assert(has_identifier(r));

void f(int a);

// 名前は単一
static_assert(has_identifier(r));

void poison() {
  void f(int b);
}

// 名前が複数
static_assert(has_identifier(r) == false);
```

> `meta::identifier_of(r)`  
> `meta::u8identifier_of(r)`

`meta::identifier_of(r)`は`r`が表現するものの名前の文字列を返します。`meta::u8identifier_of()`の場合は名前の文字列はUTF-8エンコーディングで返されます。どちらの場合も、戻り値型は`std::(u8)string_view`ですが、null終端されていることが保証されています。

この関数が返す名前については`meta::has_identifier()`と一貫しており、`meta::has_identifier(r)`が`false`となるようなものの名前を取得できません。

`meta::has_identifier(r)`が`false`を返す場合、あるいは`r`の識別子が指定のエンコーディングで表現可能ではない場合、この関数はエラーになります。

```cpp
int main() {
  int local = 0;

  std::println("{}", identifier_of(^^std));
  std::println("{}", identifier_of(^^std::vector));
  std::println("{}", identifier_of(^^local));
}
```
```{style=planetext}
std
vector
local
```

> `meta::display_string_of(r)`  
> `meta::u8display_string_of(r)`

これらの関数も`r`の表現するものの名前文字列を返す関数です。ただし、どのような文字列を返すのかは実装定義とされており、「可能であれば表現される構成要素を識別するのに適した文字列を返すべき」ことが推奨されています。

```cpp
int main() {
  int local = 0;

  std::println("{}", display_string_of(^^std));
  std::println("{}", display_string_of(^^std::vector));
  std::println("{}", display_string_of(^^local));
}
```

GCC17（執筆時点での開発版）での出力例

```{style=planetext}
std
template<class, class> class std::vector
local
```

この関数には`meta::has_identifier()`によるような制限が無いため、`meta::identifier_of()`では取得できないものにも使用できる可能性があります。ただしこれも実装定義です。

```cpp
void f(int a);
void f(int b);

int main() {
  std::println("{}", display_string_of(^^::));
  std::println("{}", display_string_of(^^const int volatile));
  std::println("{}", display_string_of(^^std::vector<int>));
  std::println("{}", display_string_of(parameters_of(^^f)[0]));
}
```
GCC17（執筆時点での開発版）での出力例

```{style=planetext}
::
const volatile int
std::vector<int>
<parameter a of void f(int)>
```

`meta::identifier_of()`（`meta::has_identifier()`）の制限や、この`meta::display_string_of()`の存在などの理由は、識別子の名前を文字列として表示するということがそれほど簡単ではないことによります。

例えば、ある名前を表示するときにそのスコープをどこまで表示すべきか（ローカル変数やクラスメンバにその親の関数やクラスのスコープを付加すべきか？）や、`const`の位置（`const int` vs `int const`）など、名前文字列の取得にはそれぞれのプログラマが調整したくなるような項目が多数あります。

このような名前のフォーマットの正規化の問題を回避するために、`meta::identifier_of()`は最低限の名前（曖昧さのない識別子のみ）を取得するための関数として用意されており、`meta::display_string_of()`は映象が何を表現しているのかを判別可能な文字列を取得するための関数として用意されています。

> `meta::source_location_of(r)`

`meta::source_location_of(r)`は`r`が表現する対象のソースコード位置情報を`std::source_location`型の値で返す関数です。

ただし、`r`が次のいずれかのものを表現している場合、空のソースコード情報を返します

- クラス型・列挙型以外の型（組み込み型や配列型）
- グローバル名前空間
- データメンバ記述

これに該当しない場合でも、この関数が返す`std::source_location`の値は実装定義とされており、「`r`が評価コンテキストから到達可能な定義を持つエンティティを表す場合、定義に対応する値を返すべき」ことが推奨されています。とはいえおそらく、突拍子もない値を返したりはしないはずで、行数や列数のカウントや関数名などが多少異なる程度だとは思われます。

```cpp
void f();

struct S {};

int main() {
  {
    constexpr auto loc = source_location_of(^^f);
    std::println("{}:{}", loc.line(), loc.column());
  }
  {
    constexpr auto loc = source_location_of(^^S);
    std::println("{}:{}", loc.line(), loc.column());
  }
  {
    constexpr auto loc = source_location_of(^^std::vector);
    std::println("{}:{}", loc.line(), loc.column());
  }
}
```

GCC17（執筆時点での開発版）での出力例

```{style=planetext}
10:6
12:8
3270:36
```

## エイリアスの解除

掬映式による映象の取得時などにはエイリアスとそれが指すものの区別がされているため、映象はエイリアスそのものを表現することができます。しかし、`meta::info`として処理する場合は逆にエイリアスとそれが指すものを統一的に扱いたい場合も多いため、簡単にエイリアスを解除する方法が用意されています。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval info dealias(info r);
}
```

この関数は、`r`に応じて次のいずれかの映象を返します

- `r`が何らかのエイリアスを表現している場合: そのエイリアスをすべて辿った先にある非エイリアスなものの映象
- それ以外の場合: `r`

この関数は`r`が非エイリアスの映象である場合にもエラーにならずに`r`をそのまま返します。そして、`r`がエイリアスを表現している場合はそのエイリアスを再帰的にすべて解除したものの映象を返します。

```cpp
using X = int;
using Y = X;

// エイリアスとその先の型の映象は異なるもの
static_assert(^^Y != ^^int);

static_assert(dealias(^^int) == ^^int);
static_assert(dealias(^^X) == ^^int);
static_assert(dealias(^^Y) == ^^int);
```

この関数が返すものは規格用語でいうと、`r`が表現するエンティティに対してその基礎となるエンティティ（underlying entity）の映象であり、エンティティとその基礎となるエンティティが異なるものをエイリアスとして処理します。C++26時点ではそのようなエイリアスは次の3つです

- 型エイリアス
- 名前空間エイリアス
- エイリアステンプレートの特殊化

他にエイリアスとして呼ばれることがあるもの（参照やポインタ、構造化束縛など）はこの関数の対象のエイリアスではありません。

リフレクション機能においては型とそのエイリアスは区別されていますが、型を取り扱うメタ関数では利便性のために内部的に`meta::dealias()`をしたうえで処理するものがあります（しないものもあります）。

### インスタンス化のトリガー

この章で紹介するメタ関数の中には、扱う映象が表現するクラスの完全性の影響を受けるセマンティクスを持つものがいくつかあります。そのような関数においては、`meta::dealias(r)`が到達可能な定義を持つクラステンプレートの特殊化を表現する映象`r`に対して、そのクラステンプレートの特殊化は暗黙的にインスタンス化されます。

これは`meta::dealias(r)`を使用すると常に`r`が表現するクラステンプレートのインスタンス化が引き起こされるという意味ではなく、型の完全性が重要になるようなメタ関数においては、それがエイリアス経由であろうと、関連するテンプレートの特殊化のインスタンス化が発生するということです。

```cpp
template<class T>
struct X {
  T mem;
};

static_assert(size_of(^^X<int>) == sizeof(int));  // X<int>はインスタンス化される
```

このことは`meta::dealias()`とは直接関係ないのですが、そのようなメタ関数ではおそらくほぼ確実に`meta::dealias()`が使用されることになるので、ここで言及しておきます。

## 映象に対するクエリ

`meta::info`型は不透明型であり、その外側からでは映象の中身がどうなっているのか、何を表現しているのかを知ることはできません。そのため、映象の状態について詳細なクエリを行う関数が多数整備されています。

### 映象の変換

これらの関数は、映象をその中身に応じて別の映象へ変換するものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval info type_of(info r);
  consteval info object_of(info r);
  consteval info constant_of(info r);
}
```

> `meta::type_of(r)`

`meta::type_of(r)`は`r`の表現するものの型を表現する映象を返します。

```cpp
void f(int);

consteval void example() {
  int n = 0;

  auto r1 = type_of(^^n);   // ok、int型の映象
  auto r2 = type_of(^^f);   // ok、void(int)型の映象
  auto r3 = type_of(^^r2);  // ok、meta::info型の映象
}
```

この関数は`r`が次のいずれかのものを表現していない場合にエラーになります

- 値
- アノテーション
- オブジェクト
- 変数
- 関数
    - その型に推定されていないプレースホルダ型を含まない
    - コンストラクタかデストラクタではない
- 列挙子
- 非静的メンバ変数
- 無名ビットフィールド
- 直接の基底クラス関係
- データメンバ記述
- 関数引数

この関数はこのいずれかに該当するものに対して、その型の映象を返します。

型自体は型を持たないため、型の映象に対してもエラーになります。また、構造化束縛も含まれません。

```cpp
type_of(^^int); // ng
```

> `meta::object_of(r)`

`meta::object_of(r)`は、変数や参照の映象からそれらが示すオブジェクトの映象を取得する関数です。

この関数は`r`に応じて次のいずれかの映象を返します

- `r`がオブジェクトを表現している場合: `r`
- `r`が参照を表現している場合: その参照が指すオブジェクトの映象
- `r`が変数を表現している場合: その変数によって宣言されたオブジェクトの映象

この関数は、`r`が次のいずれかを表現する映象ではない場合にエラーになります

- 静的ストレージに配置されたオブジェクト
- 静的ストレージに配置されたオブジェクトを宣言または参照する変数。ただし、その変数が参照`R`である場合は次のいずれかを満たす
    - `R`は定数式で使用可能
    - `R`の生存期間は現在評価中の定数式内で開始されている

この関数の返す事の出来るオブジェクトとは、静的ストレージに配置されたものでなくてはなりません。

```cpp
int x = 0;
int& y = x;

static_assert(^^x != ^^y);  // それぞれ異なる変数の映象
static_assert(object_of(^^x) == object_of(^^y));  // 同じオブジェクトを指している

void example() {
  constexpr int n = 0;
  constexpr auto r = object_of(^^n);  // ng、ローカル変数
}
```

> `meta::constant_of(r)`

`meta::constant_of(r)`は`r`が定数値や定数式で使用可能オブジェクトなどを表現している場合にその定数値の映象を取得する関数です。

この関数は`r`に応じて次のいずれかのものを表現する映象を返します

- `r`がアノテーションを表現している場合: そのアノテーションの値
- `r`の表現しているものの型が配列型である場合: `r`が表現する配列を静的ストレージに配置したもの
    - `meta::reflect_constant_array()`による
- `r`の表現しているものの型が関数型である場合: その関数
    - `meta::reflect_function()`による
- `r`が何らかの定数値（オブジェクト）: その定数値（オブジェクト）の値
    - `meta::reflect_constant()`による

この関数は`r`が上記いずれのものにも該当しない場合にエラーになります。

これは例えば定数変数などの定数を表す変数等の映象からその定数値を取りだすのに使用でき、この関数の戻り値はそのような定数値を直接保持した映象になります。

```cpp
constexpr int x = 10;
constexpr int y = 10;

static_assert(^^x != ^^y);
static_assert(constant_of(^^x) == constant_of(^^y));
```

### クラスメンバのアクセス範囲

これらの関数は、クラスメンバの映象に対してそのアクセス範囲の判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_public(info r);
  consteval bool is_protected(info r);
  consteval bool is_private(info r);
}
```

`r`がクラスメンバまたは無名のビットフィールドを表現するものであるとき、これらの関数は次の場合に`true`を返します

- `meta::is_public(r)`: そのアクセス範囲が`public`
- `meta::is_protected(r)`: そのアクセス範囲が`protected`
- `meta::is_private(r)`: そのアクセス範囲が`private`

いずれにも該当しない場合は`false`を返します。

`r`がクラスメンバではないようなものを表現していても、エラーにはならず単に`false`を返します。これは、`meta::info`を受け取って何らかの判定を行った結果の`bool`値を返すクエリ関数に共通の動作でもあります。

```cpp
struct S {
  int m_;

protected:
  void f() {}

private:
  int n_;

  void example() {
    static_assert(is_public(^^m_));
    static_assert(is_protected(^^f));
    static_assert(is_private(^^n_));
  }
};
```

### 仮想関数

これらの関数はクラスの仮想関数に関連するプロパティの判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_virtual(info r);
  consteval bool is_pure_virtual(info r);
  consteval bool is_override(info r);
  consteval bool is_final(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_virtual(r)`: 次のいずれかの場合
    - `r`が仮想関数を表現している
    - `r`が、`B`が`D`の仮想基底クラスであるような直接の基底クラス関係`(D, B)`を表現している
- `meta::is_pure_virtual(r)`: `r`が純粋仮想関数を表現している
- `meta::is_override(r)`: `r`が他の関数をオーバーライドしているメンバ関数を表現している
- `meta::is_final(r)`: `r`が`final`クラスもしくは`final`メンバ関数を表現している

これらの関数は、仮想メンバ関数についてだけでなく、クラスそのものについても名前に応じた判定を行う場合があります。

```cpp
struct B {
  virtual void f() = 0;
};

struct D final : B {
  void f() override {}
};

static_assert(is_virtual(^^D::f));
static_assert(is_pure_virtual(^^B::f));
static_assert(is_override(^^D::f));
static_assert(is_final(^^D));
```

### 関数のプロパティ

これらの関数は、関数に対して指定可能なプロパティの判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_deleted(info r);
  consteval bool is_defaulted(info r);
  consteval bool is_user_provided(info r);
  consteval bool is_user_declared(info r);
  consteval bool is_explicit(info r);
  consteval bool is_noexcept(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_deleted(r)`: `r`が削除された関数を表現している場合
- `meta::is_defaulted(r)`: `r`がデフォルト指定された関数を表現している場合
- `meta::is_user_provided(r)`: `r`がユーザーによって提供された関数を表現している場合
- `meta::is_user_declared(r)`: `r`がユーザーによって宣言された関数を表現している場合
- `meta::is_explicit(r)`: `r`が`explicit`指定されたメンバ関数を表現している場合 
- `meta::is_noexcept(r)`: 次のいずれかの場合
    - `r`が`noexcept`な関数型を表現している
    - `r`が例外を送出しない例外指定をもつ関数を表現している

`meta::is_explicit()`と`meta::is_noexcept()`の場合、それぞれの条件を満たしていても、それが関数テンプレートであるならば`false`を返します。これは、`noexcept(bool)`や`explicit(bool)`などのように、テンプレートが特殊化された時でないと取得できないプロパティである可能性があるためです。

```cpp
void f() = delete;

struct S {
  auto operator<=>(const S&) const = default;

  bool operator==(const S&) const { return true; }

  explicit operator int() const { return 0; }
};

static_assert(is_deleted(^^f));
static_assert(is_defaulted(^^S::operator<=>));
static_assert(is_user_provided(^^S::operator==));
static_assert(is_user_declared(^^S::operator==));
static_assert(is_explicit(^^S::operator int));
static_assert(is_noexcept(^^S::operator<=>));
```

`meta::is_user_provided()`と`meta::is_user_declared()`の違いは主に特殊メンバ関数の扱いにあります。基本的にコードに何かしらの形で書かれる関数はすべてuser declaredであり、定義まで書かれていればuser providedですが、暗黙的に提供される特殊メンバ関数のようにコードに表れないが定義されているものはuser declaredでもuser providedでもありません。

```cpp
void f() = delete;
void g();

struct S {
  auto operator<=>(const S&) const = default;
};

// 削除された関数はuser_providedではない
static_assert(is_user_provided(^^f) == false);
static_assert(is_user_declared(^^f));

// 通常の関数はuser_providedでありuser_declared
static_assert(is_user_provided(^^g));
static_assert(is_user_declared(^^g));

// default実装の関数はuser_providedではない
static_assert(is_user_provided(^^S::operator<=>) == false);
static_assert(is_user_declared(^^S::operator<=>));

// Sのデストラクタは暗黙的に定義されている
static_assert(is_user_provided(^^S::~S) == false);
static_assert(is_user_declared(^^S::~S) == false);
```

### 映象種別の判定

これらの関数は、映象が表現しているものについて特定の判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_bit_field(info r);
  consteval bool is_enumerator(info r);
  consteval bool is_annotation(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_bit_field(r)`: 次のいずれかの場合
    - `r`がビットフィールドを表現している
    - `r`がビットフィールド幅指定のあるデータメンバ記述を表現している
- `meta::is_enumerator(r)`: `r`が列挙子を表現している
- `meta::is_annotation(r)`: `r`がアノテーションを表現している

```cpp
struct [[=0]] S {
  int bit:2;
};

enum class E {
  A = 0,
};

static_assert(is_bit_field(^^S::bit));
static_assert(is_enumerator(^^E::A));
static_assert(is_annotation(annotations_of(^^S)[0]));
```

データメンバ記述については後の`meta::define_aggregate()`の章で説明します。

### CV/参照修飾

これらの関数は、型がCV修飾や参照修飾などの有無を判定します。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_const(info r);
  consteval bool is_volatile(info r);
  consteval bool is_mutable_member(info r);
  consteval bool is_lvalue_reference_qualified(info r);
  consteval bool is_rvalue_reference_qualified(info r);
}
```

`T`を`meta::type_of(r)`がエラーにならない場合は`meta::type_of(r)`、それ以外の場合は`dealias(r)`として、これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_const(r)`: 次のいずれかの場合
    - `T`が`const`型を表現している
    - `T`が`const`修飾された関数型を表現している
- `meta::is_volatile(r)`: 次のいずれかの場合
    - `T`が`volatile`型を表現している
    - `T`が`volatile`修飾された関数型を表現している
- `meta::is_mutable_member(r)`: `r`が`mutable`指定された非静的メンバ変数を表現している
- `meta::is_lvalue_reference_qualified(r)`: `T`が左辺値参照修飾された関数型を表現している
- `meta::is_rvalue_reference_qualified(r)`: `T`が右辺値参照修飾された関数型を表現している

```cpp
struct S {
  mutable int m;

  void f() const volatile;
  void g() &;
  void h() &&;
};

static_assert(is_const(^^S::f));
static_assert(is_volatile(^^S::f));
static_assert(is_mutable_member(^^S::m));
static_assert(is_lvalue_reference_qualified(^^S::g));
static_assert(is_rvalue_reference_qualified(^^S::h));
```

参照修飾の注意点は、参照型は参照型であって参照修飾された型ではない点です。

```cpp
static_assert(is_lvalue_reference_qualified(^^int&) == false);
static_assert(is_lvalue_reference_qualified(^^void(int) &));
```

### ストレージ情報

これらの関数は、変数のストレージ（記憶域期間）に関する判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool has_static_storage_duration(info r);
  consteval bool has_thread_storage_duration(info r);
  consteval bool has_automatic_storage_duration(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::has_static_storage_duration(r)`: `r`が静的ストレージに配置された変数・オブジェクトを表現している
- `meta::has_thread_storage_duration(r)`: `r`がスレッドローカルストレージに配置された変数・オブジェクトを表現している
- `meta::has_automatic_storage_duration(r)`: `r`がローカル変数・オブジェクトを表現している

```cpp
int global;
thread_local int thread;

void example() {
  int local;
  static int local_static;

  static_assert(has_static_storage_duration(^^global));
  static_assert(has_thread_storage_duration(^^thread));
  static_assert(has_automatic_storage_duration(^^local));

  static_assert(has_static_storage_duration(^^local_static));
  static_assert(has_automatic_storage_duration(^^local_static) == false);
}
```

C++26時点では、動的ストレージ（ヒープ）に配置された変数やオブジェクトを表現する映象を取得する手段が無いため、`meta::has_dynamic_storage_duration()`のような関数は用意されていません。

### リンケージ

これらの関数は、リンケージを持つもののリンケージの判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool has_internal_linkage(info r);
  consteval bool has_module_linkage(info r);
  consteval bool has_external_linkage(info r);
  consteval bool has_c_language_linkage(info r);
  consteval bool has_linkage(info r);
}
```

リンケージを持つものとは、変数・関数・型・テンプレート・名前空間のいずれかです。

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::has_internal_linkage(r)`: `r`が内部リンケージを持つものを表現している
- `meta::has_module_linkage(r)`: `r`がモジュールリンケージを持つものを表現している
- `meta::has_external_linkage(r)`: `r`が外部リンケージを持つものを表現している
- `meta::has_c_language_linkage(r)`: `r`がC言語リンケージを持つものを表現している
- `meta::has_linkage(r)`: `r`が何かしらのリンケージを持つものを表現している

```cpp
static void f();
extern void g();
extern "C" void h();

void example() {
  int local;

  static_assert(has_internal_linkage(^^f));
  static_assert(has_external_linkage(^^g));
  static_assert(has_c_language_linkage(^^h));
  static_assert(has_linkage(^^local) == false);
}
```

モジュールリンケージはモジュール内部で`export`されていないものがデフォルトで持つリンケージです。

```cpp
module;
#include <meta>
export module M;

using namespace std::meta;

export void f();
void g();

static_assert(has_external_linkage(^^f));
static_assert(has_module_linkage(^^g));
```

### 型の完全性

これらの関数は、型の完全性に関する判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_complete_type(info r);
  consteval bool is_enumerable_type(info r);
}
```

> `meta::is_complete_type(r)`

この関数は次の両方を満たす場合に`true`を返し、そうではない場合に`false`を返します

- `meta::is_type(r)`が`true`
- `meta::is_complete_type(r)`の呼び出しにおける評価コンテキスト内のどこかで`meta::dealias(r)`が表現する型が不完全型ではなくなる

```cpp
struct S;
struct U{};

static_assert(is_complete_type(^^S) == false);
static_assert(is_complete_type(^^U));
```

2つめの条件が少し複雑な言い回しになっているのは、同じ定数式内で後述の`meta::define_aggregate()`と一緒に呼び出された場合についてを考慮したものです。すなわち、この関数は呼び出し地点のソースコード上の位置に基づいて型の完全性を判定するのではなく、コンパイル時の定数式内で呼び出されたタイミングに応じた判定を行います。

> `meta::is_enumerable_type(r)`

この関数は、`meta::dealias(r)`が評価コンテキスト内のどこかで列挙可能な型を表現している場合に`true`を返し、そうではない場合に`false`を返します。

型`T`が評価コンテキスト内のある点`P`から列挙可能であるのは次のどちらかの場合です

- `T`が`P`において完全型である
- `T`が宣言`D`によって定義される列挙型であり、`D`が`P`から到達可能であるが`P`が`D`の列挙指定子内には表れない

関数名からすると列挙型の判定を行うようにも見えますが、ここでの列挙可能（enumerable）とはその型の構成要素（メンバや列挙子）をメタ関数経由で列挙できる状態の事を言います。

クラス型と列挙型いずれにおいても完全型（定義が完了している状態）であれば列挙可能です。2つ目の条件は、列挙型の定義内で列挙子の初期化子として使用された場合を弾くための条件で、列挙型の定義内ではその列挙型は列挙可能ではありません。

```cpp
class S;
enum class E;

// まだどちらも不完全型
static_assert(is_enumerable_type(^^S) == false);
static_assert(is_enumerable_type(^^E) == false);

class S {
  void mfn() {
    // メンバ関数内では完全型
    static_assert(is_enumerable_type(^^S));
  }

  // クラス定義内ではまだ不完全型
  static_assert(!is_enumerable_type(^^S));
};

// Sは完全型（列挙可能）
static_assert(is_enumerable_type(^^S));

enum class E {
  // ここではEは列挙可能ではない
  A = is_enumerable_type(^^E) ? 1 : 2
};

// Eは列挙可能
static_assert(is_enumerable_type(^^E));
static_assert(static_cast<int>(E::A) == 2);
```

この列挙可能性は、後述する`meta::members_of()`などの構成要素の列挙を行う関数において重要になります。

### エンティティ種別

これらの関数は、映象が表現するエンティティの判定を行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_variable(info r);
  consteval bool is_type(info r);
  consteval bool is_namespace(info r);
  consteval bool is_type_alias(info r);
  consteval bool is_namespace_alias(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_variable(r)`: `r`が変数を表現している
- `meta::is_type(r)`: `r`が型を表現している
- `meta::is_namespace(r)`: `r`が名前空間を表現している
- `meta::is_type_alias(r)`: `r`が型エイリアスを表現している
- `meta::is_namespace_alias(r)`: `r`が名前空間エイリアスを表現している

```cpp
int g;
using I = int;

static_assert(is_variable(^^g));
static_assert(is_type(^^int));
static_assert(is_namespace(^^::));
static_assert(is_type_alias(^^I));
static_assert(is_namespace_alias(^^std::views));
```

`meta::is_type()`と`meta::is_namespace()`はそれぞれ型・名前空間のエイリアスに対してエイリアスを解除して判定を行います。

```cpp
using I = int;
namespace NS = std;

static_assert(is_type(^^I));
static_assert(is_namespace(^^NS));
```

`meta::is_type_alias()`ではエイリアステンプレートの特殊化もエイリアスとして扱われますが、特殊化前のエイリアステンプレートはテンプレートではあるもののエイリアスではありません。

```cpp
template<typename T>
using vec = std::vector<T>;

static_assert(is_type_alias(^^vec) == false);
static_assert(is_type_alias(^^vec<int>));
```

### 関数種別

これらの関数は、何らかの関数を表現する映象について、より詳細な関数種別の判定を行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_function(info r);
  consteval bool is_conversion_function(info r);
  consteval bool is_operator_function(info r);
  consteval bool is_literal_operator(info r);
  consteval bool is_special_member_function(info r);
  consteval bool is_constructor(info r);
  consteval bool is_default_constructor(info r);
  consteval bool is_copy_constructor(info r);
  consteval bool is_move_constructor(info r);
  consteval bool is_assignment(info r);
  consteval bool is_copy_assignment(info r);
  consteval bool is_move_assignment(info r);
  consteval bool is_destructor(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_function(r)`: `r`が関数を表現している
- `meta::is_conversion_function(r)`: `r`が変換関数を表現している
- `meta::is_operator_function(r)`: `r`が演算子関数を表現している
- `meta::is_literal_operator(r)`: `r`がリテラル演算子関数を表現している
- `meta::is_special_member_function(r)`: `r`が特殊メンバ関数を表現している
- `meta::is_constructor(r)`: `r`がコンストラクタを表現している
- `meta::is_default_constructor(r)`: `r`がデフォルトコンストラクタを表現している
- `meta::is_copy_constructor(r)`: `r`がコピーコンストラクタを表現している
- `meta::is_move_constructor(r)`: `r`がムーブコンストラクタを表現している
- `meta::is_assignment(r)`: `r`が代入演算子を表現している
- `meta::is_copy_assignment(r)`: `r`がコピー代入演算子を表現している
- `meta::is_move_assignment(r)`: `r`がムーブ代入演算子を表現している
- `meta::is_destructor(r)`: `r`がデストラクタを表現している

```cpp
void f();

struct S {
  operator int();

  bool operator==(const S&) const = default;
};

S operator""_S(unsigned long long);

static_assert(is_function(^^f));
static_assert(is_conversion_function(^^S::operator int));
static_assert(is_operator_function(^^S::operator==));
static_assert(is_literal_operator(^^operator""_S));
static_assert(is_special_member_function(^^S::~S));
static_assert(is_destructor(^^S::~S));
```

デストラクタ以外の特殊メンバ関数はオーバーロードされているため掬映式によって取得することができません。コンストラクタや代入演算子の判定を行う残りの関数は、後述のメンバ列挙関数の使用時にそれらを判定するために使用できます。

```cpp
struct S {};

consteval void example() {
  for (info r_mem : members_of(^^S, access_context::current())) {
    if (is_constructor(r_mem)) {
      // コンストラクタを選別する
      ...
    }
  }
}
```

### テンプレート

これらの関数は、テンプレートとその種別の判定を行います。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_template(info r);
  consteval bool is_function_template(info r);
  consteval bool is_variable_template(info r);
  consteval bool is_class_template(info r);
  consteval bool is_alias_template(info r);
  consteval bool is_conversion_function_template(info r);
  consteval bool is_operator_function_template(info r);
  consteval bool is_literal_operator_template(info r);
  consteval bool is_constructor_template(info r);
  consteval bool is_concept(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_template(r)`: `r`がテンプレートを表現している場合
- `meta::is_function_template(r)`: `r`が関数テンプレートを表現している場合
- `meta::is_variable_template(r)`: `r`が変数テンプレートを表現している場合
- `meta::is_class_template(r)`: `r`がクラステンプレートを表現している場合
- `meta::is_alias_template(r)`: `r`がエイリアステンプレートを表現している場合
- `meta::is_conversion_function_template(r)`: `r`が変換関数テンプレートを表現している場合
- `meta::is_operator_function_template(r)`: `r`が演算子関数テンプレートを表現している場合
- `meta::is_literal_operator_template(r)`: `r`がリテラル演算子テンプレートを表現している場合
- `meta::is_constructor_template(r)`: `r`がコンストラクタテンプレートを表現している場合
- `meta::is_concept(r)`: `r`がコンセプトを表現している場合

`meta::is_template()`の判定するテンプレートとは、関数テンプレート・クラステンプレート・変数テンプレート・エイリアステンプレート・コンセプトのいずれかです。また、テンプレートの特殊化はテンプレートではありません。

```cpp
template<typename T>
void f();

template<typename T>
struct S;

template<typename T>
using A = T;

template<typename T>
constexpr int V = 0;

template<typename T>
concept C = true;

static_assert(is_template(^^f));
static_assert(is_template(^^S));
static_assert(is_template(^^A));
static_assert(is_template(^^V));
static_assert(is_template(^^C));

static_assert(is_template(^^f<int>) == false);
static_assert(is_template(^^A<int>) == false);

static_assert(is_function_template(^^f));
static_assert(is_variable_template(^^V));
static_assert(is_class_template(^^S));
static_assert(is_alias_template(^^A));
static_assert(is_concept(^^C));

struct U {
  template<typename T>
  void operator+(T) const;
};

template<char... S>
U operator""_U();

static_assert(is_operator_function_template(^^U::operator+));
static_assert(is_literal_operator_template(^^operator""_U));
```

テンプレート型変換演算子とコンストラクタテンプレートは直接掬映する方法が無く、それらの映象はメンバの列挙を通してのみ取得することができます。

### 変数ではないもの

これらの関数は、映象が表現する変数ではないもの（値・オブジェクト・構造化束縛）についての判定を行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_value(info r);
  consteval bool is_object(info r);
  consteval bool is_structured_binding(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_value(r)`: `r`が値（定数値）を表現している場合
- `meta::is_object(r)`: `r`がオブジェクトを表現している場合
- `meta::is_structured_binding(r)`: `r`が構造化束縛を表現している場合

映象においては、変数と定数値とオブジェクトが明確に区別されています。

```cpp
constexpr int N = 0;

static_assert(is_variable(^^N));
static_assert(is_value(^^N) == false);
static_assert(is_object(^^N) == false);
```

変数の映象から定数値の映象を得るには`meta::constant_of()`を使用し、オブジェクトの映象を得るには`meta::object_of()`を使用します。

```cpp
constexpr int N = 0;

static_assert(is_value(constant_of(^^N)));
static_assert(is_object(object_of(^^N)));
```

また、後述の`meta::reflect_constant()`や`meta::reflect_object()`などは式からそれぞれ定数値とオブジェクトの映象を取得することができます。

```cpp
constexpr int N = 0;

static_assert(is_value(reflect_constant(10)));
static_assert(is_object(reflect_object(N)));
```

変数とオブジェクトと値の違いは後のセクションで詳述します。

`meta::is_structured_binding()`はそのままですが、構造化束縛もまた変数ではありません。

```cpp
auto f() -> std::tuple<int, double> {
  return {0, 1.0};
}

const auto [a, b] = f();

static_assert(is_variable(^^a) == false);
static_assert(is_structured_binding(^^a));
```

### メンバ

これらの関数は、クラスのサブオブジェクトや名前空間のメンバについての判定を行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_class_member(info r);
  consteval bool is_namespace_member(info r);
  consteval bool is_nonstatic_data_member(info r);
  consteval bool is_static_member(info r);
  consteval bool is_base(info r);
  consteval bool has_default_member_initializer(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_class_member(r)`: `r`がクラスのメンバを表現している
- `meta::is_namespace_member(r)`: `r`が名前空間のメンバを表現している
- `meta::is_nonstatic_data_member(r)`: `r`がクラスの非静的メンバ変数を表現している
- `meta::is_static_member(r)`: `r`がクラスの静的メンバを表現している
- `meta::is_base(r)`: `r`が直接の基底クラス関係を表現している
- `meta::has_default_member_initializer(r)`: `r`がデフォルトメンバ初期化子を持つクラスの非静的メンバ変数を表現している

```cpp
namespace NS {
  struct S {
    int m;
    int n = 0;

    static constexpr int N = 0;
  };
}

static_assert(is_class_member(^^NS::S::m));
static_assert(is_namespace_member(^^NS::S));
static_assert(is_nonstatic_data_member(^^NS::S::m));
static_assert(is_static_member(^^NS::S::N));
static_assert(has_default_member_initializer(^^NS::S::n));
```

なお、名前空間の`static`なものに対しては`meta::is_static_member()`は`false`を返します。

```cpp
namespace NS {
  static int N = 0;
}

static_assert(is_static_member(^^NS::N) == false);
```

`meta::is_base(r)`が`true`となるような映象は、後述の`meta::bases_of()`で取得できるものです。

### 親のスコープ 

これらの関数は、あるスコープの親のスコープに関するクエリを行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool has_parent(info r);
  consteval info parent_of(info r);
}
```

> `meta::has_parent(r)`

この関数は`r`が表現するものに応じて次のように結果を返します

- `r`がグローバル名前空間を表現している場合: `false`
- `r`がC言語リンケージを持つものを表現している場合: `false`
- `r`がC++言語リンケージ以外の言語リンケージ（C言語リンケージでもなく）を表現している場合: 実装定義の値
- `r`がクラス型でも列挙型でもない型を表現している場合: `false`
- `r`が何らかのエンティティを表現している場合: `true`
- `r`が直接の基底クラス関係を表現している場合: `true`
- それ以外の場合: `false`

`meta::has_parent(r)`は`r`が表現するものが何かしらの親となるものを持つかどうかを判定します。

```cpp
extern "C" void f();
void g();

struct S {
  int m;
};

int N;

static_assert(has_parent(^^::) == false);
static_assert(has_parent(^^f) == false);
static_assert(has_parent(^^int) == false);

static_assert(has_parent(^^g));
static_assert(has_parent(^^S));
static_assert(has_parent(^^S::m));
static_assert(has_parent(^^N));

void example() {
  int n;

  static_assert(has_parent(^^n));
}
```

グローバル名前空間そのものや組み込み型は親のスコープを持ちませんが、グローバル名前空間で宣言されているものやそのメンバはその宣言されているスコープが親のスコープになります。

C言語には名前空間が無いため、グローバル名前空間で宣言されていてもC言語リンケージを持つ関数はグローバル名前空間を親のスコープとはしません。

C/C++言語リンケージ以外の言語リンケージをサポートする処理系が存在するのかは分からないですが、存在する場合にそのような関数の映象に対してこの関数が何を返すかは実装定義とされます。

> `meta::parent_of(r)`

この関数は`r`が表現するものに応じて次のように結果を返します

- `r`が無名共用体の直接の非静的メンバ変数、もしくは無名共用体内で直接宣言された無名ビットフィールドを表現している場合: その最も内側の無名共用体の映象
- `r`が列挙子を表現している場合: 対応する列挙型の映象
- `r`が直接の基底クラス関係を表現している場合: その関係における派生クラスの映象

これら以外の場合、`E`を`r`が表現する宣言の配置されているスコープそのもの、もしくはそのスコープを包含するようなスコープのうち最も内側にあるスコープ、に対応するクラス・関数・名前空間のいずれかとして

- `E`が`consteval`ブロックのクロージャ型の関数呼び出し演算子である場合: `parent_of(parent_of(^^E))`
- それ以外の場合: `^^E`

この関数は、`meta::has_parent(r)`が`false`の場合にエラーになります。

`meta::parent_of(r)`は`r`が表現するものの親のスコープに当たるものの映象を返します。条件分岐が複雑ですが、通常ほとんどのものは上記条件の一番最後に該当すると思われます。

```cpp
void f();

namespace NS {
  int N;
}

struct S {
  int m;

  union {
    int a;
  };

  enum E {
    A = 0,
  };
};

static_assert(parent_of(^^f) == ^^::);
static_assert(parent_of(^^NS::N) == ^^NS);
static_assert(parent_of(^^S::m) == ^^S);

static_assert(parent_of(^^S::A) == ^^S::E);
static_assert(parent_of(^^S::a) != ^^S);

void example() {
  int n;
  static_assert(parent_of(^^n) == ^^example);

  {
    int m;
    static_assert(parent_of(^^m) == ^^example);
  }
}
```

他の条件は親のスコープに関するエッジケースをカバーするものです。

`consteval`ブロックの詳細は後述しますが、これは暗黙のラムダ式を導入するものであるため、この内部のものの親のスコープはそのような暗黙のラムダ式のスコープの外のスコープになります。

```cpp
struct S {
  consteval {
    int n = 0;

    static_assert(parent_of(^^n) == ^^S);
  }
};
```

### テンプレートの特殊化

これらの関数は、テンプレートの特殊化についてのクエリを行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool has_template_arguments(info r);

  consteval info template_of(info r);
  consteval vector<info> template_arguments_of(info r);
}
```

> `meta::has_template_arguments(r)`

この関数は、`r`が関数テンプレート・変数テンプレート・クラステンプレート・エイリアステンプレートの特殊化を表現している場合に`true`を返し、それ以外の場合に`false`を返します。

```cpp
template<typename T>
void f();

template<typename T>
struct S;

template<typename T>
using A = T;

template<typename T>
constexpr int V = 0;


static_assert(has_template_arguments(^^f<int>));
static_assert(has_template_arguments(^^S<int>));
static_assert(has_template_arguments(^^A<int>));
static_assert(has_template_arguments(^^V<int>));
```

コンセプトの特殊化はprvalueの`bool`定数値となるため、コンセプトの特殊化そのものを表現する映象を取得することはできません。

この関数は対象のものがテンプレート実引数を持っているかを判定します。仮引数を持っているか（特殊化前のテンプレートであるか）は`meta::is_template()`で判定できます。

> `meta::template_of(r)`  
> `meta::template_arguments_of(r)`

`meta::template_of(r)`は、`r`が表現するテンプレート特殊化に対応するテンプレート（特殊化前）の映象を返します。

`meta::template_arguments_of(r)`は、`r`が表現するテンプレート特殊化に指定されている、テンプレート実引数の映象の`std::vector`を返します。

あるテンプレート実引数`A`について、対応する戻り値の要素であるテンプレート実引数の映象は次のように決定されます

- `A`が型または型エイリアスである場合: `meta::dealias(^^A)`
- `A`がクラステンプレート・変数テンプレート・エイリアステンプレート・コンセプトテンプレートのいずれかである場合: `A`
- それ以外の場合: `A`は定数テンプレート実引数であり、対応するテンプレート仮引数を`P`とすると次のいずれか
    - `P`が参照型である場合: `A`が参照するオブジェクトまたは関数を表現する映象
    - `P`がクラス型である場合: 対応するテンプレート引数オブジェクトを表現する映象
    - それ以外の場合: `A`の値を表現する映象

戻り値の`std::vector<meta::info>`の順序は元のテンプレートにおけるテンプレート引数リストの宣言順になります。

どちらの関数も、`meta::has_template_arguments(r)`が`false`の場合にエラーになります。

```cpp
std::vector<int> v = {1, 2, 3};

static_assert(template_of(type_of(^^v)) == ^^std::vector);
static_assert(template_arguments_of(type_of(^^v))[0] == ^^int);
```

NTTPの場合

```cpp
struct S {
  int m;
};

template<int& r, S s, int N>
struct C {};

int N = 10;

consteval void example() {
  auto vec = template_arguments_of(^^C<N, S{42}, 1>);

  contract_assert(is_object(vec[0])); // ✔
  contract_assert(is_object(vec[1])); // ✔
  contract_assert(is_value(vec[2]));  // ✔

  contract_assert(vec[0] == object_of(^^N));  // ✔
  contract_assert(constant_of(vec[1]) == reflect_constant(S{42}));  // ✔
  contract_assert(constant_of(vec[2]) == reflect_constant(1));      // ✔
}

int main() {
  example();
}
```

### 関数の引数と戻り値型

これらの関数は、関数の引数と戻り値型についてのクエリを行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval vector<info> parameters_of(info r);
  consteval info variable_of(info r);
  consteval info return_type_of(info r);
}
```

> `meta::parameters_of(r)`

この関数は`r`に応じて次のいずれかの映象を返します

- `r`が関数`F`を表現している場合: `F`の宣言において現れる順序で、`F`の各仮引数の映象の`std::vector`
- `r`が関数型`T`を表現している場合: `T`の仮引数リストの各型の映象の`std::vector`
    - 順序はリストの宣言順

この関数は、`r`が関数の映象でも関数型の映象でもない場合にエラーになります。

```cpp
void f(int, double, char);

consteval void example() {
  {
    auto vec = parameters_of(^^f);

    contract_assert(vec.size() == 3); // ✔

    contract_assert(type_of(vec[0]) == ^^int);    // ✔
    contract_assert(type_of(vec[1]) == ^^double); // ✔
    contract_assert(type_of(vec[2]) == ^^char);   // ✔
  }
  {
    auto vec = parameters_of(^^void(int&, void*));
    
    contract_assert(vec.size() == 2); // ✔
    
    contract_assert(type_of(vec[0]) == ^^int&);   // ✔
    contract_assert(type_of(vec[1]) == ^^void*);  // ✔
  }
}

int main() {
  example();
}
```

> `meta::variable_of(r)`

この関数は、関数引数を表現する映象`r`に対して、その引数に対応する変数の映象を返します。

この関数は、次の条件の両方が満たされない場合にエラーになります

- `r`が関数`F`の仮引数を表現している
- 評価コンテキストが`F`の定義内部である

```cpp
void f(int n, double d) {
  constexpr info r = parameters_of(^^f)[0];

  // 関数引数の映象は変数の映象ではない
  contract_assert(is_variable(r) == false);     // ✔

  contract_assert(is_variable(variable_of(r))); // ✔

  constexpr auto r2 = variable_of(parameters_of(^^f)[1]); // ok、名前が無くても良い
}
```

関数の外部からその関数の引数の映象を取得できても、その変数の映象を取得することはできません。

```cpp
void f(int n);

int main() {
  constexpr auto r = variable_of(parameters_of(^^f)[0]); // ng
}
```

> `meta::return_type_of(r)`

この関数は、`r`が表現する関数または関数型の戻り値型の映象を返します。

この関数は、次のどちらかに該当しない場合にエラーになります

- `r`が関数を表現していて、`r`が推論されていないプレースホルダ型を含まない型を持つ
- `r`が関数型を表現している

```cpp
int f1();
void f2();

static_assert(return_type_of(^^f1) == ^^int);
static_assert(return_type_of(^^f2) == ^^void);
```

`auto`戻り値型で戻り値型推論が完了していない場合はエラーになります。

```cpp
auto f();
auto g() { return 1; }

return_type_of(^^f); // ng
static_assert(return_type_of(^^g) == ^^int);  // ok
```

### 関数引数種別

これらの関数は、関数の引数の種類を判定するものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_function_parameter(info r);
  consteval bool is_explicit_object_parameter(info r);
  consteval bool has_default_argument(info r);
  consteval bool is_vararg_function(info r);
}
```

これらの関数は次の場合に`true`を返し、そうでない場合は`false`を返します

- `meta::is_function_parameter(r)`: `r`が関数引数を表現している場合
- `meta::is_explicit_object_parameter(r)`: `r`が明示的オブジェクト引数である関数引数を表現している場合
- `meta::has_default_argument(r)`: `r`が関数`F`の引数`P`を表現している場合で、評価コンテキスト内から到達可能な`F`の宣言が`P`に対するデフォルト引数を提供している場合
- `meta::is_vararg_function(r)`: `r`がCの可変長引数である関数または関数型を表現している場合

```cpp
void f(int n = 0);

struct S {
  void f(this S self);
};

void g(...);

static_assert(is_function_parameter(parameters_of(^^f)[0]));
static_assert(is_explicit_object_parameter(parameters_of(^^S::f)[0]));
static_assert(has_default_argument(parameters_of(^^f)[0]));
static_assert(is_vararg_function(^^g));
```

`meta::is_vararg_function()`は可変長テンプレートな関数に対しては`false`を返します。

```cpp
void f(auto...);

static_assert(is_vararg_function(^^f) == false);
static_assert(is_vararg_function(^^f<int, int>) == false);
```

## スコープの識別

これらの関数は、呼び出された場所のスコープに関する映象を取得するものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval info current_function();
  consteval info current_class();
  consteval info current_namespace();
}
```

なお、この3つの関数はすべてアドレス取得可能な関数ではありません。

それぞれの関数の字句的な呼び出し地点の直近のスコープに対応する関数・クラス・名前空間の映象を`S`とすると、それぞれの関数は次のものを返します

- `meta::current_function()`: `S`
- `meta::current_class()`: 次のいずれか
    - `S`がクラスを表現している場合: `S`
    - `S`がメンバ関数を表現している場合: `meta::parent_of(S)`
- `meta::current_namespace()`: 次のいずれか
    - `S`が名前空間を表現している場合: `S`
    - それ以外の場合: `S`が表現するものを包含する最も内側の名前空間の映象

上2つの関数は次の場合にエラーになります

- `meta::current_function()`: `S`が関数を表現していない場合
- `meta::current_class()`: `S`がクラスまたはメンバ関数のどちらを表現するものでもない場合

なお、これらの関数の呼び出しはテンプレート内部において値依存（value-dependent）の式であり、呼び出しが評価されるのは対応するテンプレートのインスタンス化時です。

```cpp
void f() {
  static_assert(current_function() == ^^f);
  static_assert(current_namespace() == ^^::);

  {
    static_assert(current_function() == ^^f);
  }
}

static_assert(current_namespace() == ^^::);

namespace NS {

  static_assert(current_namespace() == ^^NS);
}

struct S {
  consteval {
    static_assert(current_class() == ^^S);
    static_assert(current_namespace() == ^^::);
  };

  void mf() {
    static_assert(current_class() == ^^S);
    static_assert(current_function() == ^^mf);
    static_assert(current_namespace() == ^^::);
  }
};
```

エラーになる例

```cpp
void f() {
  constexpr auto r = current_class(); // ng、クラス内部ではない
}

struct S {
  consteval {
    constexpr auto r = current_function(); // ng、関数内部ではない
  };
};

constexpr auto r1 = current_function();  // ng、関数内部ではない
constexpr auto r2 = current_class();     // ng、クラス内部ではない
```

`meta::current_namespace()`はどこで呼ばれてもエラーにならず、一番外側でもグローバル名前空間の映象を返します。

いずれの関数も概ね直観通りの場所を現在のスコープとして返しますが、一部の場合にソースコード上の地点からスコープをたぐった別のスコープを用いて（上記の`S`として）判定されます

- デフォルトメンバ初期化子: オブジェクトの構築が行われた場所をそのスコープとする
    - コンストラクタがある場合: 呼び出されたコンストラクタのスコープ
      - 継承コンストラクタが使用される場合: そのメンバの直近のクラススコープ
    - 集成体初期化の場合: それが行われたスコープ
- 関数のデフォルト引数: 関数の呼び出し地点
- 通常の関数の`requires`節: その関数が宣言されているスコープ（クラスか名前空間）
- ラムダ式の後置戻り値型、`requires`節: そのラムダ式の導入`[]`の現れた地点のスコープ

デフォルトメンバ初期化子の例

```cpp
struct A {
  info func = current_function();
  info ns = current_namespace();
};

struct S {
  info func = current_function();

  consteval S() {}
};

namespace NS {
  void f() {
    constexpr A a{};
    static_assert(a.func == ^^f);
    static_assert(a.ns == ^^NS);

    constexpr S s{};
    static_assert(s.func != ^^f); // Sのコンストラクタ
  }
}

int main () {
  constexpr A a{};
  static_assert(a.func == ^^main);
  static_assert(a.ns == ^^::);

  constexpr S s{};
  static_assert(s.func != ^^main); // Sのコンストラクタ
}
```

継承コンストラクタの例

```cpp
namespace NS {
  struct B {
    info cls = current_class();
    info ns = current_namespace();
  
    consteval B() {}
  };
}

struct D : NS::B {
  info cls_d = current_class();
  info ns_d = current_namespace();

  using B::B;
};

int main() {
  constexpr D d{};

  static_assert(d.cls == ^^NS::B);
  static_assert(d.cls_d == ^^D);

  static_assert(d.ns == ^^NS);
  static_assert(d.ns_d == ^^::);
}
```

デフォルト引数の例

```cpp
consteval void f(info ctx, info r = current_function()) {
  contract_assert(ctx == r);
}

void example() {
  f(^^example); // ok
}

int main() {
  f(^^main); // ok
}
```

`requires`節の例

```cpp
template<typename T>
  requires (current_namespace() == ^^::)
void f(T) {}

namespace NS {
  template<typename T>
  void g(T) requires (current_namespace() == ^^NS) {}
    
  void example() {
    f(0);  // ok
    g(0);  // ok
  }
}

int main() {
  f(0);     // ok
  NS::g(0); // ok
}
```

ラムダ式の例

```cpp
void f() {
  auto l = [] {
    static_assert(current_function() != ^^f); // ラムダ式の関数呼び出し演算子のスコープ
    static_assert(current_namespace() == ^^::);
  };

  [] -> decltype((current_function() == ^^f) ? void() : throw 0) {};  // ok、void戻り値型が推論される
}
```

## 型情報のクエリ

映象が型を表現するものである場合に、その型に関する特性の判定を行いたいことは良くありそうです。映象から型を取り出すには後述の象嵌を適切な場所で使用するなど少し面倒な方法しかありません。

そこで、現在`<type_traits>`で定義されている型特性のメタ関数バージョンが用意されます。

```cpp{style=cppstddecl}
namespace std::meta {
  // 型のカテゴリ判定
  consteval bool is_void_type(info type);
  consteval bool is_null_pointer_type(info type);
  consteval bool is_integral_type(info type);
  consteval bool is_floating_point_type(info type);
  consteval bool is_array_type(info type);
  consteval bool is_pointer_type(info type);
  consteval bool is_lvalue_reference_type(info type);
  consteval bool is_rvalue_reference_type(info type);
  consteval bool is_member_object_pointer_type(info type);
  consteval bool is_member_function_pointer_type(info type);
  consteval bool is_enum_type(info type);
  consteval bool is_union_type(info type);
  consteval bool is_class_type(info type);
  consteval bool is_function_type(info type);
  consteval bool is_reflection_type(info type);

  // 複合的な型のカテゴリ判定
  consteval bool is_reference_type(info type);
  consteval bool is_arithmetic_type(info type);
  consteval bool is_fundamental_type(info type);
  consteval bool is_object_type(info type);
  consteval bool is_scalar_type(info type);
  consteval bool is_compound_type(info type);
  consteval bool is_member_pointer_type(info type);

  // 型のプロパティ
  consteval bool is_const_type(info type);
  consteval bool is_volatile_type(info type);
  consteval bool is_trivially_copyable_type(info type);
  consteval bool is_standard_layout_type(info type);
  consteval bool is_empty_type(info type);
  consteval bool is_polymorphic_type(info type);
  consteval bool is_abstract_type(info type);
  consteval bool is_final_type(info type);
  consteval bool is_aggregate_type(info type);
  consteval bool is_structural_type(info type);
  consteval bool is_signed_type(info type);
  consteval bool is_unsigned_type(info type);
  consteval bool is_bounded_array_type(info type);
  consteval bool is_unbounded_array_type(info type);
  consteval bool is_scoped_enum_type(info type);

  template<reflection_range R = initializer_list<info>>
    consteval bool is_constructible_type(info type, R&& type_args);
  consteval bool is_default_constructible_type(info type);
  consteval bool is_copy_constructible_type(info type);
  consteval bool is_move_constructible_type(info type);

  consteval bool is_assignable_type(info type_dst, info type_src);
  consteval bool is_copy_assignable_type(info type);
  consteval bool is_move_assignable_type(info type);

  consteval bool is_swappable_with_type(info type1, info type2);
  consteval bool is_swappable_type(info type);

  consteval bool is_destructible_type(info type);

  template<reflection_range R = initializer_list<info>>
    consteval bool is_trivially_constructible_type(info type, R&& type_args);
  consteval bool is_trivially_default_constructible_type(info type);
  consteval bool is_trivially_copy_constructible_type(info type);
  consteval bool is_trivially_move_constructible_type(info type);

  consteval bool is_trivially_assignable_type(info type_dst, info type_src);
  consteval bool is_trivially_copy_assignable_type(info type);
  consteval bool is_trivially_move_assignable_type(info type);
  consteval bool is_trivially_destructible_type(info type);

  template<reflection_range R = initializer_list<info>>
    consteval bool is_nothrow_constructible_type(info type, R&& type_args);
  consteval bool is_nothrow_default_constructible_type(info type);
  consteval bool is_nothrow_copy_constructible_type(info type);
  consteval bool is_nothrow_move_constructible_type(info type);

  consteval bool is_nothrow_assignable_type(info type_dst, info type_src);
  consteval bool is_nothrow_copy_assignable_type(info type);
  consteval bool is_nothrow_move_assignable_type(info type);

  consteval bool is_nothrow_swappable_with_type(info type1, info type2);
  consteval bool is_nothrow_swappable_type(info type);

  consteval bool is_nothrow_destructible_type(info type);

  consteval bool is_implicit_lifetime_type(info type);

  consteval bool has_virtual_destructor(info type);

  consteval bool has_unique_object_representations(info type);

  consteval bool reference_constructs_from_temporary(info type_dst, info type_src);
  consteval bool reference_converts_from_temporary(info type_dst, info type_src);

  // 2つの型の関係性の判定
  consteval bool is_same_type(info type1, info type2);
  consteval bool is_base_of_type(info type_base, info type_derived);
  consteval bool is_virtual_base_of_type(info type_base, info type_derived);
  consteval bool is_convertible_type(info type_src, info type_dst);
  consteval bool is_nothrow_convertible_type(info type_src, info type_dst);
  consteval bool is_layout_compatible_type(info type1, info type2);
  consteval bool is_pointer_interconvertible_base_of_type(info type_base, info type_derived);

  template<reflection_range R = initializer_list<info>>
    consteval bool is_invocable_type(info type, R&& type_args);
  template<reflection_range R = initializer_list<info>>
    consteval bool is_invocable_r_type(info type_result, info type, R&& type_args);

  template<reflection_range R = initializer_list<info>>
    consteval bool is_nothrow_invocable_type(info type, R&& type_args);
  template<reflection_range R = initializer_list<info>>
    consteval bool is_nothrow_invocable_r_type(info type_result, info type, R&& type_args);

  // CV修飾の変更
  consteval info remove_const(info type);
  consteval info remove_volatile(info type);
  consteval info remove_cv(info type);
  consteval info add_const(info type);
  consteval info add_volatile(info type);
  consteval info add_cv(info type);

  // 参照の変更
  consteval info remove_reference(info type);
  consteval info add_lvalue_reference(info type);
  consteval info add_rvalue_reference(info type);

  // 符号の変更
  consteval info make_signed(info type);
  consteval info make_unsigned(info type);

  // 配列の変更
  consteval info remove_extent(info type);
  consteval info remove_all_extents(info type);

  // ポインタの変更
  consteval info remove_pointer(info type);
  consteval info add_pointer(info type);

  // その他の型の変換
  consteval info remove_cvref(info type);
  consteval info decay(info type);
  template<reflection_range R = initializer_list<info>>
    consteval info common_type(R&& type_args);
  template<reflection_range R = initializer_list<info>>
    consteval info common_reference(R&& type_args);
  consteval info underlying_type(info type);
  template<reflection_range R = initializer_list<info>>
    consteval info invoke_result(info type, R&& type_args);
  consteval info unwrap_reference(info type);
  consteval info unwrap_ref_decay(info type);
}
```

数が多いことと対応するメタ関数の動作が比較的知られていることから、細かく1つずつ説明はせずに共通する性質だけを説明します。

まず、これらのメタ関数は対応する型特性と同じ名前をしているか、元の名前+`_type`サフィックスの形の名前をしています。型特性関数は引数として型を受け取って型か値を`::type`/`::value`で返しますが、メタ関数は関数であり`meta::info`を受け取って`meta::info`か`bool`を返します。

ここでのメタ関数は、その名前から特定される対応する型特性に対して、引数で受け取った映象の型・型エイリアスを型引数として渡して、結果の`::type`を`meta::info`で、`::value`はそのまま返します。

```cpp
// bool値を返すもの
static_assert(is_scalar_type(^^int));
static_assert(std::is_scalar_v<int>);

static_assert(is_same_type(^^int, ^^int));
static_assert(std::is_same_v<int, int>);

// 型を返すもの
constexpr info r = remove_const(^^const int&);
using t = std::remove_const_t<const int&>;
```

元の型特性が可変長テンプレート引数を受け取るものである場合、メタ関数は対応する引数として`reflection_range`を受け取ります。

```cpp
using F = int(*)(int, double, char);

constexpr info r = invoke_result(^^F, {^^int, ^^double, ^^char});
using t = std::invoke_result_t<F, int, double, char>;
```

ただし、メタ関数の呼び出しによって対応する型特性のインスタンス化は必ずしも発生しません。

これらのメタ関数の呼び出しに当たっては、対応する型特性の事前条件等の違反に対してエラーになる場合があります。具体的には次のいずれかの場合はメタ関数の呼び出しはエラーになります

- メタ関数の`meta::info`型の引数`p`について、`meta::is_type(p)`が`false`になるものがある
- メタ関数の`reflection_range`引数`r`について、`std::ranges::all_of(r, meta::is_type)`が`false`になる
- 対応する型特性の適格要件（Mandates）を満たさない
- 型の映象を返すメタ関数の呼び出しに際して、対応する型特性の特殊化に`::type`が存在しない
- 値を返すメタ関数の呼び出しに際して（その戻り値型を`R`とすると）、対応する型特性の特殊化の`::value`の`R`型への変換が定数式で実行できない場合

次の場合はエラー（`meta::exception`送出）ではなくコンパイルエラーになります

- メタ関数の呼び出しに際して対応する型特性の特殊化のインスタンス化が、不完全型への依存に起因して未定義動作を起こす

最後に、これらのメタ関数では引数に型エイリアスの映象を渡してもそれを型と区別して扱うようなことは無く、直観的な結果（`meta::dealias()`を通したような）を得ることができます。また、型の映象を返すメタ関数が型エイリアスの映象を返す事はありません。 

```cpp
using I = int;

static_assert(^^int != ^^I);
static_assert(is_same_type(^^int, ^^I));
```

### 特定用途の型特性

`<type_traits>`にあるものではなく、`std::tuple`などの特定のライブラリ型に関する型特性等に対応するメタ関数も用意されています。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval size_t tuple_size(info type);
  consteval info tuple_element(size_t index, info type);

  consteval bool is_applicable_type(info fn, info tuple);
  consteval bool is_nothrow_applicable_type(info fn, info tuple);
  consteval info apply_result(info fn, info tuple);

  consteval size_t variant_size(info type);
  consteval info variant_alternative(size_t index, info type);

  consteval strong_ordering type_order(info type_a, info type_b);
}
```

基本的な性質は先ほどのメタ関数と同じで、対応する型特性が型を返す場合はその型を表現する映象を返し、値を返す場合はそのまま返します。

`meta::is_applicable_type()`、`meta::is_nothrow_applicable_type()`、`meta::apply_result()`に対応する型特性はC++26で追加されたもので、`std::apply`による呼び出し可能性やその結果を取得するものです。

`meta::type_order()`に対応する型特性`std::type_order`もC++26で追加されたもので、2つの型の間に実装定義の順序付けを行うものです。

## メンバに関するクエリ

クラスや名前空間のメンバに関連するクエリ、特にメンバの列挙を行う方法が提供されます。

### アクセスコンテキストとアクセス権

クラスのメンバへアクセスしそれを列挙しようとしたときに問題になるのはクラスへのアクセス権です。例えば、クラスの外からそのクラスのメンバを列挙する際に、プライベートメンバを結果に含めるべきでしょうか？あるいは含めないべきでしょうか？

この答えはどちらもあり得るのですが、C++26の静的リフレクション機能では両者を両立させるために、アクセシビリティによって結果が変わりうる場所ではアクセス権を明示するようにしています。

このアクセス権を表現するクラスが`meta::access_context`です。

```cpp{style=cppstddecl}
namespace std::meta {
  struct access_context {
    access_context() = delete;

    consteval info scope() const;
    consteval info designating_class() const;

    static consteval access_context current() noexcept;
    static consteval access_context unprivileged() noexcept;
    static consteval access_context unchecked() noexcept;

    consteval access_context via(info cls) const;
  };
}
```

これは、`meta::access_context`クラスの概要であり、どのようなメンバを保持しているかは不透明です（`meta::info`と同様）。

`meta::access_context`クラスはリフレクション機能においてクラスメンバへのアクセス権を検証する際に、どこから、どのようなクラスを経由してアクセスしようとしているのかの視点・文脈の情報を保持する型です。

`meta::access_context`クラスは構造的な型であり、非集成体型です。そのオブジェクト`ac`に対して、`ac.scope()`と`ac.designating_class()`のどちらかがコンパイル時専用の値であるならば`ac`もまたコンパイル時専用となります（これらのメンバ関数のどちらも空の映象を返す場合はコンパイル時専用ではない）。

`meta::access_context`型の2つの値`ac1`と`ac2`は次の両方を満たす場合にテンプレート引数として等価（定数テンプレートパラメータの意味で等価）となります

- `ac1.scope()`と`ac2.scope()`がテンプレート引数として等価
- `ac1.designating_class()`と`ac2.designating_class()`がテンプレート引数として等価

ユーザーは基本的に3つの`static consteval`関数からアクセス権を取得して必要なところに渡します。メタ関数の実装者は、受け取った`meta::access_context`クラスオブジェクトにアクセス（3つの非静的メンバ関数によって）してアクセス元のアクセス権を取得し、それによってアクセス範囲を調整します。

リフレクション機能においてはメンバの概念がクラスだけではなく名前空間に対しても拡張されていますが、アクセス権が問題になるのはクラスメンバのみです。

> `.scope()`  
> `.designating_class()`

これらの関数はそれぞれ、`meta::access_context`が保持するアクセス権について、アクセス元のスコープと経由しているクラスに関する映象を返します。

C++のクラスのアクセス権は、直接のアクセス元（クラス、関数、名前空間）と、経由しているクラスの情報が重要になります。`.scope()`は前者に関する情報を返し、`.designating_class()`は後者に関する情報を返します。

例えば、グローバル名前空間からではクラスのプライベートメンバにアクセスできませんが、クラスのメンバ関数や`friend`関数からならアクセスできます。また、継承しているクラスの場合のメンバアクセス、特に`protected`メンバへのアクセスは継承階層のクラスに応じて変化します。

この2つの関数は対応する情報が無い場合に空の映象を返します。例えば無制限アクセス権を表現する場合などに両方が空になり得ます。

`meta::access_context`クラスオブジェクトは、この2つの関数が返す映象そのもの、あるいは関連するものを保持している事が想像されます。

> `.via(cls)`

この関数は、`.scope()`が`this->scope()`、`.designating_class()`が`cls`になるような新しい`meta::access_context`オブジェクトを返します。

すなわち、現在のアクセス権に対して経由するクラスを追加します。

この関数は次のどちらも満たさない場合にエラーになります

- `cls`が空の映象
- `cls`が完全なクラス型の映象

### アクセス権の取得

アクセス権、すなわち`meta::access_context`オブジェクトの取得は`meta::access_context`クラスの静的`consteval`メンバ関数で行います。これら以外の経路で`meta::access_context`のオブジェクトを作成する方法は現状ありません。

```cpp{style=cppstddecl}
namespace std::meta {
  struct access_context {
    ...

    static consteval access_context current() noexcept;
    static consteval access_context unprivileged() noexcept;
    static consteval access_context unchecked() noexcept;
  };
}
```

> `meta::access_context::current()`

この関数は次のような`meta::access_context`オブジェクトを返します

- `.scope()`: 関数の字句的な呼び出し地点の直近のスコープに対応する関数・クラス・名前空間の映象
- `.designating_class()`: 空

この関数は、呼び出された場所に応じたアクセス権を取得するものです。

この関数のスコープの定義と判定は`meta::current_function()`などのスコープ識別関数と一貫しており、そちらの関数とは異なりスコープ種別を識別せずに現在のスコープを取得します。

したがって、デフォルトメンバ初期化子や`requires`節などのスコープ判定位置が特殊なケースはこの関数でも同様です。

> `meta::access_context::unprivileged()`

この関数は次のような`meta::access_context`オブジェクトを返します

- `.scope()`: `^^::`
- `.designating_class()`: 空

この関数で得られるアクセス権は最も厳しいものとなります。

> `meta::access_context::unchecked()`

この関数は次のような`meta::access_context`オブジェクトを返します

- `.scope()`: 空
- `.designating_class()`: 空

この関数で得られるアクセス権は最も緩いもので、クラス外部からそのプライベートメンバへのアクセスを自由に行うことができます。

```cpp
struct S {
  void mf();
};

void S::mf() {
  constexpr auto ac = access_context::current();

  static_assert(ac.scope() == ^^S::mf);
  static_assert(ac.designating_class() == info{});
}

void example() {
  constexpr auto ac1 = access_context::current();

  static_assert(ac1.scope() == ^^example);
  static_assert(ac1.designating_class() == info{});

  constexpr auto ac2 = access_context::unprivileged();

  static_assert(ac2.scope() == ^^::);
  static_assert(ac2.designating_class() == info{});

  constexpr auto ac3 = access_context::unchecked();

  static_assert(ac3.scope() == info{});
  static_assert(ac3.designating_class() == info{});
}
```

### アクセス可能性の判定

この関数は、ある対象が指定されたアクセス権でアクセス可能かを判定するものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool is_accessible(info r, access_context ctx);
}
```

この関数はまず、`r`がクラスメンバか直接の基底クラス関係を表現するものではない場合`true`を返します。ただし、この関数では無名ビットフィールドはそれが宣言されているクラスのメンバとして扱われます。また、`ctx.scope()`が空の場合も`true`を返します。

いずれでもない場合、`r`が表現するもの（クラスメンバか直接の基底クラス関係）が`ctx`の指定するアクセス権の下でアクセス可能である場合に`true`を返します。

この関数は次のどちらかの場合にエラーになります

- `r`の表現するものの親クラスが不完全型
- `r`が直接の基底クラス関係の場合、その派生クラスが不完全型

基本的には`ctx.scope()`が指定するスコープからアクセスできるものに対して`true`を返します。このスコープによる判定では`friend`宣言も考慮されます。

```cpp
consteval access_context fn() {
  return access_context::current();
}

class Cls {
  int mem;

  friend consteval access_context fn();

public:
  static constexpr auto r = ^^mem;
};

static_assert(is_accessible(Cls::r, fn()));
static_assert(is_accessible(Cls::r, access_context::current()) == false);
static_assert(is_accessible(Cls::r, access_context::unchecked()));
```

`meta::access_context`の`.designating_class()`は手動で設定しない限り常に空です。この設定が有効なのは、基底クラスの`protected`なメンバに対して派生クラスからアクセスする際のアクセス権を再現する時です。

```cpp
struct Base {
  int pub;
protected:
  int prot;
};

struct Derived : Base {
  void fn() {
    this->prot = 42;  // ok

    auto mptr1 = &Derived::prot; // ok
    auto mptr2 = &Base::prot;    // ng
  }
};
```

基底クラスの`protected`メンバ（あるいは`protected`継承している基底クラスの`protected`/`public`メンバ）へのアクセスは少し複雑で、例えば上記例のようにメンバポインタを形成する際に基底クラス経由の指定が禁止されています。

このようなアクセス権を再現するための仕組みが`meta::access_context`の`.via()`と`.designating_class()`です。デフォルトの状態（`.designating_class()`が空）のアクセス権だと派生クラスから基底クラスへのアクセスは`public`なものしか許可されませんが、`.via()`に本来（通常のコードで）アクセス可能なクラスに関する映象を指定しておくことで、そのアクセス経路をアクセス権に加えることができます。

```cpp
struct Derived : Base {
  void fn() {
    constexpr auto ctx1 = access_context::current();
    constexpr auto ctx2 = ctx1.via(^^Derived);

    static_assert(is_accessible(^^Derived::pub, ctx1));
    static_assert(is_accessible(^^Derived::prot, ctx1) == false);
    static_assert(is_accessible(^^Base::prot, ctx1) == false);

    static_assert(is_accessible(^^Derived::prot, ctx2));
    static_assert(is_accessible(^^Base::prot, ctx2));
  }
};
```

なお、この関数は`access_context::unchecked()`から取得したアクセス権に対しては常に`true`を返します。

### メンバの列挙

この関数は、あるクラスまたは名前空間のメンバの映象をすべて取得するものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval vector<info> members_of(info r, access_context ctx);
}
```

この関数は、`meta::dealias(r)`が表すエンティティのメンバ`M`のうち、`meta::is_accessible(^^M, ctx)`が`true`になるものの映象の`std::vector`を返します。

この関数は、この関数の評価コンテキスト内で`meta::dealias(r)`が完全なクラス型あるいは名前空間のどちらかを表現するものではない場合、エラーになります。

この関数の定義するところのメンバとは次のものです

- クラス型または列挙型
- 型エイリアス
- テンプレート
    - クラステンプレート
    - 関数テンプレート
    - 変数テンプレート
    - エイリアステンプレート
    - コンセプト
- 変数または参照
    - その型に推論されていないプレースホルダ型が含まれないもの
- 関数
    - 関数`F`に対して次の条件を満たすものに限る
      - `F`の型に推論されていないプレースホルダ型が含まれない
      - `F`の制約が満たされている
      - `F`がデストラクタの候補である場合、それが選択されたデストラクタである
- 非静的メンバ変数
- 名前空間
- 名前空間エイリアス
- 無名ビットフィールド

特に、次のものはメンバとはみなされません

- スコープを持たない列挙子
- テンプレートの特殊化
- クロージャ型
- `friend`宣言
- 基底クラス
- ネストした無名共用体のメンバ

取得できるメンバは、その宣言がこの関数の呼び出しの評価コンテキストから見えるものに限られます。

クエリ対象がクロージャ型の場合、確実に取得可能なメンバは関数呼び出し演算子（テンプレート）のみです。他のメンバ（特殊メンバ関数およびキャプチャ）が列挙可能かどうかは実装定義とされます。

戻り値の`std::vector`への格納順序は、基本的にその宣言順になります。暗黙的に宣言された特殊メンバ関数（明示的に宣言されていないもの）は、ユーザーが明示的に宣言したメンバの後に挿入されます（暗黙的に宣言された特殊メンバ関数の間での順序は未規定）。

```cpp
namespace NS {
  void f();

  int N = 0;
}
static_assert(members_of(^^NS, access_context::current()).size() == 2);

namespace NS {
  int M = 0;
}
static_assert(members_of(^^NS, access_context::current()).size() == 3);
```

クラスの例

```cpp
struct B {};

struct S : B {
  enum E {
    // メンバとみなされない
    A, B, C
  };

  // 無名共用体は型とその暗黙のオブジェクトがメンバとして導入される
  union {
    // メンバとみなされない
    int a;
    int b;
  };

  friend std::vector<int>;

  // メンバとみなされる
  int m;

  static constexpr int N = 0;

  void f();
};

static_assert(members_of(^^S, access_context::current()).size() == (3 + 3 + 6));
```

このクラスではメンバとして列挙されるのは、明示的に宣言されている3つのメンバ（後ろ3つ）に加えて、列挙型`E`（列挙子は含まない）と無名共用体型とその暗黙のオブジェクト（どちらも無名、そのメンバは含まない）、そして暗黙的に宣言された特殊メンバ関数（6）の合計12個のものです。

```cpp
class B {};

struct S : B {
private:
  class I;
public:
  int m;
};

// 6つの特殊メンバ関数と1つの公開メンバ
static_assert(members_of(^^S, access_context::current()).size() == 7);

// 全てのメンバを列挙（基底クラスは除く）
static_assert(members_of(^^S, access_context::unchecked()).size() == 8);
```

モジュールの例

```cpp
/// 翻訳単位1
export module M;

namespace NS {
  export int m;
  static int l;
}
static_assert(members_of(^^NS, access_context::current()).size() == 2);

/// 翻訳単位2
import M;

// NS::lはこの場所から列挙可能ではない
static_assert(members_of(^^NS, access_context::current()).size() == 1);
```

### クラスのメンバ・サブオブジェクトの列挙

これらの関数はクラス（列挙型）の特定のメンバやサブオブジェクトの列挙を行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval vector<info> bases_of(info type, access_context ctx);
  consteval vector<info> static_data_members_of(info type, access_context ctx);
  consteval vector<info> nonstatic_data_members_of(info type, access_context ctx);
  consteval vector<info> subobjects_of(info type, access_context ctx);
  consteval vector<info> enumerators_of(info type_enum);
}
```

これらの関数は、次のものを返します

- `meta::bases_of(type, ctx)`: `meta::dealias(type)`が表現するクラスを`C`とする
    - `C`の直接の基底クラス関係`(C, B)`のリストのうち、`is_accessible(^^B, ctx)`である映象の`std::vector`を返す
    - 戻り値の直接の基底クラス関係は、`C`の定義の基底クラスリストに現れる順番で格納される
- `meta::static_data_members_of(type, ctx)`: `meta::members_of(type, ctx)`の結果`std::vector`の各要素`e`について、`meta::is_variable(e)`であるものだけを残した`std::vector`
- `meta::nonstatic_data_members_of(type, ctx)`: `meta::members_of(type, ctx)`の結果`std::vector`の各要素`e`について、`meta::is_nonstatic_data_member(e)`であるものだけを残した`std::vector`
- `meta::subobjects_of(type, ctx)`: `meta::bases_of(type, ctx)`の結果に`meta::nonstatic_data_members_of(type, ctx)`の結果を付け加えた`std::vector`
- `meta::enumerators_of(type_enum)`: `meta::dealias(type_enum)`が表現する列挙型の各列挙子に対応する映象をその宣言順で格納した`std::vector`

`meta::static_data_members_of()`、`meta::nonstatic_data_members_of()`、`meta::subobjects_of()`ではいずれも、内部で使用する別の関数から取得した`std::vector`の順序が（結果に残る要素については）維持された状態で返されます。

これらの関数は、次の場合にエラーになります

- `meta::bases_of(type, ctx)`: `meta::dealias(type)`が評価コンテキスト内で完全型のクラス型を表現していない場合
- `meta::static_data_members_of(type, ctx)`: `meta::dealias(type)`が評価コンテキスト内で完全型のクラス型を表現していない場合
- `meta::nonstatic_data_members_of(type, ctx)`: `meta::dealias(type)`が評価コンテキスト内で完全型のクラス型を表現していない場合
- `meta::subobjects_of(type, ctx)`: `meta::dealias(type)`が評価コンテキスト内で完全型のクラス型を表現していない場合
- `meta::enumerators_of(type_enum)`: 次の両方を満たす場合
    - `meta::dealias(type_enum)`が列挙型を表現していない
    - `meta::is_enumerable_type(type_enum)`が`true`ではない場合

```cpp
struct B1 {};
struct B2 {};
struct B3 {};

struct D: B1, B2, B3 {
  static inline int N = 0;

  int m;
  int n;
};

constexpr auto ctx = access_context::current();

static_assert(bases_of(^^D, ctx).size() == 3);
static_assert(static_data_members_of(^^D, ctx).size() == 1);
static_assert(nonstatic_data_members_of(^^D, ctx).size() == 2);
static_assert(subobjects_of(^^D, ctx).size() == 5);
```
```cpp
enum class E {
  A, B, C
};

static_assert(enumerators_of(^^E).size() == 3);
```

### アクセス権の確認

これらの関数は、指定されたアクセス権によってメンバ等を列挙した際に、アクセスできないものが無いかどうかを判定するものです。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval bool has_inaccessible_nonstatic_data_members(info r, access_context ctx);
  consteval bool has_inaccessible_bases(info r, access_context ctx);
  consteval bool has_inaccessible_subobjects(info r, access_context ctx);
}
```

これらの関数は、次のような結果を返します

- `meta::has_inaccessible_nonstatic_data_members(r, ctx)`:  
  `meta::nonstatic_data_members_of(r, meta::access_context::unchecked())`の結果の各`R`について、`meta::is_accessible(R, ctx)`が`false`になるものがある場合は`true`を返し、無い場合は`false`を返す
- `meta::has_inaccessible_bases(r, ctx)`: `meta::bases_of(r, meta::access_context::unchecked())`の結果の各`R`について、`meta::is_accessible(R, ctx)`が`false`になるものがある場合は`true`を返し、無い場合は`false`を返す
- `meta::has_inaccessible_subobjects(r, ctx)`: `has_inaccessible_bases(r, ctx) || has_inaccessible_nonstatic_data_members(r, ctx)`

上2つの関数は次の場合にエラーになります

- `meta::has_inaccessible_nonstatic_data_members(r, ctx)`: 次のどちらかの場合
    - `meta::nonstatic_data_members_of(r, meta::access_context::unchecked())`の評価が例外によって終了する場合
    - `r`がクロージャ型を表現している場合
- `meta::has_inaccessible_bases(r, ctx)`: `meta::bases_of(r, meta::access_context::unchecked())`の評価が例外によって終了する場合

```cpp
struct S {
  int n;
};

class B1 {};
class B2 {};

class C : public B1 {
  int n;
};

class D : public B1, private B2 {};

void example() {
  constexpr auto ac = access_context::current();

  static_assert(has_inaccessible_nonstatic_data_members(^^S, ac) == false);
  static_assert(has_inaccessible_nonstatic_data_members(^^C, ac));

  static_assert(has_inaccessible_bases(^^C, ac) == false);
  static_assert(has_inaccessible_bases(^^D, ac));
}
```

### 直接の基底クラス関係

`meta::bases_of()`が返す基底クラスの情報は単なる基底クラス型の映象の`std::vector`ではなく、直接の基底クラス関係（direct base class relationship）を表現した映象の`std::vector`です。

直接の基底クラス関係とは、ある派生クラス`D`の基底クラスリストで指定されている各基底クラス`B`について、その順序対`(D, B)`として定義されます。`D`に対する`B`においては継承の継承のような間接継承をしている型は直接の基底クラス関係を持ちえません。

単に型の映象（のリスト）ではなく派生クラスの情報も含んでいることで、象嵌（後述）でコード要素に戻す際の妥当性を検証できるようになったり、同じクラスを複数回継承している場合などにその識別を行うことができます。

```cpp
struct B1 {};
struct B2 {};

struct D1 : B1 {};
struct D2 : B1 {};

int main() {
  constexpr info r1 = bases_of(^^D1, access_context::current())[0];
  constexpr info r2 = bases_of(^^D2, access_context::current())[0];

  // 派生クラスが異なれば、異なるもの
  static_assert(r1 != r2);

  std::println("{} != {}", identifier_of(r1), identifier_of(r2));
  std::println("{} != {}", display_string_of(r1), display_string_of(r2));
}
```

GCC17（執筆時点での開発版）での出力例

```{style=planetext}
B1 != B1
D1: B1 != D2: B1
```

ここまで出てきた一部のメタ関数の中には、この直接の基底クラス関係を表現する映象に対してそれに合わせた動作をするものがあります。

- `meta::is_base()`: `true`を返す
- `meta::type_of()`: `(D, B)`の`B`の映象を返す
- `meta::has_parent()`: `true`を返す
- `meta::parent_of()`: `(D, B)`の`D`の映象を返す
- `meta::is_public()`、`meta::is_protected()`、`meta::is_private()`: 継承時のアクセス指定を判定する
- `meta::is_virtual()`: `(D, B)`の関係が仮想継承かどうかを判定する
- `meta::is_accessible()`: 指定されたアクセス権で`(D, B)`の`B`へアクセス可能かを判定する
- `meta::annotations_of()`: `(D, B)`の`B`に対して基底クラスリストで付与されたアノテーションを取得する

後述するもの

- `meta::offset_of()`: `(D, B)`の`D`の先頭からの`B`の配置オフセットを取得する
- `meta::size_of()`、`meta::alignment_of()`、`meta::bit_size_of()`: `(D, B)`の`D`内での`B`のサイズやアライメントなどを取得する

```cpp
struct B1 {};
struct B2 {};

struct D1 : [[=0]] B1 {};
struct D2 : private B1, virtual B2 {};

int main() {
  constexpr info r1 = bases_of(^^D1, access_context::current())[0];
  constexpr info r2 = bases_of(^^D2, access_context::unchecked())[0];
  constexpr info r3 = bases_of(^^D2, access_context::unchecked())[1];

  static_assert(is_base(r1));
  static_assert(type_of(r1) == ^^B1);

  static_assert(has_parent(r1));
  static_assert(parent_of(r1) == ^^D1);

  static_assert(is_public(r1));
  static_assert(is_private(r2));
  static_assert(is_virtual(r3));

  constexpr auto ac = access_context::current();

  static_assert(is_accessible(r1, ac));
  static_assert(is_accessible(r2, ac) == false);

  static_assert(annotations_of(r1).size() == 1);
}
```

## レイアウト情報のクエリ

### オフセットのクエリ

この関数は、クラスのサブオブジェクトに対してそのクラス内でのオフセット計算を行うものです。

```cpp{style=cppstddecl}
namespace std::meta {
  struct member_offset;

  consteval member_offset offset_of(info r);
}
```

`V`を、`meta::parent_of(r)`が表現する型の先頭から`r`が表現するものに関連付けられたサブオブジェクトまでのビット単位のオフセットの値とします。

この関数は、`{V / CHAR_BIT, V % CHAR_BIT}`を返します。

`CHAR_BIT`マクロは1バイトのビット数を表しますが、ほとんどの環境で8です。

この関数は、`r`が次のものを表現していない場合エラーになります

- 非静的メンバ変数
- 無名ビットフィールド
- 直接の基底クラス関係`(D, B)`: 次の両方を満たすもの
    - `D`が抽象クラスではない
    - `B`が仮想基底クラスではない

戻り値の`member_offset`型は次のように定義されます

```cpp{style=cppstddecl}
struct member_offset {
  ptrdiff_t bytes;
  ptrdiff_t bits;
  
  constexpr ptrdiff_t total_bits() const {
    return bytes * CHAR_BIT + bits;
  }

  auto operator<=>(const member_offset&) const = default;
};
```

`bytes`はバイト単位のオフセット、`bits`は端数のビット数です。`.total_bits()`は上記の`V`の値を返します。

```cpp
struct S {
  char a;
  int b;
};

void print_offset(const member_offset& mo) {
  std::println("{}.{} [byte] = {} [bit]", mo.bytes, mo.bits, mo.total_bits());
}

int main() {
  print_offset(offset_of(^^S::a));
  print_offset(offset_of(^^S::b));
}
```
```{style=planetext}
0.0 [byte] = 0 [bit]
4.0 [byte] = 32 [bit]
```

`bits`が0でない値を取るのは、ビットフィールドがメンバに含まれている場合です。

```cpp
struct S {
  std::uint64_t a : 10;
  std::uint64_t b :  8;
  std::uint64_t c : 25;
  std::uint64_t d : 21;
};

int main() {
  print_offset(offset_of(^^S::a));
  print_offset(offset_of(^^S::b));
  print_offset(offset_of(^^S::c));
  print_offset(offset_of(^^S::d));
}
```
```
0.0 [byte] = 0 [bit]
1.2 [byte] = 10 [bit]
2.2 [byte] = 18 [bit]
5.3 [byte] = 43 [bit]
```

### サイズやアライメントのクエリ

```cpp{style=cppstddecl}
namespace std::meta {
  consteval size_t size_of(info r);
  consteval size_t alignment_of(info r);
  consteval size_t bit_size_of(info r);
}
```

> `meta::size_of(r)`

`r`が型`T`の非静的メンバ変数もしくはデータメンバ記述`(T, N, A, W, NUA, ANN)`を表現している、あるいは`meta::dealias(r)`が型`T`を表現している場合、それぞれの`T`に応じて次のどちらかのものを返します

- `T`が参照型ではない: `sizeof(T)`
- `T`が参照型: `size_of(add_pointer(T))`

それ以外の場合、`size_of(type_of(r))`を返します。

この関数は次の条件のいずれかが満たされない場合にエラーになります

- `meta::dealias(r)`が型、オブジェクト、値、非参照型の変数、ビットフィールドではない非静的メンバ変数、直接の基底クラス関係、データメンバ記述（`W`は空である）のいずれかを表現するものである
- `meta::dealias(r)`が型を表現する場合、`meta::is_complete_type(r)`が`true`

```cpp
struct B { int n; };
struct D : B { int m; };

int main() {
  static_assert(size_of(^^int) == sizeof(int));
  static_assert(size_of(^^int&) == sizeof(int*));

  double d;
  static_assert(size_of(^^d) == sizeof(d));

  constexpr info r = bases_of(^^D, access_context::current())[0];
  static_assert(size_of(r) == sizeof(B));
}
```

> `meta::alignment_of(r)`

この関数は`r`に応じて次のものを返します

- `meta::dealias(r)`が型`T`を表現している場合
    - `T`が参照型: `meta::alignment_of(meta::add_pointer(r))`
    - それ以外の型: `T`のアライメント要件
- `meta::dealias(r)`が変数またはオブジェクトを表現している場合: その変数・オブジェクトのアライメント要件
- `r`が直接の基底クラス関係を表現している場合: `meta::alignment_of(meta::type_of(r))`
- `r`がクラス`C`の非静的メンバ変数`M`を表現している場合: `C`の完全オブジェクトにおける`M`に対応する直接メンバサブオブジェクトのアライメント
- `r`がデータメンバ記述`(T, N, A, W, NUA, ANN)`を表現している場合:
    - `A`が空でない: `A`
    - そうではない場合: `meta::alignment_of(^^T)`

この関数は次の条件のいずれかが満たされない場合にエラーになります

- `meta::dealias(r)`が型、オブジェクト、非参照型の変数、ビットフィールドではない非静的メンバ変数、直接の基底クラス関係、データメンバ記述（`W`は空である）のいずれかを表現するものである
- `meta::dealias(r)`が型を表現する場合、`meta::is_complete_type(r)`が`true`

```cpp
struct S {
  char c;
  double d;
};

alignas(16) char C;

static_assert(alignment_of(^^char) == alignof(char));
static_assert(alignment_of(^^S::d) == alignof(double));
static_assert(alignment_of(^^C) == 16);
```

> `meta::bit_size_of(r)`

この関数は`r`に応じて次のものを返します

- `r`が名前の無いビットフィールドまたは非静的メンバ変数であるビットフィールドを表現しており、その幅が`W`である場合: `W`
- `r`がデータメンバ記述`(T, N, A, W, NUA, ANN)`を表現している場合で、 `W`が空でない場合: `W`
- それ以外の場合: `CHAR_BIT * size_of(r)`

この関数は次の条件のいずれかが満たされない場合にエラーになります

- `meta::dealias(r)`が型、オブジェクト、値、非参照型の変数、非静的メンバ変数、名前の無いビットフィールド、直接の基底クラス関係、データメンバ記述のいずれかを表現するものである
- `meta::dealias(r)`が型を表現する場合、`meta::is_complete_type(r)`が`true`

この関数は、`meta::size_of()`（バイト単位）に対してビット単位のサイズを求めるものです。

```cpp
struct B { int n; };
struct D : B { int m; };

int main() {
  static_assert(bit_size_of(^^int) == sizeof(int) * 8);
  static_assert(bit_size_of(^^int&) == sizeof(int*) * 8);

  double d;
  static_assert(bit_size_of(^^d) == sizeof(d) * 8);

  constexpr info r = bases_of(^^D, access_context::current())[0];
  static_assert(bit_size_of(r) == sizeof(B) * 8);
}
```

## アノテーション

クラスや関数等に付与されたアノテーションを取得する関数についてはアノテーションの章で紹介しました。ここではメタ関数としての振る舞いについてを説明します。

```cpp{style=cppstddecl}
namespace std::meta {
  consteval vector<info> annotations_of(info item);
  consteval vector<info> annotations_of_with_type(info item, info type);
}
```

> `meta::annotations_of(item)`

この関数は`item`が表現するものに付与されているすべてのアノテーションの映象の`std::vector`を返します。

すべて取得するとは、属性として一緒に指定されていても分けて指定されていてもすべて取得するということですが、次の場合はそれ以上に収集する場合があります

- `item`が関数引数`P`を表現している場合: 対応する関数の全ての宣言における`P`に付与されているアノテーション
- `item`が関数を表現している場合: 対応する関数の全ての宣言に付与されているアノテーション
- `item`が直接の基底クラス関係`(D, B)`を表現している場合: 派生クラス`D`の定義においての`B`の基底クラス指定に付与されているアノテーション

戻り値の`vector`の任意の要素`e1`と`e2`について、`e1`が表現するアノテーションが`e2`が表現するアノテーションよりも前に現れている場合に`e1`は`e2`よりも（`vector`の中で）前に配置されます。また、`e1`と`e2`が同じ翻訳単位`T`由来のアノテーションを表現している場合、`e1`と`e2`の間にある要素はすべて`T`由来のアノテーションを表現するものになります。これ以外の場合、戻り値の`vector`の順序は規定されません。

この関数は、`item`が次のいずれかを表現するものではない場合にエラーになります

- 型
- 型エイリアス
- 変数
- 関数
- 関数引数
- 名前空間
- 列挙子
- 直接の基底クラス関係
- 非静的メンバ変数

> `meta::annotations_of_with_type(item, type)`

この関数は、`meta::annotations_of(item)`の各要素`e`について、`meta::remove_const(meta::type_of(e)) == meta::remove_const(type)`となるものだけを残した`std::vector<std::meta::info>`を返します。この時、削除されなかった要素の順序は維持されます。

この関数は次のどちらかを満たさない場合にエラーになります

- `meta::annotations_of(item)`の評価がエラーにならない
- `meta::dealias(type)`が型を表現しており、`meta::is_complete_type(type)`が`true`

## テンプレート引数の置換

```cpp{style=cppstddecl}
namespace std::meta {
  template<reflection_range R = initializer_list<info>>
  consteval bool can_substitute(info templ, R&& arguments);

  template<reflection_range R = initializer_list<info>>
  consteval info substitute(info templ, R&& arguments);
}
```

各関数の動作説明の前に、`TARG-SPLICE(x)`を次のような処理として定義しておきます

- `meta::is_template(x)`が`true`: `template [: x :]`
- `meta::is_type(x)`が`true`: `typename [: x :]`
- それ以外の場合: `([: x :])`

象嵌（`[: x :]`）については5章で解説しています。これは要するに、映象`x`の表現するものに合わせて象嵌の形を調整するものです。

> `meta::can_substitute(templ, arguments)`

`templ`が表現しているテンプレートを`Z`、`Args...`を`arguments`の各要素の映象に対応するprvalue定数式の列（パラメータパック）とします。

この関数は、`Z<TARG-SPLICE(Args)...>`が有効なテンプレート名であり、その型が推論されていないプレースホルダ型を含む関数型を指すものではない場合に`true`を返し、それ以外の場合は`false`を返します。

この関数は次のいずれかの場合にエラーになります

- `templ`がテンプレートを表現していない
- `arguments`内のいずれかの映象がテンプレート引数として使用可能なものを表現していない

この関数は次の`meta::substitute()`のテストのための関数です。ただし、`Z<TARG-SPLICE(Args)...>`を形成する際にSFINAEできないエラー（immediate context外での型置換エラー）が発生する場合はそのままコンパイルエラーになります。

> `meta::substitute(templ, arguments)`

`templ`が表現しているテンプレートを`Z`、`Args...`を`arguments`の各要素の映象に対応するprvalue定数式の列（パラメータパック）とします。

この関数は、`^^Z<TARG-SPLICE(Args)...>`を返します。

この関数は、`meta::can_substitute(templ, arguments)`が`false`の場合にエラーになります。

また、`meta::can_substitute()`と同じく`Z<TARG-SPLICE(Args)...>`を形成する際にSFINAEできないエラー（immediate context外での型置換エラー）が発生する場合はそのままコンパイルエラーになります。

```cpp
void example() {
  constexpr info alloc = substitute(^^std::pmr::polymorphic_allocator, {^^int});
  constexpr info r = substitute(^^std::vector, {^^int, alloc});

  static_assert(r == dealias(^^std::pmr::vector<int>));
}
```

```cpp
consteval info to_integral_constant(unsigned i) {
  return substitute(^^std::integral_constant, {^^unsigned, reflect_constant(i)});
}

constexpr info r = to_integral_constant(2);
static_assert(r == ^^std::integral_constant<unsigned, 2>);
```

エラーになる例

```cpp
template<class T>
auto fn1();

// 戻り値型推論が完了しない
static_assert(can_substitute(^^fn1, {^^int}) == false);
constexpr info r1 = substitute(^^fn1, {^^int}); // ng

template<class T>
auto fn2() {
  // fn2<int>のインスタンス化の途中でこのアサーションが発動する
  static_assert(^^T != ^^int);

  return 0;
}

// 戻り値型推論のためにfn2<int>の本体のインスタンス化が必要だが、
// 本体内（SFINAEできないコンテキスト）でエラー
constexpr bool r2 = can_substitute(^^fn2, {^^int}); // ng
```

`fn2()`の例はテンプレートの置換に伴って本体のインスタンス化が必要になる例ですが、`meta::substitute()`や`meta::can_substitute()`はテンプレートパラメータの置換のみを行い、必ずしも全体のインスタンス化を必要としないため、戻り値型が指定されていればエラーにはなりません。

```cpp
template<class T>
int fn2() {
  static_assert(^^T != ^^int);

  return 0;
}

// 戻り値型推論が不要なので宣言のみがインスタンス化される
constexpr bool r2 = can_substitute(^^fn2, {^^int}); // ok
```

## 式のリフレクションと値/オブジェクトのリフレクション

掬映演算子によって式の値の映象を直接取得することはできませんでしたが、式の値やオブジェクトの映象は専用のメタ関数によって取得することができます。

```cpp{style=cppstddecl}
namespace std::meta {
  template<class T>
  consteval info reflect_constant(T expr);
  
  template<class T>
  consteval info reflect_object(T& expr);
  
  template<class T>
  consteval info reflect_function(T& fn);
}
```

### `meta::reflect_constant()`

`meta::reflect_constant(expr)`は定数式`expr`の結果の定数値を表現する映象を取得する関数です。

この関数の使用時はまず、式の型`T`は次の事を満たす必要があります

- `std::is_copy_constructible_v<T>`が`true`
- `T`は参照型ではない
- `T`はCV修飾されていない構造的な型

`V`と`TCls`を次のように定義して

- `V`:
    - `T`がクラス型の場合: 式`expr`の値とテンプレート引数として等価なオブジェクト
    - それ以外の場合: `expr`の結果の値
- `TCls`: `template<T P> struct TCls;`の様に導入されるテンプレート

戻り値は`meta::template_arguments_of(^^TCls<V>)[0]`を返します。

この関数は、`TCls<V>`のテンプレート特殊化が有効ではない場合にエラーになります。

```cpp
template<auto D>
struct A { };

struct N { int x; };
struct K { const char* p; };

constexpr info r1 = reflect_constant(42);
static_assert(is_value(r1));  // 値の映象
static_assert(r1 == template_arguments_of(^^A<42>)[0]);

constexpr info r2 = reflect_constant(N{42});
static_assert(is_object(r2)); // オブジェクトの映象
static_assert(r2 == template_arguments_of(^^A<N{42}>)[0]);

constexpr info r3 = reflect_constant(K{nullptr});
constexpr info r4 = reflect_constant(K{"ebab"});  // ng、文字列リテラルへのポインタが含まれている
```

文字列リテラルのポインタはNTTP値の内部に保持することが禁止されているため（翻訳単位を跨いだ際にアドレスの一致が保証されないため）、`meta::reflect_constant()`が返す映象が保持する定数値もこれを保持することはできません。なお、後述の`meta::reflect_constant_string()`を用いると文字列リテラルを保持した映象を得ることができます。

### `meta::reflect_object()`

`meta::reflect_object(expr)`は`expr`の示すオブジェクトの映象を取得する関数です。

この関数の使用時はまず、式の型`T`はオブジェクト型である必要があります。

戻り値は`expr`の結果に指定されるオブジェクトの映象を返します。

この関数は、`expr`の結果オブジェクトが型`T&`のNTTPとして使用するのに適していない場合にエラーになります。

この関数の主な用途は、サブオブジェクト（配列要素や非静的メンバ変数）の映象を取得することです。そのような映象は掬映演算子だとオペランドが式になってしまうことで取得できません。

```cpp
struct S {
  int n;
};

consteval void example() {
  constexpr int p[2] = {0, 1};
  constexpr S s{ .n = 0 };

  auto r1 = ^^p[1]; // ng、式の掬映
  auto r2 = reflect_object(p[1]); // ok

  auto r3 = ^^s.n;  // ng、式の掬映
  auto r4 = reflect_object(s.n);  // ok
}
```

`meta::reflect_constant()`もクラス型の式に対してはオブジェクトの映象を取得することができますが、そちらの場合はそれをコピーした別の（映象が保持する）オブジェクトの映象となります。一方、`meta::reflect_object()`の場合は既に生存期間にあるオブジェクトの直接の（コピーではない）映象を取得することができます。

```cpp
struct S {
  int n;
};

constexpr S s{ .n = 0 };

void example() {
  constexpr auto r1 = reflect_constant(s);
  constexpr auto r2 = reflect_object(s);
  constexpr auto r3 = object_of(^^s);
  
  static_assert(r1 != r3);
  static_assert(r2 == r3);
}
```

このような性質のため、参照型のNTTPに対してオブジェクト参照として`meta::substitute()`することができます。

```cpp
template <int &>
void fn();

int n = 0;
constexpr auto r = substitute(^^fn, {reflect_object(n)}); // ok
```

### `meta::reflect_function()`

`meta::reflect_function(expr)`は`expr`の示す関数の映象を取得する関数です。

この関数の使用時はまず、式の型`T`は関数型である必要があります。

戻り値は`expr`の結果に指定される関数の映象を返します。

この関数は、`expr`の結果オブジェクトが型`T&`のNTTPとして使用するのに適していない場合にエラーになります。

関数`f()`に対して`^^f`でも関数の映象を取得することはできます。この関数ではそれに加えて、関数ポインタなどを通してその参照のみが利用可能な場合に参照から関数の映象を取得することができます。

```cpp
void f(int) {}

consteval void example(void (*fp)(int)) {
  auto r1 = ^^fp;   // ok、変数の映象
  auto r2 = ^^*fp;  // ng、式の掬映
  auto r3 = reflect_function(*fp);  // ok、関数の映象

  contract_assert(r1 != r3);  // ✔
}

int main() {
  example(f);
}
```

## 映象からの値の取り出し

`meta::extract<T>(r)`は、映象`r`から型`T`の値を取得する関数です。

```cpp{style=cppstddecl}
namespace std::meta {
  template<class T>
  consteval T extract(info r);
}
```

`std::remove_cv_t<T>`を`U`とすると、この呼び出しは以下の処理と等価になります

```cpp
if constexpr (is_reference_type(^^T)) {
  return extract-ref<T>(r);
} else if (is_nonstatic_data_member(r) || is_function(r)) {
  return extract-member-or-function<U>(r);
} else {
  return extract-value<U>(constant_of(r));
}
```

登場する3つの関数は動作を規定するための説明専用のものです。要約すると、`meta::extract<T>(r)`は`T`と`r`に応じて次の3つの取り出しのいずれかを行います

1. 参照の取り出し
2. メンバポインタ・関数ポインタの取り出し
3. 定数値の取り出し

まず1つ目は、`T`が参照型の場合です。

```cpp
template<class T>
consteval T extract-ref(info r);  
```

`extract-ref<T>(r)`は`r`に応じて次のいずれかの参照を返します。

- `r`がオブジェクトを表現する場合: そのオブジェクトへの参照
- それ以外の場合: `r`が表現する変数によって宣言または参照されているオブジェクトへの参照

この関数は次の条件のいずれかが満たされない場合、エラーになります

- `r`が`U`の変数またはオブジェクトを表現している
- `std::is_convertible_v<std::remove_reference_t<U>(*)[], std::remove_reference_t<T>(*)[]>`
    - `U -> T`の変換は修飾変換のみが許容される
- `r`が変数を表現している場合
    - その変数は定数式において使用可能である、もしくは
    - その変数の生存期間は現在評価中の1つの定数式の内部で開始されている

```cpp
constexpr int global_var = 100;

int main() {
  // 変数の映象から、実体への参照 (const int&) を取得する
  constexpr const int& ref_var = extract<const int&>(^^global_var);

  static_assert(&ref_var == &global_var);
  static_assert(ref_var == 100);
}
```

2つ目は、`r`があるクラスの非静的メンバもしくは関数を表現している場合です。

```cpp
template<class T>
consteval T extract-member-or-function(info r);
```

`extract-member-or-function<T>(r)`は次のどちらかを返します

- `T`がポインタ型の場合: `r`が表現する関数のポインタ値
- それ以外の場合: `r`が表現する非静的メンバ変数または関数のメンバポインタ値

この関数は次の条件のいずれにも該当しない場合、エラーになります

- `r`がクラス`C`の直接のメンバである非静的メンバ変数を表現していて、その型が`X`であり、`T`と`X C::*`が類似の型であり、かつ`std::is_convertible_v<X C::*, T>`が`true`である場合
- `r`がクラス`C`の直接のメンバである暗黙的オブジェクト引数を取る関数（型は`F`もしくは`F noexcept`）を表現し、かつ`T`が`F C::*`である場合
- `r`が非メンバ関数、静的メンバ関数、あるいは明示的オブジェクト引数を取る関数（型は`F`もしくは`F noexcept`）を表現し、かつ`T`が`F*`である場合

```cpp
struct Person {
  int age;
  int speak() const { return age; }
};

void global_func() {}

int main() {
  // 非静的メンバの映象からメンバ変数ポインタを取り出す
  {
    constexpr int Person::* mem_ptr = extract<int Person::*>(^^Person::age);
  
    Person p{.age = 25};
    assert(p.*mem_ptr == 25); // ✔
  }
  
  // 非静的メンバの映象からメンバ関数ポインタを取り出す
  {
    constexpr int (Person::*mem_ptr)() const = extract<int (Person::*)() const>(^^Person::speak);
  
    Person p{.age = 25};
    assert((p.*mem_ptr)() == 25); // ✔
  }

  // 通常の関数から関数ポインタ (void(*)()) を抽出
  {
    constexpr void (*fn_ptr)() = extract<void(*)()>(^^global_func);
  
    assert(fn_ptr == &global_func); // ✔
  }
}
```

最後はそれ以外の場合で、`r`が何かしらの定数値を表現し、`T`が非参照型の場合です。

```cpp
template<class T>
consteval T extract-value(info r);
```

`R == r`となるような`meta::info`型の定数式を`R`とすると、`extract-value<T>(r)`は`static_cast<T>([:R:])`を返します。

`r`が表す値またはオブジェクトの型を`V`として、この関数は次の条件のいずれにも該当しない場合、エラーになります

- `V`がポインタ型であり
    - `T`と`V`が類似の型である、もしくは
    - `T`と`V`が共にポインタ型であり、`std::is_convertible_v<V, T>`が`true`
- `V`がポインタ型ではなく、`T`と`V`のCV修飾を除いた型が同一である場合
- `V`が配列型、`T`がポインタ型であり、`std::remove_extent_t<V>*`と`T`が類似の型であり、かつ`r`が表現する値が`T`へ変換可能である場合
- `V`がクロージャ型、`T`がポインタ型であり、`r`が表現する値が`T`に変換可能である場合

```cpp
enum class Color {
  Red = 5,
  Blue = 10 
};

int main() {
  // 定数値の映象から定数値 (int) を取り出し
  {
    constexpr info r = reflect_constant(42);
    constexpr int val = extract<int>(r);
    static_assert(val == 42);
  }

  // 列挙子の映象からその値 (Color) を抽出
  {
    constexpr info r = ^^Color::Red;
    constexpr Color color_val = extract<Color>(r);
    static_assert(color_val == Color::Red);
  }
}
```

## コンパイル時配列の静的ストレージへの昇格

これらの関数はコンパイル時の文字列や配列を外部リンケージを持つ静的ストレージに昇格させ、実行時に持ち越すことができるようにするものです。

```cpp{style=cppstddecl}
namespace std {
  template<ranges::input_range R>
  consteval const ranges::range_value_t<R>* define_static_string(R&& r);

  template<ranges::input_range R>
  consteval span<const ranges::range_value_t<R>, N> define_static_array(R&& r);

  template<class T>
  consteval const remove_cvref_t<T>* define_static_object(T&& r);
}
```

C++20で`std::vector`や`std::string`をコンパイル時に使用できるようになりましたが、コンパイル時に確保されたメモリ領域はコンパイル時に解放されなければならないという制約によってコンパイル時`std::vector`等を実行時に持ち越すことはできず、それによる使用制限がありました（コンパイル時専用の値とほぼ同じ制限）。

リフレクションにおいては、コンパイル時の`std::vector`・`std::string`を頻繁に使用するため、この制限はかなり問題になります。しかし、コンパイル時の動的メモリ領域をどのように実行時に持ち越すのかという問題の解決はC++26には間に合いません（興味があればNon-transient allocationというワードで調べてみてください）。

これらの関数はそのための過渡的な措置として導入されたもので、コンパイル時の動的メモリ領域にあるものを別途静的ストレージ（グローバル変数）を用意してそこにコピーして保持するということをやってくれる関数です。

```cpp
constexpr auto f() -> std::vector<int> { return {1, 2, 3}; }

int main() {
  constexpr auto cvec1 = f();  // ng
  constexpr auto cvec2 = define_static_array(f());  // ok

  std::println("{}", cvec2);  // ok、実行時に使用可能
}
```
```
[1, 2, 3]
```

文字列リテラルをNTTPとして使用可能にする例

```cpp
template <const char *P>
struct C { };

const char msg[] = "strongly in favor";

C<msg> c1;                          // ok
C<"nope"> c2;                       // ng
C<define_static_string("yay")> c3;  // ok
```

また、詳細は後述しますが、展開文（expansion statements）における`std::vector`（`std::string`でも）を使用する際の制限を回避するために必須となります。

```cpp
constexpr auto f() -> std::vector<int> { return {1, 2, 3}; }

consteval void example() {
  using namespace std::meta;

  // コンパイルエラーになる
  template for (constexpr int I : f()) {
    ...
  }

  // こちらはok
  template for (constexpr int I : define_static_array(f())) {
    ...
  }
}
```

### `std::is_string_literal()`

`std::is_string_literal(p)`はポインタ`p`が文字列リテラルを指しているかを判定する関数です。

```cpp{style=cppstddecl}
namespace std {
  consteval bool is_string_literal(const char* p);
  consteval bool is_string_literal(const wchar_t* p);
  consteval bool is_string_literal(const char8_t* p);
  consteval bool is_string_literal(const char16_t* p);
  consteval bool is_string_literal(const char32_t* p);
}
```

これらの関数はいずれも、渡されたポインタ`p`が定数式で使用可能な文字列リテラルあるいはその部分文字列を指している場合に`true`を返します。

```cpp
consteval void example() {
  std::string str = "test";

  contract_assert(std::is_string_literal(str.data()) == false); // ✔
  contract_assert(std::is_string_literal("test"));              // ✔
}

int main() {
  example();
}
```

これらの関数は`std::define_static_string()`の実装において、文字列を静的記憶域期間にコピーする際に終端文字（`\0`）を二重に付加することを避けるために、文字列リテラルを検出して終端しないようにするために使用されます。

### `reflect_constant_string()`、`reflect_constant_array()`

`meta::reflect_constant_string()`, `meta::reflect_constant_array()`は、コンパイル時の範囲からその長さの情報を含んだ静的配列オブジェクトの映象を取得する関数です。

```cpp{style=cppstddecl}
namespace std::meta {
  template<ranges::input_range R>
  consteval info reflect_constant_string(R&& r);

  template<ranges::input_range R>
  consteval info reflect_constant_array(R&& r);
}
```

> `meta::reflect_constant_string(r)`

`ranges::range_value_t<R>`を`CharT`とすると、まず`CharT`は文字型である必要があります。そして、`V`と`P`を次のように定義して

- `V`: `CharT`のパック
    - パックの要素は`r`の各要素に対応する
    - `r`が文字列リテラルオブジェクトである場合、末尾のnull文字は含まれない
- `P`: `const CharT[sizeof...(V) + 1]`型のテンプレートパラメータオブジェクト
    - `{V..., CharT()}`で初期化される（null終端される）

戻り値は`^^P`（静的文字列の映象）を返します。

`P`はテンプレートパラメータオブジェクトであるため、ほぼクラス型の定数テンプレートパラメータ（NTTP）と同じような扱いになります。例えば、全く同じ引数を用いても異なる関数呼び出しでは異なるオブジェクト（静的文字列）の映象を返す可能性があります。

> `meta::reflect_constant_array(r)`

`ranges::range_value_t<R>`を`U`、`remove_all_extents_t<U>`を`T`とすると、まず次の事を満たす必要があります

- `T`は構造的な型である
- `std::copy_constructible<T>`
- `U`が配列型でない場合、`is_constructible_v<T, ranges::range_reference_t<R>>`が`true`

そして、`V`と`P`を次のように定義して

- `V`: `meta::info`のパック
    - `r`と同じサイズを持つ
    - `r`のi番目の要素を指すイテレータを`it`とすると、パックの各要素は次のどちらか
        - `U`が配列型: `meta::reflect_constant_array(*it)`
        - それ以外: `meta::reflect_constant(static_cast<T>(*it))`
- `P`: `r`（`V`）のサイズに応じて次のいずれか
    - `0 < sizeof...(V)`の場合: `const T[sizeof...(V)]`型のテンプレートパラメータオブジェクト
        - `i ∈ [0, sizeof...(V))`について、`P[i]`のオブジェクトが`V...[i]`の表現するオブジェクトとテンプレート引数として等価となる
    - それ以外の場合: `{}`で初期化された`const std::array<T, 0>`型のテンプレートパラメータオブジェクト

戻り値は`^^P`（静的配列の映象）を返します。

分岐が多いのは、配列の配列のような構造に対応するためです。配列の配列（の配列...）の場合は再帰的に`meta::reflect_constant_array()`を適用します（つまり、”静的配列の映象の静的配列”の映象（の静的配列の映象...））。

この関数は次の場合にエラー（例外送出）になります

- `r`やそのイテレータに関する操作によって例外が送出される場合
- `meta::reflect_constant()`の引数の評価、`meta::reflect_constant_array()`の評価によって例外が送出される場合
- `meta::reflect_constant()`の呼び出しによって例外（`meta::exception`）が送出される場合

この2つの関数は`std::define_static_string()`と`std::define_static_array()`に対してより低レイヤーなもので、それらの関数の次のような問題を回避するものです

- `std::define_static_string()`が文字列ポインタ（`const char*`など）を返す事でサイズ情報が失われる
- `std::define_static_array()`が`std::span<T>`を返す事でパックとして使用できない

どちらも、テンプレートの文脈（定数テンプレートパラメータやパラメータパック展開など）にそのまま接続できないことで使いにくさが生じるものです。

これらの関数とは異なり昇格させた配列の映象を返す事によって、後述の象嵌（`[: r :]`）を使用できるようになり、昇格させた配列をテンプレートの文脈へ引き渡しやすくなります。

```cpp
// NTTPで使用可能な固定長文字列型
template <size_t N>
struct FixedString {
  char data[N] = {};

  constexpr FixedString(char const(&str)[N]) {
    std::ranges::copy(str, str+N, data);
  }
};

template <FixedString S>
struct Test { };

using A = Test<"foo">;  // ok

// どちらも、サイズを推定できない
using B = Test<define_static_string("foo")>;  // ng
using C = [:substitute(^^Test, {reflect_constant(define_static_string("foo"))}):];  // ng

// サイズを取得できるようになる
using D = Test<[:reflect_constant_string("foo"):]>; // ok
using E = [:substitute(^^Test, {reflect_constant_string("foo")}):]; // ok
```

象嵌（`[: r :]`）の詳細は後述しますが、ここでは映象`r`の表現するものを取り出してコード要素として埋め込むようなものだと思ってください。

```cpp
// 配列の構造体（Struct of Arrays）クラスの例
template <class T>
struct SoaVector {
  // 配列ストレージ
  Pointers pointers_;
  ...
  
  // Pointers型の非静的メンバ（=各配列）のリフレクションを列挙
  static constexpr auto ptr_mems1 = define_static_array(nonstatic_data_members_of(^^Pointers));
  static constexpr auto ptr_mems2 = reflect_constant_array(nonstatic_data_members_of(^^Pointers));
  ...

  auto operator[](size_t idx) const {
    // 構造化束縛でのパック導入とconstexpr構造化束縛
    constexpr auto [...M] = [: ptr_mems1 :]; // ng、spanをパックへ変換できない
    constexpr auto [...M] = [: ptr_mems2 :]; // ok、配列はパックへ変換できる

    // メンバ配列からidx番目の要素を引き当てて配列で返す
    // 畳み込み式によって一文で展開する
    return std::array{pointers_.[:M:][idx]...};
  }
};
```

### `std::define_static_xxx()`

これらの関数はコンパイル時の範囲やオブジェクトを静的領域に保存して、そのポインタを返します。

```cpp{style=cppstddecl}
namespace std {
  template<ranges::input_range R>
  consteval const ranges::range_value_t<R>* define_static_string(R&& r);

  template<ranges::input_range R>
  consteval span<const ranges::range_value_t<R>, N> define_static_array(R&& r);

  template<class T>
  consteval const remove_cvref_t<T>* define_static_object(T&& t);
}
```

> `std::define_static_string(r)`

この関数の呼び出しは、`meta::extract<const ranges::range_value_t<R>*>(meta::reflect_constant_string(r))`の実行と等価になります。制約等は`meta::reflect_constant_string()`に準じます。

戻り値型は文字型のポインタで、例えば`char`文字範囲に対して`const char*`になります。このポインタの指す文字列の実体は静的ストレージに配置されています。

この関数の返す文字列はnull終端されたものですが、`r`がすでにnull終端されている文字列である場合に二重で終端することはありません。

> `std::define_static_array(r)`

この呼び出しは次のような処理と等価になります

```cpp
using T = ranges::range_value_t<R>;

meta::info array = meta::reflect_constant_array(r);
if (meta::is_array_type(meta::type_of(array))) {
  return span<const T, N>(meta::extract<const T*>(array),
                          meta::extent(meta::type_of(array)));
} else {
  return span<const T, N>(static_cast<const T*>(nullptr), 0);
}
```

制約等は`meta::reflect_constant_array()`に準じます。特に、ここでの`T`は構造的な型である必要があります。

戻り値型の`std::span<T, N>`の`N`は次のように決まります

- `std::ranges::size(r)`が定数式で実行可能な場合: `static_cast<size_t>(std::ranges::size(r))`
- それ以外の場合: `std::dynamic_extent`

戻り値は静的ストレージに配置された配列を参照する`std::span`を返し、その配列には`r`の各要素がコピーされています。

> `std::define_static_object(t)`

この呼び出しは次のような処理と等価になります

```cpp
using U = remove_cvref_t<T>;

if constexpr (meta::is_class_type(^^U) || meta::is_union_type(^^U)) {
  return addressof(meta::extract<const U&>(
                   meta::reflect_constant(std::forward<T>(t))));
} else if constexpr (meta::is_array_type(^^U)) {
  return addressof(meta::extract<const U&>(
                   meta::reflect_constant_array(std::forward<T>(t))));
} else {
  // 数値型や列挙型など
  return define_static_array(span(addressof(t), 1)).data();
}
```

ここでの`U`は構造的な型である必要があります。

戻り値は静的ストレージに配置されたオブジェクトのポインタで、そのオブジェクトは`t`をコピーしたものです。

この関数は単一オブジェクトを扱うための`std::define_static_array(r)`の特別な場合でもあります。

## 変数と値とオブジェクト

映象は変数を表現することができる一方で、定数値やオブジェクトを直接保持することもあります。また、オブジェクトを表現する場合もあります。普段のC++プログラミングではこの3つのものをここまで区別することは中々ないため、リフレクション機能におけるこのような区別はかなりややこしく感じるのではないかと思います。

ここまででこれらのものを扱うメタ関数が一通り出そろったため、最後にこれらの区別とその意味、各関数の違いなどを整理します。

規格においては、オブジェクトとはそれを構成する値がストレージに配置されたものの事を言います。オブジェクトはコンパイル時でも実行時でもどこかのストレージ上に実体を持ち、オブジェクトは値+ストレージの組でもあります。

変数は変数宣言によって導入され、宣言とともにそれが指定する記憶域にオブジェクトを初期化します。この時、変数名として指定される名前はそのオブジェクトと結び付けられ、そのオブジェクトを示す名前として使用可能になります。このため、普段のプログラミングにおいては変数==オブジェクトとみなすことができます。また、参照はオブジェクトに対する別名として機能します。

ただし、オブジェクトは変数宣言のみによって導入されるものではありません。例えば`new`式によっても導入され、この場合のオブジェクトには対応する名前がありません。

値とはオブジェクトの構成要素・状態のことですが、オブジェクトではない値とはどこのストレージにも配置されておらず、その実体を持たないものの事を言います。prvalueという値カテゴリに属する式の結果はオブジェクトではない値です。

```cpp
0 // リテラルは値

struct S {};

S{} // クラス型のprvalueは値
```

オブジェクトではない値は、オブジェクトを初期化するために使用できます。

オブジェクトはユーザー定義のクラス型のインスタンスの事のみを指すというのは良くある誤解で、`int`型などの組み込み型もオブジェクトを構成しえます（言葉は同じですが、オブジェクト指向のオブジェクトとは関係ない概念です）。

```cpp
int n = 1;  // 変数nは値1で初期化されたint型オブジェクトを示す
int& r = n; // 参照rはnの示すオブジェクトの別名
```

変数名に対して掬映して得られるのはその変数そのものを表現する映象です。これはオブジェクトでも値でもありませんが、オブジェクトを示しているものです。

```cpp
void example() {
  int n;

  constexpr auto r = ^^n; // 変数の映象

  static_assert(is_variable(r));
  static_assert(is_object(r) == false);
  static_assert(is_value(r) == false);
}
```

映象における変数とオブジェクトの違いは、その名前を見ているかストレージ上の実体を見ているのかの違いです。

```cpp
int x = 10;
int& y = x;

// 変数の映象の比較
// xとyはコード上で別の変数（参照）
static_assert(^^x != ^^y); 

// オブジェクトの映象の比較
// yはxの示すオブジェクトを参照しているので、指している実体は同じ
static_assert(object_of(^^x) == object_of(^^y)); 
```

オブジェクト・変数と定数値の違いは、その実体（値）に着目するかどうかです。

```cpp
constexpr int a = 42;
constexpr int b = 42;

// aとbは異なる変数
static_assert(^^a != ^^b);

// aとbは異なるオブジェクトである
static_assert(object_of(^^a) != object_of(^^b)); 

// aもbもその値は42
static_assert(constant_of(^^a) == constant_of(^^b));
```

メタ関数のうちオブジェクトや定数値を扱うものはいくつかありましたが、それらは微妙に異なる動作をし、異なる目的のためのものです。

|メタ関数|引数|得られるもの|
|---|---|---|
|`object_of()`|映象|引数が表現するものが示すオブジェクトを表現する映象|
|`constant_of()`|映象|引数が表現するものの値（定数値）を保持する映象|
|`reflect_constant()`|式|引数の式の結果の定数値/オブジェクトを保持する映象|
|`reflect_object()`|式|引数の式の結果が指定するオブジェクトを表現する映象|
|`reflect_constant_array()`|式（範囲）|引数の範囲からコピーした静的配列の映象|
|`reflect_constant_string()`|式（文字範囲）|引数の文字列からコピーした静的文字列の映象|

```cpp
int x = 10;
constexpr int a = 42;

consteval void example() {
  // 変数の映象からその変数が示すオブジェクトの映象を得る
  info r1 = object_of(^^x);

  // 変数の映象からその変数の示すオブジェクトの値（定数値）の映象を得る
  info r2 = constant_of(^^a);

  // 定数値から定数値の映象を得る
  info r3 = reflect_constant(20);

  // 定数オブジェクトから定数オブジェクトの映象を得る
  info r4 = reflect_object(a);

  // 定数式における範囲からそれをコピーした静的配列の映象を得る
  info r5 = reflect_constant_array(std::array{1, 2, 3});

  // 定数式における文字列範囲からそれをコピーした静的文字列の映象を得る
  info r6 = reflect_constant_string("string");
}
```

これらの関数はすべて`meta::info`の値である映象を返します。

`meta::is_value()`と`meta::is_object()`はそれぞれ映象が定数値を保持しているか、オブジェクトを保持・表現しているかを調べるメタ関数でした。上記の関数の結果の映象とその状態に対して`meta::is_value()`と`meta::is_object()`の結果をまとめると次のようになります


|メタ関数|戻り値の状態|`is_value()`|`is_object()`|
|---|---|---|---|
|`object_of()`|オブジェクトを表現|`false`|`true`|
|`constant_of()`|定数値を保持|`true`|`false`|
|`constant_of()`|オブジェクトを保持|`false`|`true`|
|`reflect_constant()`|定数値を保持|`true`|`false`|
|`reflect_constant()`|オブジェクトを保持|`false`|`true`|
|`reflect_object()`|オブジェクトを表現|`false`|`true`|
|`reflect_constant_array()`|静的配列を表現|`false`|`false`|
|`reflect_constant_string()`|静的文字列を表現|`false`|`false`|

映象がオブジェクトを表現している場合、その表現の仕方には2パターンあります。すなわち、映象が内部的にオブジェクトを保持している場合と、どこか別の場所に配置されているオブジェクトを表現している場合です。

掬映演算子によってオブジェクトの映象を取得することはできないため、この違いは使用するメタ関数の違いでもあり、`meta::constant_of()`と`meta::reflect_constant()`では引数によってこの違いが生じます。

```cpp
constexpr int N = 10;

struct S {};
constexpr S s{};

void example1() {
  // 変数から定数値の映象を得る
  constexpr info r1 = constant_of(^^N);

  static_assert(is_value(r1));
  static_assert(is_object(r1) == false);

  // 変数から定数オブジェクトの映象を得る
  constexpr info r2 = constant_of(^^s);

  static_assert(is_value(r2) == false);
  static_assert(is_object(r2));
}

void example2() {
  // 定数変数から定数値の映象を得る
  constexpr info r1 = reflect_constant(N);

  static_assert(is_value(r1));
  static_assert(is_object(r1) == false);

  // 定数変数から定数オブジェクトの映象を得る
  constexpr info r2 = reflect_constant(s);

  static_assert(is_value(r2) == false);
  static_assert(is_object(r2));
}
```

値とは必ずしも組み込み型の姿をしておらず、クラス型の場合は様々な型の値が複合的に組み合わされたものがその値となります。C++の定数式ではクラス型のオブジェクトを扱うことができるため、定数値には定数式内のクラス型オブジェクトの値も含まれます。

このことを反映し、この2つの関数は定数値としてオブジェクトの定数値も返します

- `meta::constant_of(r)`: `r`が定数式で使用可能なオブジェクトを示す変数や参照を表現する場合、そのオブジェクトを保持する映象を返す
- `meta::reflect_constant(expr)`: `expr`がクラス型（構造的な型）の定数式である場合、その式の結果のオブジェクトを保持する映象を返す

そして、映象が定数値を表現する場合、その値は映象内で保持されるものになります。このため、この2つの関数がオブジェクトを表現する映象を返す場合、そのオブジェクトは映象内で保持されており、入力からコピー（ムーブ）されたものです。

一方、`meta::object_of()`と`meta::reflect_object()`は引数が示すオブジェクトを表現する映象を返し、それは値（定数値）ではありません。どちらの関数においても、表現可能なオブジェクトは定数式で使用可能なものに限り、結果の映象はオブジェクトを保持せず、内部的にはおそらくその参照を保持しているような状態になります。

`meta::object_of()`と`meta::reflect_object()`はオブジェクトの映象を取得するものであるため、対象のオブジェクトは実体をもった（ストレージに配置された）値である必要があります。

```cpp
struct S { int m; };
constexpr S s{42};

void example1() {
  constexpr info r1 = constant_of(^^s);
  constexpr info r2 = reflect_object(s);

  // どちらもオブジェクトを表現している
  static_assert(is_object(r1));
  static_assert(is_object(r2));

  // それぞれ異なるオブジェクト
  static_assert(r1 != r2);

  // 値は同一
  static_assert(r1 == constant_of(r2));  
}
```

この例では、`r2`の初期化を`object_of(^^s)`に変えても結果は同じです。

`meta::object_of()`と`meta::reflect_object()`の返すオブジェクトの映象は実体のあるオブジェクトを表現しているものであるため、参照の初期化に対して使用できるオブジェクトを返します。

```cpp
template <int &>
void fn();

int n = 0;
constexpr auto r1 = substitute(^^fn, {reflect_object(n)});  // ok
constexpr auto r2 = substitute(^^fn, {object_of(^^n)});     // ok
```

一方で、`meta::constant_of()`と`meta::reflect_constant()`の返すオブジェクトの映象はあくまで定数値としてオブジェクトを扱うため、このような用途に使用できません（その値はprvalueとなります）。

```cpp
constexpr int N = 0;
constexpr auto r3 = substitute(^^fn, {reflect_constant(N)});  // ng
constexpr auto r4 = substitute(^^fn, {constant_of(^^N)});     // ng
```

映象がオブジェクトを保持する場合、その内部にストレージを提供しているように思えますが、これはあくまで実装の都合でそのように見えるだけであり、リフレクション機能としての扱いはオブジェクトではなく定数値です。また、動作の規定に垣間見えているように、映象がオブジェクトを保持する場合の扱いはクラス型の定数テンプレートパラメータ（NTTP）と同じです。

この節では映象の保持と表現を使い分けていますが、本書の他の部分では映象は常に他の何かを表現するものとして扱います。

\clearpage

# `[: r :]`

ここまでで、C++26静的リフレクション機能におけるソースコード構成要素のクエリに関する部分は出揃っています。掬映式でコード要素を表現する映象を取得して、ライブラリメタ関数によってそこからその詳細情報を定数式で使用可能な形で取り出して処理します。

それを実際にメタプログラミングで活用するためにはコード生成の方法が必要です。メタ関数を駆使すればそれをテンプレートメタプログラミングの文脈につなげてコード生成を行うことはできますが、それでできることはこれまでとあまり変わりありません。

C++26の静的リフレクション機能において提供されるコード生成サポートは、`[: r :]`という形の構文によるもので、これは映象`r`の表現するものをコードの指定箇所に嵌め込む式です。

本書ではこの`[: r :]`の構文の事を**象嵌（ぞうがん）**（splice/splicing）と呼びます。

象嵌には大きく分けて次の4つの形式があり、映象`r`の表現するものをそれぞれの形式と文脈に応じてコード構成要素に戻してその場所に埋め込みます

- `[: r :]`
    - 式が許容される文脈: `r`の表現するものを評価結果とする式
    - 型が許容される文脈: `r`の表現する型
    - 名前空間が許容される文脈: `r`の表現する名前空間
- `typename [: r :]`: `r`が表現する型による型指定
- `template [: r :]`: `r`が表現するテンプレートに対応するテンプレート名
- `[: r :]::`: `r`が表現する名前空間や型に対応するネストした名前指定

象嵌のオペランド`r`は`std::meta::info`型の定数式である必要があります。

## 象嵌指定子

`[:r:]`そのものは象嵌指定子（`splice-specifier`）とよばれ、その文法は次のように定義されています

```
splice-specifier:
  [: constant-expression :]
```

オペランドである`constant-expression`は、`std::meta::info`型への暗黙変換が適用可能な定数式である必要があります。定数式であればいいので、映象を返すメタ関数などをそのまま使用できます。

オペランド`r`がある構成要素`X`を表現する映象であるとき、その象嵌指定子`[:r:]`は次のどちらかを示す（designate）ものです

- `X`がエンティティである場合: `X`の基礎エンティティ
    - 例えば、エイリアスはそれが指すものになる
- それ以外の場合: `X`

```cpp
[: ^^:: :]  // 名前空間を示す象嵌指定子
[: ^^int :] // 型を示す象嵌指定子
[: annotations_of(^^S)[0] :]  // アノテーションを示す象嵌指定子
[: bases_of(^^D, access_context::current()) :]  // 直接の基底クラス関係を示す象嵌指定子
```

これは象嵌指定子が何を示すかの例であり、これらが有効になるかはその形式と文脈によります。

象嵌指定子は規格の文法上の区別であり、本書では以降象嵌指定子のことも単に象嵌と呼びます。

なお、象嵌を構成する`[:`と`:]`は代替トークン（ダイグラフ）から構成することはできません。

```cpp
// どれも象嵌指定子とはみなされない
<:: r ::>
[: r ::>
<:: r :]
```

### 象嵌特殊化指定子

`[:r:]<Args...>`のような形の象嵌は象嵌特殊化指定子（splice-specialization-specifier）と呼ばれ、次のように定義されています

```
splice-specialization-specifier:
  splice-specifier < template-argument-list(opt) >
```

テンプレートパラメータに依存していない（後述）象嵌特殊化指定子はテンプレートを示すものであり、そうでない場合はコンパイルエラーになります。

象嵌特殊化指定子の構文解析には少し注意点があり、その中の象嵌（`[:r:]`）に続く`<`がテンプレート引数リストの開始の山かっことみなされるのは次のいずれかの場合です

- 象嵌の前に`typename`がある
- 象嵌の前に`template`がある
- その象嵌は型のみが許容される文脈にある

これ以外の場合、`[:r:]<Args...>`における`<`は比較演算子として解釈されます。

```cpp
constexpr int v = 1;

template<int V>
struct TCls {
  static constexpr int s = V + 1;
};

// テンプレート引数として`([:^^v:])`を持つ象嵌特殊化指定子
using alias = [:^^TCls:]<([:^^v:])>;  // ok、型のみが許容される文脈

static_assert(alias::s == 2);

auto o1 = [:^^TCls:]<([:^^v:])>();              // ng、`<`は小なり演算子
auto o2 = typename [:^^TCls:]<([:^^v:])>();     // ok、o2は型TCls<1>のオブジェクト

consteval int bad_splice(std::meta::info v) {
  return [:v:];                                 // ng、vは定数式ではない
}
```

最後の例は少し戻りますが、象嵌のオペランドが定数式ではない一例です。`consteval`関数の引数名は定数式で使用可能ではあるものの、それそのものは定数式を構成しません。

## 式の象嵌

`[:r:]`に`typename`が先行せず`::`が後に続かない形式であり、式が許容される文脈にある場合、その象嵌は式の象嵌（Expression splicing）です。この場合の象嵌は象嵌式（splice-expression）という式になります。

象嵌式の文法は次のように定義されています

```
splice-expression:
  splice-specifier
  template splice-specifier
  template splice-specialization-specifier
```

それぞれ`[:r:]`、`template [:r:]`、`template [:r:]<Args...>`の形の象嵌になります。3つの形式はいずれも象嵌式であり、象嵌式が評価された結果としてどうなるかが3つの形式毎に指定されます。

象嵌式は`primary-expression`というカテゴリの式の基本単位に当たる式で、リテラルや変数名を指定するid式などと同じタイプの式です。したがって、式を使用可能な多くの場所で象嵌式は使用可能です。

### `splice-specifier`

`splice-specifier`の形式（`[:r:]`）において、その象嵌式を`E`、その象嵌が示すものを`S`とします。なお、ここでの`S`は象嵌`[:r:]`が示すものであり映象`r`とは異なります。

まず、`S`が次のいずれかの場合に象嵌式はコンパイルエラーになります。

- コンストラクタ
- デストラクタ
- 無名ビットフィールド
- 次の条件を満たすローカルエンティティ
    - `S`の式と`S`が導入された箇所との間にラムダスコープが介在する
    - 囲むすべての`typeid`式の影響を無視したと仮定した時に、その式が評価される可能性がある（potentially evaluated）

そうではない場合、次のいずれかに該当すればそこで指定されているように評価結果を表します

- `S`が関数`F`である場合: `E`は次の全てを含むオーバーロード集合を表す（この場合、オーバーロード解決が行われる）
    - `F`の宣言のうち`E`よりも前に現れるもの、あるいは
    - `E`が完全クラスコンテキストにあるような最も外側のクラスのクラス指定子の直後の位置よりも前に現れる`F`の宣言
- `S`がオブジェクトまたは非静的メンバ変数の場合: `E`は`S`を指す左辺値
    - `E`の型は`S`の型と同一であり、`S`がビットフィールドである場合のみ`E`もビットフィールドとなる
- `S`が直接の基底クラス関係`(D, B)`である場合: `E`は`S`を示す左辺値。`E`の型は`B`
- `S`が変数または構造化束縛である場合: 後述
- `S`が値または列挙子である場合: `E`は`S`を算出するprvalueであり、型は`S`と同じ

いずれにも該当しない場合はコンパイルエラーになります。

```cpp
using namespace std::meta;

int f() {
  return 1;
}

int N = 2;

int main() {
  int a = [:^^f:]();                // ok、関数の場合
  int b = [:reflect_object(N):];    // ok、オブジェクトの場合
  int c = [:reflect_constant(3):];  // ok、定数の場合

  std::println("{}, {}, {}", a, b, c);
}
```
```
1, 2, 3
```

`S`が変数または構造化束縛である場合は少しややこしいのでこちらで説明します。この場合まず、`S`は次のいずれかを満たしている必要があります

- 静的ストレージに配置されている
- スレッドローカルストレージに配置されている
- `E`を囲むスコープに存在する

そうであるならば、`E`は`S`の示すオブジェクトまたは関数`X`を表す左辺値です。ただし、ここでの「`S`の示すオブジェクト」というのは変数に関連付けられているオブジェクトや構造化束縛に関連付けられているオブジェクト、あるいは参照の参照先のオブジェクトを意味しています。

`X`がビットフィールドである場合にのみ`E`もビットフィールドになります。

また、`E`が契約アサーション`C`の述語内に現れており、`S`が次のいずれかである場合

- `C`の外側で宣言された、オブジェクト型`T`を持つ変数
- `C`の外側で宣言された、`T`への参照型を持つ変数
- 対応する変数が`C`の外側で宣言されている、型`T`の構造化束縛

この場合`E`の型は`const T`になります。そうでなければ、`E`の型は`S`の型と同じになります。この時、参照型である変数または構造化束縛を指定する象嵌式の型は非参照型に調整されます。

```cpp
using namespace std::meta;

int main() {
  std::pair p{1, 2.0};
  const auto& [s1, s2] = p;
  double& d = p.second;

  int a = [:^^s1:];
  double b = [:^^d:];
  
  std::println("{}, {}", a, b);

  // [:^^s1:]の型は参照型ではない
  static_assert(is_same_type(^^decltype([:^^s1:]), ^^const int));
}
```
```
1, 2
```

最後の契約アサーションの述語内に関する条件は、契約アサーションの述語における暗黙の`const`化を象嵌式を通した時でも適用するということです。

```cpp
void f(int p)
  pre(( ++p, true))       // ng、pはconst
  pre(( ++[:^^p:], true)) // ng、[:^^p:]もconst
{}
```

### `template splice-specifier`

`template splice-specifier`の形式の象嵌式（`template [:r:]`）においてはまず、象嵌`splice-specifier`はコンストラクタテンプレートではない関数テンプレート`T`を示すものである必要があります。

そして、この象嵌式`E`は`T`の宣言のうち次の全てを含むオーバーロード集合を表します（この場合、オーバーロード解決が行われる）

- `T`の宣言のうち`E`よりも前に現れるもの、あるいは
- `E`が完全クラスコンテキストにあるような最も外側のクラスのクラス指定子の直後の位置よりも前に現れる`T`の宣言

このオーバーロード集合収集条件は1つ前の形式においても出てきましたが、象嵌式の場所から参照できる妥当な関数宣言を集めている規則です。クラスに関する条件は、そのクラスのメンバ関数を収集する条件です。

このオーバーロード解決の過程においては、候補となる関数テンプレートに対してテンプレート引数推論が行われ、その結果生成された特殊化が候補関数として扱われます。

この形式の象嵌式は関数テンプレートを象嵌するものです。ただし、1つ前の形式の関数の場合と同様に呼び出しまで行うわけではありません。

```cpp
template<typename T>
T f(T) {
  return 1;
}

int main() {
  int res = template [:^^f:](0);
  std::println("{}", res);
}
```
```
1
```

関数テンプレートの象嵌はこの形式でなければならず、`template`無しの1つ前の形式では象嵌できません。

```cpp
int main() {
  int res = [:^^f:](0);  // ng、templateが必要
}
```

### 関数呼び出し時のデフォルト引数

象嵌式のどちらの形式においても関数あるいは関数テンプレートの映象を象嵌することで関数呼び出し式を構成することができます。

この際、どちらの形式においてもこのケースに関してオーバーロード集合の収集とオーバーロード解決が行われると説明していました。しかし、C++26時点ではオーバーロード集合の映象を取得できないため、象嵌した関数の呼び出し時に本来の意味でのオーバーロード解決が行われることはありません。

これらのオーバーロード解決に関する言及は、デフォルト引数の選択や引数型の適合などの処理を行うことを意味しています。すなわち、引数が合致しない様な呼び出しはコンパイルエラーになり、デフォルト引数は利用可能なものが呼び出し時点で見える宣言から収集されます。

```cpp
void f(int n) {}

constexpr auto r = ^^f;

void example() {
  [:r:]();    // ng、引数が足りない
  [:r:](0);   // ok
}

void f(int n = 1);  // ok

int main() {
  [:r:]();  // ok
}
```

ただし、ブロックスコープの宣言でデフォルト引数が追加される場合、これは象嵌式の呼び出しにおいては無視されます。

```cpp
void f(int n) {}

constexpr auto r = ^^f;

int main() {
  void f(int n = 10); // ok

  [:r:]();  // ng、引数が足りない
  [:r:](1); // ok
}
```

### `template splice-specialization-specifier`

`template splice-specialization-specifier`の形式の象嵌式（`template [:r:]<Args...>`）においてはまず、`splice-specialization-specifier`内の象嵌`splice-specifier`はテンプレート`T`を示すものである必要があります。

そして、この象嵌式を`E`とします。

`T`が関数テンプレートである場合、`E`は`T`の宣言のうち次の全てを含むオーバーロード集合を表します（この場合、オーバーロード解決が行われる）

- `T`の宣言のうち`E`よりも前に現れるもの、あるいは
- `E`が完全クラスコンテキストにあるような最も外側のクラスのクラス指定子の直後の位置よりも前に現れる`T`の宣言

そうではなく`T`が変数テンプレートである場合、`splice-specialization-specifier`のテンプレート引数リストに対応する`T`の特殊化を`S`とすると、`E`は`S`に関連付けられたオブジェクトを参照する左辺値であり、その型は`S`と同じになります。

それ以外の場合はコンパイルエラーになります。

最初のケース、関数テンプレートの場合の例

```cpp
template<typename T, typename U>
T f(U) {
  return 1;
}

int main() {
  int res = template [:^^f:]<int>(0);
  std::println("{}", res);
}
```
```
1
```

変数テンプレートの場合の例

```cpp
template<typename T>
int V = 2;

int main() {
  int res = template [:^^V:]<int>;
  std::println("{}", res);
}
```
```
2
```

この形式ではどちらの場合においても、`template`キーワードが無いと`<`が比較演算子として解釈されてしまいます。

### クラスのメンバアクセス

象嵌式はクラスのメンバアクセスにおいても使用することができます。このとき、`.`と`->`の両演算子によるメンバアクセス`o.m`と`p->m`においてどちらのオペランドに対しても象嵌式を指定することができます。

```cpp
struct S {
  int m;
};

int main() {
  S s { .m = 10 };
  S* p = &s;

  int dot = [:^^s:].[:^^S::m:];     // ok
  int arrow = [:^^p:]->[:^^S::m:];  // ok

  std::println("{}", dot);
  std::println("{}", arrow);
}
```
```{style=planetext}
10
10
```

`.`および`->`の右オペランドの象嵌式はクラスメンバを示すものである必要がありますが、通常のメンバアクセスと同じアクセスができます。例えば、関数や静的メンバへアクセスできます。

```cpp
struct S {
  void f() {
    std::println("S::f()");
  }

  static inline int N = 10;
};

int main() {
  S s{};

  s.[:^^S::f:](); // ok
  int n = s.[:^^S::N:]; // ok

  std::println("{}", n);
}
```
```{style=planetext}
S::f()
10
```

`std::meta::bases_of()`などを用いると直接の基底クラス関係として基底クラスに関する映象を取得できます。通常のメンバアクセス式では基底クラスへのアクセスを行えませんが（基底クラスを示す名前が無いため）、直接の基底クラス関係を象嵌することで基底クラスへアクセスできます。

```cpp
using namespace std::meta;

struct B {
  int b = 1;
};

struct D : B {};

int main() {
  D d{};

  // Dの基底クラス関係(D, B)の映象を取得
  constexpr info rb = bases_of(^^D, access_context::current())[0];

  // 基底クラスサブオブジェクトへのアクセス
  int b = d.[:rb:].b; // ok

  std::println("{}", b);
}
```
```{style=planetext}
1
```

メンバアクセス式（`o.m`/`p->m`）を用いて基底クラスのサブオブジェクトにアクセスできるのは、象嵌式のみです。

これらの象嵌式によるクラスメンバアクセスは通常のメンバアクセスよりも直接的なもので、メンバ名の探索やアクセスチェックが行われず、象嵌式のオペランドの映象が表現しているメンバに対して直接のアクセスを行います。

```cpp
using namespace std::meta;

class C {
  int n = 10;
};

int main() {
  C c{};

  // C::nの映象を取得
  constexpr auto rcn = nonstatic_data_members_of(^^C, access_context::unchecked())[0];
  // これはできない
  //constexpr auto rcn = ^^C::n;

  // C::nへのアクセス
  int n = c.[:rcn:];  // ok
  
  std::println("{}", n);
}
```
```{style=planetext}
10
```

メンバ名の探索を行わないといっても、存在しないメンバにアクセスできるわけではありません。同様に、メンバアクセス式の左右のオペランド型のチェックは行われるため、CV修飾などがマッチしている必要があります。

```cpp
struct S {
  void f() {}
};

struct S2 {
  int n;
};

int main() {
  const S s{};

  s.[:^^S::f:](); // ng、非constメンバ関数の呼び出し
  s.[:^^S2::n:];  // ng、別のクラスのメンバへのアクセス
}
```

## 型の象嵌

`[:r:]`に`template`が先行せず`::`が後に続かない形式であり、（`typename`が先行しない場合は）型のみが許容される文脈にある場合、その象嵌は型の象嵌（Type Splicing）です。これは象嵌型指定子（splice-type-specifier）と呼ばれ、式ではありません。

象嵌型指定子の文法は次のように定義されています

```
splice-type-specifier:
  typename(opt) splice-specifier
  typename(opt) splice-specialization-specifier
```

`typename`が先行しない象嵌型指定子は型のみが許容される文脈においてのみ象嵌型指定子として扱われます。

```cpp
template <std::meta::info R>
void tfn() {
  // 型の象嵌ではない
  typename [:R:]::type m;  // ok、typenameは[:R:]::typeに適用される
}

struct S {
  using type = int;
};

void fn() {
  [:^^S::type:] *var;           // ng、[:^^S::type:]は象嵌式（型のみが許容される文脈ではない）
  typename [:^^S::type:] *var;  // ok、int*型の変数宣言（型の象嵌）
}

using alias = [:^^S::type:];    // ok、型のみが許容される文脈（型の象嵌）
```

これらの2つの形式においては、内包する象嵌が示すものが型やテンプレートである必要があります

- `typename(opt) splice-specifier`: 象嵌（`splice-specifier`）は、型・クラステンプレート・エイリアステンプレートのいずれかを示す
- `typename(opt) splice-specialization-specifier`: 象嵌特殊化指定子（`splice-specialization-specifier`）内の象嵌（`splice-specifier`）は、クラステンプレートかエイリアステンプレートのどちらかを示す

それぞれの内包する象嵌が示すものを`T`とすると、2つの形式の象嵌はそれぞれ次のものを示します

- `typename(opt) splice-specifier`: `T`
- `typename(opt) splice-specialization-specifier`: 象嵌特殊化指定子のテンプレート引数リストを`<Args...>`として、`T<Args...>`

象嵌型指定子は、型やテンプレートを指定可能な場所でそれを表現している映象を象嵌するのに使用できます。その際、型か式かあいまいになる場合は`typename`を前に指定します。

```cpp
constexpr auto r = ^^int;

auto f() -> [:r:] { // ok、関数の戻り値型
  return 1;
}

int main() {
  typename [:r:] n = 0; // ok、変数宣言の型
}
```

テンプレートあるいはテンプレート特殊化の象嵌の例

```cpp
constexpr auto r = ^^std::vector;

int main() {
  // CTADによるvector<int>宣言
  typename [:r:] vec1 = {1, 2, 3};

  // 要素型を指定したvector<int>の宣言
  typename [:r:]<int> vec2 = {1, 2, 3};
}
```

その他、`using enum`宣言でも使用できます

```cpp
enum class E {
  A, B, C
};

int main() {
  using enum [:^^E:]; // ok
  auto e = A;  // ok
}
```

### 型要件

文法的には別の定義ではあるものの見た目は同じ形式をとる型の象嵌として、コンセプト定義時の`requires`節における型要件の指定があります。

```cpp
template<typename T>
concept C = requires {
  typename T::type;     // 入れ子型::typeの要件
  typename [: T::r :];  // T::rが映象でありその象嵌が型を示す場合に満たされる
  typename [: T::r :]<int>;  // T::rがZ<int>が型となるようなテンプレートZの映象である場合に満たされる
};
```

コンセプトの型要件においては`typename`を省略できません。この場合、`T::r`が映象である必要があり、なおかつその象嵌結果が型を示していないとその要件は満たされず`false`になります。

```cpp
template<typename T>
concept C = requires {
  typename [: T::r :];
};

struct S {
  static constexpr std::meta::info r = ^^int;
};

// ::rが型の映象ではない
struct B1 {
  static constexpr std::meta::info r = ^^::;
};

// ::rがmeta::info型の値ではない
struct B2 {
  static constexpr int r = 0;
};

static_assert(C<S>);
static_assert(C<B1> == false);
static_assert(C<B2> == false);
```

`requires`節の中は評価されない文脈ですが、象嵌のオペランドの定数式は評価されます。ただし、その定数式内部かつコンセプト定義の外側で起こるようなエラーはハードエラーになり、コンパイルエラーになります（例えば`consteval`関数呼び出しなど）。

## ネストした名前へのアクセス

`[:r:]`に`::`が続く場合、その象嵌はネストした名前の象嵌です。これは象嵌スコープ指定子（splice-scope-specifier）と呼ばれ、式ではありません。

象嵌スコープ指定子の文法は次のように定義されています

```
nested-name-specifier:
  ...
  splice-scope-specifier ::

splice-scope-specifier:
  splice-specifier
  template(opt) splice-specialization-specifier
```

象嵌もしくは象嵌特殊化指定子に`::`が続く場合は象嵌スコープ指定子として解釈されます。特に、`::`が続く場合は他の形式よりもこちらの形式としての解釈が優先されます。

`template(opt) splice-specialization-specifier`の形式においては、`template`を省略可能なのはその前に`typename`が置かれている場合に限ります。

これらの2つの形式においては、内包する象嵌が示すものが型や名前空間である必要があります

- `splice-specifier`: 象嵌（`splice-specifier`）は、クラス型・列挙型・名前空間のいずれかを示す
- `template(opt) splice-specialization-specifier`: 象嵌特殊化指定子（`splice-specialization-specifier`）内の象嵌（`splice-specifier`）は、クラステンプレートかエイリアステンプレートのどちらかを示す
    - そのテンプレートを`T`、象嵌特殊化指定子のテンプレート引数リストを`<Args...>`とすると、`T<Args...>`は次のいずれか
        - クラス型または列挙型となるクラステンプレートの特殊化
        - エイリアステンプレートの特殊化

2つの形式の象嵌はそれぞれ次のものを示します

- `splice-specifier`: 象嵌が示すクラス型・列挙型・名前空間
- `template(opt) splice-specialization-specifier`: `T<Args...>`の基礎エンティティ

象嵌スコープ指定子は、映象が表現しているものにネストしているものにアクセスする際に使用できます。`std::meta::members_of`などを駆使すれば映象の状態でアクセスすることもできなくはないですが、アクセスするものとしたい場所が決まっている場合はこちらの象嵌を使用するのが簡単です。

```cpp
template <int V>
struct S {
  static constexpr int s = V;
  using type = int;
};

int v1 = [:^^S<1>:]::s;           // ok
int v2 = template [:^^S:]<2>::s;  // ok、templateは象嵌スコープ指定子の一部

typename [:^^S:]<3>::type v3 = 3; // ok、typenameは::typeに適用されている
template [:^^S:]<3>::type v4 = 4; // ok、templateは象嵌スコープ指定子の一部

typename template [:^^S:]<3>::type v5 = 5;  // ok、v3と同じ

[:^^S:]<3>::type v6 = 6;  // ng、<は比較演算子
```

列挙型の例

```cpp
enum class E {
  A, B, C
};

E e = [:^^E:]::A; // ok
```

## 名前空間のみが許容される文脈

`[:r:]`の形式（`typename`/`template`が先行せず、`::`が後に続かない）は名前空間のみが許容される文脈に置くことができます。これは象嵌式でも型の象嵌でもありません。

そのような場所の一つは、名前空間エイリアスの宣言です。

```cpp
namespace A = [:^^std:];  // ok、std名前空間のエイリアスAの宣言
```

名前空間エイリアス宣言の`=`の右辺には名前空間名を指定しますが、ここに名前空間を表現している映象による象嵌を指定することもできます。

この場合の象嵌はグローバル名前空間以外の名前空間を示すものである必要があります。

```cpp
namespace NS {
  int N = 0;
}
namespace A = NS;

namespace NG = [:^^:::];    // ng、グローバル名前空間のエイリアスは宣言できない
namespace OK1 = [:^^A:];    // ok、名前空間NSのエイリアス
namespace OK2 = [:^^OK1:];  // ok、名前空間NSのエイリアス

OK2::N; // ok
```

名前空間エイリアスの映象は名前空間の映象とは異なりますが、その象嵌はエイリアス先の名前空間を示すものになります。

名前空間のみが許容される文脈のもう一つは、`using namespace`ディレクティブです。

```cpp
using namespace [:^^std:];  // ok、using namespace std;
```

こちらの場合の象嵌もグローバル名前空間以外の名前空間を示すものである必要があります。また、ここでの象嵌はテンプレートパラメータに依存するもの（後述）であってはなりません。

```cpp
void f() {
  using namespace [:^^:::]; // ng、グローバル名前空間をusingできない
}

template<typename T>
void g() {
  using namespace [: parent_of(^^T) :]; // ng、テンプレートパラメータに依存している
}
```

## `template`と`typename`

象嵌における`template`と`typename`の指定は、その形式によらず象嵌が何を示すものなのかについてのコンパイラ向けの注釈であり、これまでのテンプレートの依存名に対する`template`/`typename`の用法と意味合いは変わりません。

- `typename [:r:]`: `[:r:]`が型を示すことを指示する
- `template [:r:]`: `[:r:]`がテンプレートを示すことを指示する

これにより、`typename [:r:]`は型と式が曖昧になる文脈で型であることが確定し、`template [:r:]<Args...>`のように続く`<`を構文解析においてテンプレート引数リストの開始として特別扱いすることができます。

基本的にこの理解で問題ないのですが、若干そこから外れる場合もあります

- コンセプトの型制約: `typename`が必須であり、意味が異なる
- 象嵌スコープ指定子における`typename`: `typename template[: r :]<Args...>::T`では、`typename`は象嵌にかかっていないが、`typename`があると`template`を省略できる
- CTADにおけるプレースホルダ型として扱われるかどうか

最後のCTADのプレースホルダ型として扱われるかどうかは、`template`と`typename`で変化します。

```cpp
constexpr auto r = ^^std::vector;

int main() {
  // CTADによるvector<int>宣言
  typename [:r:] vec1 = {1, 2, 3};  // ok
  template [:r:] vec2 = {1, 2, 3};  // ng
}
```

`template [:r:]`は`[:r:]`を型ではなくテンプレートとして扱うことを指示するものであるため、象嵌結果はCTADにおけるプレースホルダ型として扱われず、CTADできません。

### テンプレート引数リストにおける注意点

テンプレート引数に渡すものを象嵌で指定することはできますが、テンプレート引数リストは型と式（定数テンプレートパラメータ、NTTP）の両方を渡すことができるため追加の制約があります。

- 型を渡す場合: `typename`が必須
- 値を渡す場合: かっこで囲む
- テンプレートを渡す場合: `🤔`

```cpp
using V1 = std::vector<[:^^int:]>;          // ng
using V2 = std::vector<typename [:^^int:]>; // ok
```

```cpp
template<auto V>
struct S {};

constexpr int N = 10;

using T1 = S<[:^^N:]>;    // ng
using T2 = S<([:^^N:])>;  // ok

template<typename T>
struct C {
  static constexpr int N = 20;
};

using T3 = S<(template [:^^C:]<int>::N)>;  // ok
```

すなわち、テンプレート引数リストにおいては式を区別するための注釈として`()`が必要になります。`T3`の例を見るとその必要性を察することができるのではないかと思います。

なお、テンプレートの映象を象嵌してテンプレートテンプレートパラメータに渡すことはできません。

```cpp
template<template<typename T> typename TT>
struct S{};

template<typename T>
struct C{};

using T1 = S<C>;                // ok
using T2 = S<[:^^C:]>;          // ng
using T3 = S<template [:^^C:]>; // ng
using T4 = S<typename [:^^C:]>; // ng
```

象嵌でこれを行う方法はありませんが、`std::meta::substitute()`を使用すれば同等の事を行えます。

```cpp
using namespace std::meta;

using T = [:substitute(^^S, {^^C}):]; // ok、S<C>と等価
```

## テンプレートパラメータへの依存

象嵌はそのオペランドの定数式が値依存である場合に、象嵌そのものもテンプレートパラメータ依存になります。

象嵌特殊化指定子の場合、象嵌がテンプレートパラメータ依存である場合に加えて、テンプレート引数リスト内のいずれかがテンプレートパラメータ依存である場合もテンプレートパラメータ依存になります。

象嵌式、型の象嵌、象嵌スコープ指定子などは、内包する象嵌（象嵌特殊化指定子）がテンプレートパラメータ依存である場合にテンプレートパラメータ依存になります。特に象嵌式の場合、その象嵌がテンプレートパラメータ依存であれば型依存であり値依存の式になります。

テンプレートパラメータ依存である象嵌は、対応するテンプレートがインスタンス化される際に処理されます。象嵌スコープ指定子の場合、関連する名前の探索もインスタンス化時まで遅延されます。

```cpp
template<auto T, auto NS>
void fn() {
  // [:T:]はテンプレートパラメータ依存の象嵌であり
  // [:T:]<1>もまたテンプレートパラメータ依存の象嵌特殊化指定子
  using A = [:T:]<1>;

  // [:NS:]はテンプレートパラメータ依存の象嵌
  // [:NS:]::もテンプレートパラメータ依存の象嵌スコープ指定子
  using B = [:NS:]::template TCls<1>;
}

namespace N {
  template <auto V>
  struct TCls { 
    static constexpr int v = V;
  };
}

int main() {
  fn<^^N::TCls, ^^N>(); // ok
}
```
```cpp
template<template<class> class X>
struct S {
  // テンプレートパラメータ依存のメンバ宣言
  [:^^X:]<int, float> m;
};

template<class>
struct V1 {};

template<class, class = int>
struct V2 {};

S<V1> s1; // ng、テンプレートパラメータの数が合わない
S<V2> s2; // ok
```

### 依存名前空間

名前空間エイリアスは、それを導入する名前空間エイリアス定義において次のいずれかの場合に依存名前空間エイリアスとなります

- 修飾名前空間指定が依存修飾名
- 象嵌がテンプレートパラメータ依存

名前空間名は、それが依存名前空間エイリアスを指すものである場合に依存名前空間になります。

依存名前空間や依存名前空間エイリアスを介したスコープ解決においては、関連する名前の探索は対応するテンプレートのインスタンス化時まで遅延されます。

```cpp
template<std::meta::info R>
int fn() {
  // [:R:]はテンプレートパラメータ依存の象嵌
  namespace Alias = [:R:];

  // Aliasは依存名前空間エイリアス
  return typename Alias::T{};
}

namespace NS {
  using T = int;
}

int a = fn<^^NS>(); // ok
```

テンプレートパラメータに依存しうるような名前空間やそのエイリアスというのはこれまで存在しなかったのですが、映象とそれを用いた象嵌が名前空間エイリアス定義を行えるためC++26からは発生しうるものになります。

前述のように、`using namespace`ディレクティブにおいては対象の名前空間の指定として象嵌を使用できるものの、それがテンプレートパラメータ依存であることは禁止されています。加えて、依存する名前空間あるいは依存する名前空間エイリアスを`using namespace`ディレクティブで使用することもできません。

```cpp
template<std::meta::info R>
void fn() {
  namespace Alias = [:R:];  // ok
  using namespace Alias;  // ng
}
```

## 象嵌の制限

象嵌は`std::meta::info`型の定数式に依存するため、テンプレートパラメータに依存する可能性があります。テンプレートパラメータに依存するようなもののコンパイルに関してはテンプレートの文脈でも登場していましたが、象嵌がより広い場所で使用可能であることで、プログラムコードのテンプレートへの依存がより多くの場所で発生します。

例えば、依存名前空間は静的リフレクション機能によって新しく生じたものです。

このようなテンプレートパラメータに依存する象嵌に関しては、実装可能性やその実用性などの経験が不足しているため、ユースケースや影響が不透明なところでは使用制限が設けられている場合があります。

### コンストラクタ・デストラクタの映象の象嵌

`std::meta::members_of()`などを使用するとクラスのコンストラクタの映象を取得することができます。しかし、コンストラクタの映象を象嵌することはC++26では禁止されています。

```cpp
using namespace std::meta;

struct S {
  S(int) {}
};

// コンストラクタの映象を取得することはできる
constexpr info r = (members_of(^^S, access_context::current()) | std::views::filter(is_constructor)).front();

int main() {
  [:r:](0); // ng
}
```

デストラクタについても同様です。

これは、例えばアドレスを取得しようとしたり呼び出そうとしたときなどに何が起こるか、起こるべきかなどについて急いで決めないためです。

### 象嵌による名前空間の定義

名前空間の定義時に、その名前空間名として象嵌を使用することはできません。

```cpp
namespace A {}
constexpr std::meta::info NS_A = ^^A;

namespace B {
  namespace [:NS_A:] {  // ng
  }
}
```

これは、このような場合に`B::A`とすべきか`::A`の再オープンとすべきか、あるいはそのユースケースが不透明であったためです。

### `using enum`/`using namespace`ディレクティブでのテンプレートパラメータ依存の象嵌の使用

`using enum`ディレクティブはC++20の導入時点から、その列挙型として依存型を指定することはできませんでした。

この制限がテンプレートパラメータ依存の象嵌に対しても拡張され、また`using namespace`ディレクティブにも導入されます。

```cpp
template <std::meta::info R>
void fn1() {
  using enum [:R:]::EnumCls;  // ng
}

template <std::meta::info R>
void fn2() {
  using namespace [:R:];      // ng
}
```

### テンプレートパラメータ宣言での使用

コンセプトの映象を取得することはできますが、それをテンプレートパラメータ宣言内に象嵌することは禁止されています。

```cpp
template <typename T>
concept C = requires { requires true; };

template <std::meta::info R>
struct Outer {
  template<template [:R:] S> // ng
  struct Inner { /* ... */ };
};
```

これを許可すると構文解析時にテンプレートパラメータが型なのかそうでないのかを判定できなくなるためです。

上記のようなコードは次のように書き直すことでやりたいことを達成できます

```cpp
template <std::meta::info R>
struct Outer {
  template<typename S>
    requires template [:R:]<S>  // ok
  struct Inner { /* ... */ };
};
```

### 指示付き初期化における指示子としての使用

クラスメンバの映象を指示付き初期化における指示子として象嵌することは禁止されています。

```cpp
struct S { int a; };

constexpr S s = {.[:^^S::a:] = 2};  // ng
```

現時点ではテンプレートパラメータに依存する象嵌について実装経験が足りていないため、現時点でのテンプレートパラメータに依存する象嵌に関しての問題等を確認した後で、改めて許可される予定です。

\clearpage

# リフレクション機能によるメタプログラミングを支援する言語機能

この章では、静的リフレクション機能と非常に関連するC++26で追加された2つの言語機能について紹介します。

## `template for`

展開文（expansion statement）は、コンパイル時にイテレーション可能なものに対して、その要素ごとに文を繰り返し生成する機能です。通常の`for`文はコンパイル時でも実行時でも`range`の各要素に対して文の実行を繰り返しますが、展開文は文の生成を繰り返します。

展開文は範囲`for`文とほとんど同じ構文です。ただし、`for`ではなく`template for`を使用します。

```cpp
template for (auto elem : std::make_tuple(0, 'a', 3.14)) {
  std::println("{}", elem);
}
```

構文定義は次のようになっています

```
template for (init-statement(opt) for-range-declaration : expansion-initializer) compound-statement
```

この構文定義自体は`template for`と`expansion-initializer`でできることを除けば範囲`for`文と同じです。

例えば初期化文（`init-statement`）を持つことができます。

```cpp
template for (auto tup = std::make_tuple(0, 'a', 3.14); auto elem : tup) {
  std::println("{}", elem);
}
```

ただし、この初期化文は展開対象ではなく、コンパイル時かつ展開前に一度だけ評価されます。

展開文はどこに書かれていても必ずコンパイル時に実行（展開）されます。一方、展開文の展開ではその本体内の文は実行（評価）されず、単に文としてその場所に順番に展開されます。展開後の文は、定数式の評価中あるいは実行時にそこに実行が到達した際に初めて実行されます。

上記の例は次のように各イテレーションをべた書きしたのと概ね等価になります

```cpp
auto tup = std::make_tuple(0, 'a', 3.14);
{
  auto elem = std::get<0>(tup);
  std::println("{}", elem);
}
{
  auto elem = std::get<1>(tup);
  std::println("{}", elem);
}
{
  auto elem = std::get<2>(tup);
  std::println("{}", elem);
}
```

展開文の展開処理は、コンパイルが展開文に到達したタイミングで行われます。これは定数式評価がそこに到達したタイミングよりも前であり、展開対象の`expansion-initializer`はその時点でサイズが判明しているものである必要があります。ただし、その要素自体は展開時点で確定している必要はありません。

展開文は展開対象の`expansion-initializer`の種類によって3つのタイプに分類され、それぞれ動作が異なります。

### リストの展開

`expansion-initializer`が波かっこリスト`{ ... }`である場合、列挙展開文（enumerating expansion statement）と呼ばれます。

```cpp
template for (auto elem : {0, 'a', 3.14}) {
  ...
}
```

イテレーション対象のものは初期化子リストと同じ形のリストですが、これは`std::initializer_list`にはならず、各要素はそれぞれ異なる型を持つことができます。

列挙展開文は波かっこのリストの各要素に対して次のように展開されます

```cpp
{
  init-statement
  S_0
  ...
  S_N-1
}
```

`N`は波かっこリストの要素数で、各`S_i`は波かっこリストの`i`番目の要素`E_i`に対して次のような文です

```cpp
{
  for-range-declaration = E_i ;
  compound-statement
}
```

`for-range-declaration`は展開文の`:`の左側のループ変数の宣言で、`compound-statement`は展開文の本体の文です。

例えば次の展開文は

```cpp
template for (auto elem : {0, 'a', 3.14}) {
  std::println("{}", elem);
}
```

次のようなコードとして展開されます

```cpp
{
  // init-statement があればここに配置

  {
    auto elem = 0;
    std::println("{}", elem);
  }
  {
    auto elem = 'a';
    std::println("{}", elem);
  }
  {
    auto elem = 3.14;
    std::println("{}", elem);
  }
}
```

この場合のイテレーション対象の波かっこリストは別の何かに評価されるのではなく、その各要素に対して直接的に上記のような文の展開を行います。

一方でリストの各要素には任意の式（これは定数式である必要もない）を指定できるためかなり柔軟です。例えばパラメータパックの展開によってリストを作成することができます。

```cpp
template <typename... Ts>
void print_all(Ts... elems) {
  template for (auto elem : {elems...}) {
    std::println("{}", elem);
  }
}
```

この場合、パック`elems`の各要素に対して先ほどのように展開文の生成が行われます。

列挙展開文においては実際のイテレーションは発生せず、イテレーション対象の波かっこリストは構文的なリストでしかありません（リストの取得のために何かしらの式の評価を必要としない）。リストの各要素やループ変数の初期化、あるいは展開文本体まで、定数式で実行されたり実行可能であることは要求されません。

### `range`の展開

`expansion-initializer`が何らかの式であり、それが`range`である場合、反復展開文（iterating expansion statement）と呼ばれます。

この`expansion-initializer`が`range`であるというのは厳密には正しくないのですが、範囲`for`文でイテレーション可能なものであれば反復展開文として処理されます。

反復展開文は`range`の各要素に対して次のように展開されます

```cpp
{
  init-statement
  constexpr(opt) decltype(auto) range = (expansion-initializer);
  constexpr(opt) auto begin = begin-expr;

  S_0
  ...
  S_N-1
}
```

`N`は`range`の要素数で、各`S_i`は`i`番目の要素に対して次のような文です

```cpp
{
  constexpr(opt) auto iter = begin + decltype(begin - begin){i};
  for-range-declaration = *iter;
  compound-statement
}
```

`range`の要素数`N`はコンパイル時に求められる必要があり、`i`の値も定数（prvalue）です。

`constexpr(opt)`は説明のための独自構文で、ループ変数の宣言（`for-range-declaration`）において`constexpr`が指定されている場合に`constexpr`が付加されることを表しています。

例えば次の展開文は

```cpp
template for (constexpr auto elem : std::array{1, 2, 3}) {
  std::println("{}", elem);
}
```

次のようなコードとして展開されます

```cpp
{
  // init-statement があればここに配置
  constexpr decltype(auto) range = (std::array{1, 2, 3});
  constexpr auto begin = range.begin();

  {
    constexpr auto iter = begin + std::ptrdiff_t{0};
    constexpr auto elem = *iter;
    std::println("{}", elem);
  }
  {
    constexpr auto iter = begin + std::ptrdiff_t{1};
    constexpr auto elem = *iter;
    std::println("{}", elem);
  }
  {
    constexpr auto iter = begin + std::ptrdiff_t{2};
    constexpr auto elem = *iter;
    std::println("{}", elem);
  }
}
```

反復展開文においては任意の`range`の各要素についての文の生成を行えます。

少しわかりづらいですが、ループ変数の宣言に`constexpr`が指定されていなくても、展開対象の`range`のサイズはコンパイル時に求められる必要があります。一方、`range`そのものやイテレータからの各要素の取得は定数式で実行できる必要はありません。

反復展開文においては反復対象の`range`のサイズがコンパイル時に確定しなければならないため、基本的にはループ変数の宣言に`constexpr`を付加するのがデフォルトです。

付加する必要がない、あるいは外す必要があるのは、コンパイル時にサイズが確定するものの実行時にしかイテレーションできないような`range`を展開しようとする場合です。

これは、実行時に取得できる`std::array`が該当します。

```cpp
// 非constexpr関数
auto f() -> std::array<int, 3> {
  return {1, 2, 3};
}

int main() {
  // constexprを付加するとコンパイルエラーになる
  template for (auto elem : f()) {  // ok
    std::println("{}", elem);
  }
}
```

`constexpr`を外す必要があるのはこのようなコーナーケースにおいてのみなので、基本的には付加するのをデフォルトにしましょう。

### コンパイル時`std::vector`使用時の注意

反復展開文は静的リフレクション機能と相性が良く、特に`std::vector<std::meta::info>`を返すようなメタ関数に対して使用することができます。

ただし、展開文による展開そのものはコンパイル時に行われるものの、展開後の文はそれとは別のタイミングの実行時に実行される（可能性がある）ため、コンパイル時の`std::vector`を実行時に持ち越すことができない問題が発生します。

```cpp
using namespace std::meta;

struct S {
  int n;
  void f();
};

int main() {
  constexpr auto ctx = access_context::current();

  // members_of()の結果
  template for (constexpr auto r : members_of(^^S, ctx)) {  // ng
    std::println("{}", display_string_of(r));
  }
}
```

先ほど見たように反復展開文（というか展開文すべて）は範囲`for`と同様の言語組み込みマクロのような糖衣構文であり、通常の式と文によるコードに展開されます。そのため、コンパイル時`std::vector`を変数に受けて使用するような文が展開されます。

```cpp
{
  // rangeは定数式内で解放される必要がある
  constexpr decltype(auto) range = (members_of(^^S, ctx));  // ng

  ...
}
```

これはC++のコンパイル時実行がコンパイル時に割り当てたメモリを実行時に持ち越す方法を提供していないことが原因です。この解決は模索されているもののC++26には間に合わないため、`<meta>`にある`std::define_static_array()`（あるいは`std::define_static_string()`）が当座の回避策として使用できます。

```cpp
using namespace std::meta;

struct S {
  int n;
  void f();
};

int main() {
  constexpr auto ctx = access_context::current();

  template for (constexpr auto r : std::define_static_array(members_of(^^S, ctx))) {  // ok
    std::println("{}", display_string_of(r));
  }
}
```

この例の場合、イテレーションの各要素はコンパイル時専用の`std::meta::info`であるため、ループ変数の宣言には`constexpr`も必要です。

```{style=planetext}
S::n
void S::f()
constexpr S::S()
constexpr S::S(const S&)
constexpr S& S::operator=(const S&)
constexpr S::S(S&&)
constexpr S& S::operator=(S&&)
constexpr S::~S()
```

C++26からは実は他のコンテナも定数式で使用できるようになっていますが、展開文で使用する場合は同様の対策が必要です。

### 構造化束縛可能なものの展開

列挙展開文でも反復展開文でもないものは分解展開文（destructuring expansion statement）として処理されます。

分解展開文は`expansion-initializer`を構造化束縛によって分解します。

次のように展開されます

```cpp
{
  init-statement
  constexpr(opt) auto&& [u_0, u_1, ..., u_N-1] = expansion-initializer;
  
  S_0
  ...
  S_N-1
}
```

`N`は構造化束縛の数で、各`S_i`はその`i`番目の束縛`u_i`に対して次のような文です

```cpp
{
  for-range-declaration = vi;
  compound-statement
}
```

`vi`は`u_i`に対して次のどちらかです

- `expansion-initializer`が左辺値である場合: `u_i`
- そうでない場合: `static_cast<decltype(u_i)&&>(u_i)`

`constexpr(opt)`は反復展開文と同様にループ変数の宣言（`for-range-declaration`）において`constexpr`が指定されている場合に`constexpr`が付加されることを表しています。

`constexpr`構造化束縛はC++26の機能ですが、ここでは単に構造化束縛宣言で`constexpr`指定できるようになっただけだと考えて問題ないはずです。

例えば次の展開文は

```cpp
struct S {
  int i;
  short s;
  signed char c;
};

int main() {
  S s{ .i = 32, .s = 16, .c = 8};

  template for (auto x : s) {
    std::println("{}", x);
  }
}
```

次のようなコードとして展開されます（展開文に対応する部分だけを示します）

```cpp
{
  // init-statement があればここに配置
  auto&& [u_0, u_1, u_2] = s;

  {
    auto x = u_0;
    std::println("{}", x);
  }
  {
    auto x = u_1;
    std::println("{}", x);
  }
  {
    auto x = u_2;
    std::println("{}", x);
  }
}
```

他の2つの展開文の形式にマッチせず、`expansion-initializer`が構造化束縛可能ではない場合、コンパイルエラーになります。

分解展開文においては、ループ変数の宣言に`constexpr`が指定されていなければ、構造化束縛で分解する対象やその要素、展開文本体まで、展開時に定数式で実行されたり実行可能であることは要求されません。構造化束縛による分解の数はその対象がコンパイル時に利用可能かどうかとは関係なく、その型から決定できるためです。

ループ変数の宣言に`constexpr`が指定されている場合は構造化束縛で分解する対象と各値の取得はコンパイル時に実行可能である必要がありますが、その場合でも展開文本体が展開時に定数式で実行されるわけではありません。

### コンパイル時世界と実行時世界の橋渡し

3つの展開文の形式全てにおいて展開文の展開のためのイテレーションそのものはコンパイル時に実行できる必要があるものの、展開される文そのものは展開時（コンパイル時）に実行可能である必要はありません。

通常の`for`文（範囲`for`含む）自体も定数式で評価可能であり、`consteval`関数内などに書かれていればコンパイル時専用の値をイテレーションすることができます。しかし、その場合はイテレーション対象から`for`文の本体まで、同じ定数式の評価内で評価され、評価可能である必要があります。

例えば、映象のリストを返すメタ関数のイテレーションを通常の`for`で行う場合、`for`文の本体およびその実行は定数式である必要があります。この制限により、メタ関数の呼び出しと実行時処理（`std::println()`など）を同時に記述することができません。

```cpp
using namespace std::meta;

struct S {
  int n;
  void f();
};

constexpr void f() {
  // ng、コンパイル時専用の値を非constexpr変数で使用しようとしている
  for (auto r : std::define_static_array(members_of(^^S, access_context::current()))) {
    std::println("{}", display_string_of(r));
  }
}

consteval void g() {
  // std::define_static_array()は不要になる
  for (auto r : members_of(^^S, access_context::current())) {
    std::println("{}", display_string_of(r)); // ng、定数式で実行できない
  }
}

int main() {
  f();
  g();
}
```

展開文自体は`consteval`コンテキストの中にある必要はなく、展開結果は実行時にも実行可能です。

```cpp
void f() {
  template for (constexpr auto r : std::define_static_array(members_of(^^S, access_context::current()))) {
    std::println("{}", display_string_of(r));
  }
}

int main() {
  f();  // ok
}
```

また、展開文の展開はそれがコンパイルされる際に一度だけ行われます。その場所に後から定数式および実行時に到達した時には、展開後の文を逐次実行することになります。通常の`for`文は実行が到達するごとに毎回実行されるため、この点も異なります。

展開文のこのような性質によって、コンパイル時にしか使用できないもの（コンパイル時専用の値など）を実行時の文脈に移行することができ、展開文はコンパイル時世界と実行時世界の丁度狭間に位置しています。

### `break`/`continue`

展開文は通常の`for`文にならって`break`/`continue`ラベルをサポートしています。これは展開文のループの意味においてループ脱出と中断を行うものですが、展開文のループが特殊なことによって少し理解が難しい部分があります。

展開文における`break`/`continue`ラベルはそれぞれ展開後のコードに対して作用します。`break`は最後の展開の直後にジャンプし、`continue`は次の展開（ある場合）の先頭にジャンプします。

```cpp
int main() {
  template for (auto v : {1,2,3,4,5,6,7,8,9}) {
    if (v % 2 == 0) continue;
    std::println("v: {} ", v);
    if (v % 5 == 0) break;
  }
}
```
```{style=planetext}
v: 1 
v: 3 
v: 5 
```

少しイメージしづらいですが、`template for`内の`break`/`continue`は展開を行うループをスキップするのではなく、展開後の各展開要素（各ケースで`S_i`と呼ばれていた文単位）の前後に対してジャンプするものです。`break`は最後の展開の直後にジャンプし、`continue`は次の展開（あれば）の開始位置にジャンプします。

`goto`を使って無理やり書くと上記のコードは次のような展開結果を生成します

```cpp
{
  {
    if (1 % 2 == 0) goto expansion_1;
    std::println("v: {} ", 1);
    if (1 % 5 == 0) goto template_for_end;
  }
expansion_1:
  {
    if (2 % 2 == 0) goto expansion_2;
    std::println("v: {} ", 2);
    if (2 % 5 == 0) goto template_for_end;
  }
expansion_2:
  {
    if (3 % 2 == 0) goto expansion_3;
    std::println("v: {} ", 3);
    if (3 % 5 == 0) goto template_for_end;
  }
expansion_3:
  {
    if (4 % 2 == 0) goto expansion_4;
    std::println("v: {} ", 4);
    if (4 % 5 == 0) goto template_for_end;
  }
expansion_4:
  {
    if (5 % 2 == 0) goto expansion_5;
    std::println("v: {} ", 5);
    if (5 % 5 == 0) goto template_for_end;
  }

expansion_5:
  // 以下略
  {
    ...
  }
  ...

template_for_end:
}
```

ラベルの扱いは3つの展開文の形式全てで同じです。

## `consteval`ブロック

`consteval`ブロックは任意の場所で定数式の評価をトリガーできるようにする機能です。

```cpp
consteval {
  auto r = ^^int; // ok
}
```

これは`static_assert`とラムダ式による次のようなコードの糖衣構文であり、`static_assert`が置ける場所であれば`consteval`ブロックも置くことができます。

```cpp
// これは
consteval {
  ...
}

// こう書いたかのように評価される
static_assert(
  (
    []() -> void consteval {
      ...
    }(),
    true
  )
);
```

`consteval`ブロックの評価は`static_assert`同様にコンパイルが及んだタイミングで評価されます。これは定数式の評価がそこに到達するタイミングとは異なり、関数の中に書かれている場合はそれよりも早いタイミングです。

```cpp
consteval {
  ... // (1)
}

struct S {
  consteval {
    ... // (2)
  }
};

void f() {
  consteval {
    ... // (3)
  }
}

consteval void g() {
  consteval {
    ... // (4)
  }
}

consteval {
  ... // (5)
}

int main() {
  g();
}
```

この例において、各`consteval`ブロックは個別かつ順番に評価され、その数字の順番で1度だけ評価されます。例えば、`g()`の内部の(4)が(5)の後に評価されたり、2回評価されたりすることはありません。

C++26では、テンプレート内部の`static_assert(false)`の評価がテンプレートのインスタンス化のタイミングまで遅延されるようになっているため、`consteval`ブロックも同様にテンプレート内部ではそのテンプレートがインスタンス化されるまでは何の効果も及ぼしません。

```cpp
template<typename T>
struct S {
  consteval {
    // printlnは定数式で実行できないが、ここではまだエラーにならない
    std::println("{}", "output");
  }
};

constexpr std::size_t N = sizeof(S<int>); // ng、constevalブロック内でエラー
```

`if constexpr`はテンプレートのインスタンス化抑制であるため、分岐がインスタンス化されなければ`consteval`ブロックも評価されません。

```cpp
template<typename T>
void f() {
  if constexpr (is_same_type(^^T, ^^int)) {
    consteval {
      std::println("{}", "output");
    }
  }
}

int main() {
  f<double>();  // ok、constevalブロックはインスタンス化されない
}
```

ただし、`if consteval`の分岐についてはどちらにあっても必ず評価されます。これはインスタンス化待ちによる留保が無いためです。

```cpp
void f() {
  if consteval {
    consteval {
      std::println("{}", "output"); // ng
    }
  }
}

void g() {
  if not consteval {
    consteval {
      std::println("{}", "output"); // ng
    }
  }
}
```

`consteval`ブロック内部は`consteval`ラムダ式の内部であるため、`consteval`関数内部と同等です。その内部は必ず定数式となり、ブロックの実行は必ず定数式の一連の評価の中に位置づけられます。

```cpp
consteval {
  auto r = ^^::;  // ok
  auto vec = members_of(r, access_context::current()); // ok
}

constexpr void f() {
  // constexprが必要
  constexpr auto r = ^^::;  // ok

  // コンパイル時vectorを実行時文脈に残せない
  constexpr auto vec = members_of(r, access_context::current()); // ng
}
```

`consteval`ブロック内部はラムダ式の内部にあることにより、関数ローカルスコープでできないことは`consteval`ブロック内でもできません。

```cpp
consteval {
  // 関数宣言はできる
  void f();     // ok

  // ローカルクラス宣言もできる
  struct S {};  // ok

  // クラステンプレートは宣言できない
  template<typename T>
  struct U{};   // ng

  // コンセプトも宣言できない
  template<typename T>
  concept C = true; // ng
}
```

`consteval`ブロックから値を返すことはできないため、`consteval`ブロックを使用する意味があるのは何か副作用を伴う定数式を実行する場合です。しかし、C++の定数式の評価は副作用を伴わないものであるため既存の定数式でできる範囲のことは、`consteval`ブロックを使用して行う意味はありません。

したがって、`consteval`ブロックはほとんど次章の`meta::define_aggregate()`のための機能です。

\clearpage

# `define_aggregate`

C++26の静的リフレクション機能においてコード生成のための主要な機能は象嵌です。C++26ではクエリ方法の整備がメインでコード生成側の機能の整備はC++29以降で本格化する予定ですが、C++26で利用可能なコード生成機能のもう一つがライブラリ関数である`meta::define_aggregate()`です。

`meta::define_aggregate()`は定義を持たない（まだ不完全型な）クラス型（共用体・構造体を含む）の定義を完成させる関数です。前章の`consteval`ブロックと組み合わせると、ほぼ任意の場所でクラス型の定義を生成することができます。

ただし、名前が示すようにクラスとして生成できるのは集成体型のみです。定義に注入できるのは`public`な非静的メンバ変数のみで、メンバ関数など他のものは注入できません。

```cpp
union U;

consteval {
  define_aggregate(^^U, {
    data_member_spec(^^int),
    data_member_spec(^^char),
    data_member_spec(^^double),
  });
}

// Uは次のように定義されたのと等価になる
// union U {
//   int _0;
//   char _1;
//   double _2;
// };

template<typename T>
struct S;

consteval {
  define_aggregate(^^S<int>, {
    data_member_spec(^^int, {.name="i", .alignment=64}),
    data_member_spec(^^int, {.name=u8"こんにち"}),
  });
}

// S<int>は次のように定義されたのと等価になる
// template<>
// struct S<int> {
//   alignas(64) int i;
//               int こんにち;
// };
```

以下、この章では4章と同様に`std::meta`以下のメタ関数等に対して`std::`を省略して`meta::`から始めます。コード中では`std::meta::`を省略します。

## データメンバ記述

データメンバ記述（data member description）は`meta::define_aggregate()`に指定するオプションで、注入する非静的メンバ変数に関する情報を指定するものです。これは`(T, N, A, W, NUA, ANN)`の6つ組として定義され、それぞれ次の意味を持ちます

- `T`: 型
- `N`: 変数名（空でも可）
- `A`: アライメント指定（空でも可）
- `W`: ビットフィールド幅指定（空でも可）
- `NUA`: `[[no_unique_address]]`指定の有無を表す`bool`値
- `ANN`: アノテーション指定（値またはテンプレート引数オブジェクトを表現する映象）のリスト

これは1つの非静的メンバ変数を定義する際の各種プロパティを指定するもので、データメンバ記述によって非静的メンバ変数は次のように指定されます

- 型は`T`
- `N`が空でない場合は`N`という名前で宣言され、`N`が空なら名前を持たない
- `A`が空でない場合は`alignas(A)`というアライメント指定が宣言に指定され、`A`が空ならアライメント指定を伴わない
- `W`が空でない場合は幅`W`のビットフィールドとなり、`W`が空ならビットフィールドではない
- `NUA`が`true`なら`[[no_unique_address]]`属性を伴って宣言され、`false`なら伴わない

データメンバ記述自体も映象（`std::meta::info`型）によって表現され、データメンバ記述を表現する映象は次の`meta::data_member_spec()`関数によって取得することができます。

4章で紹介したメタ関数の中にはデータメンバ記述を表現する映象に対してそれに応じた動作をするものがあります

- `meta::type_of()`: `T`の映象を返す
- `meta::has_identifier()`: `N`が空でなければ`true`を返す
- `meta::identifier_of()`、`meta::u8identifier_of()`: `N`が空でなければ`N`の文字列
- `meta::is_bit_field()`: `W`が空でなければ`true`を返す
- `meta::size_of()`: `W`が空なら（ビットフィールドでなければ）`sizeof(T)`を返す
- `meta::alignment_of()`: `A`が空でなければ`A`を返し、空なら`alignment_of(^^T)`を返す
- `meta::bit_size_of()`: `W`が空でなければ`W`を返し、空なら`CHAR_BIT * sizeof(T)`を返す

## `meta::data_member_spec()`

この関数は指定した引数によるデータメンバ記述を表現する映象を取得するためのものです。

```cpp{style=cppstddecl}
namespace std::meta {
  struct data_member_options;
  
  consteval info data_member_spec(info type, data_member_options options);
  
  consteval bool is_data_member_spec(info r);
}
```

`meta::data_member_spec()`はデータメンバ記述に対応する引数を受け取りますが、型以外の必須ではない指定は`meta::data_member_options`構造体によってまとめて指定します。`meta::data_member_options`構造体は次のように定義されます

```cpp{style=cppstddecl}
namespace std::meta {
  struct data_member_options {
    struct name-type {  // 説明専用
      // コンストラクタ
      template<class T>
        requires constructible_from<u8string, T>
      consteval name-type(T&&);

      template<class T>
        requires constructible_from<string, T>
      consteval name-type(T&&);

    private:
      variant<u8string, string> contents; // 説明専用
    };
  
    // データメンバ記述に対応するメンバ変数
    optional<name-type> name;
    optional<int> alignment;
    optional<int> bit_width;
    bool no_unique_address = false;
    vector<info> annotations;
  };
}
```

内部クラスである`name-type`型はメンバ名を保持するための型であり、`char`/`char8_t`文字列likeな文字範囲から構築してその名前文字列を保持するためのものです。コンストラクタで変換するためのラッパーであり、それ以上の役割はありません。

`meta::data_member_options`構造体は集成体型であり、データメンバ記述の型以外の各要素に対応するメンバ変数を持ちます。すべての指定はオプショナルであるため省略することもできます。

```cpp
constexpr info r1 = data_member_spec(^^int, { .name = "n", .alignment = 4 });

// 最短
constexpr info r2 = data_member_spec(^^int, { .name = "n" });
```

指定の際は指示付き初期化を使用することが推奨されますが、この場合はC++の指示付き初期化の制限に従って初期化はメンバの宣言順に指定する必要があります。初期化は任意に省略でき、その場合は指定なし（空）になります。

```cpp
data_member_spec(
  ^^int, 
  { 
    .name = "n",
    .alignment = 4,
    // 途中は省略できる
    .annotations = {
      reflect_constant(1),
      reflect_constant(2)
    }
  }
);
```

`meta::data_member_options`および内部型`name-type`型は構造的な型ではありませんが、その値はコンパイル時専用の値になります。

> `meta::data_member_spec(type, options)`

`meta::data_member_spec()`はオプションから、1つのメンバ変数を指定するデータメンバ記述を表現する映象を返します。

より正確には戻り値のデータメンバ記述はそれぞれ次のようになります

- `T`: `meta::dealias(type)`によって表現される型
- `N`: `options.name`が空ではないなら`options.name`によってエンコードされた識別子、そうでないなら空
- `A`: `options.alignment`が空ではないなら`options.alignment`の保持する値、そうでないなら空
- `W`: `options.bit_width`が空ではないなら`options.bit_width`の保持する値、そうでないなら空
- `NUA`: `options.no_unique_address`の値
- `ANN`: `options.annotations`の各要素`r`に対する`meta::constant_of(r)`の列

この関数は次の条件のいずれかが満たされない場合にエラーになります

- `meta::dealias(type)`がオブジェクト型または参照型のいずれかを表現するもの
- `options.name`が値を持つ場合、次のいずれかを満たす
    - `std::holds_alternative<std::u8string>(options.name->contents)`が`true`であり、`std::get<std::u8string>(options.name->contents)`がUTF-8として解釈した際に識別子として有効なトークン列である
    - `std::holds_alternative<std::string>(options.name->contents)`が`true`であり、`std::get<std::string>(options.name->contents)`が`char`のエンコーディングで解釈した際に識別子として有効なトークン列である
    - いずれの場合でも、ユニバーサル文字名などは処理されず、直接識別子の指定として扱われる
- `options.name`が値を持たない場合、`options.bit_width`は値を持ち、`options.annotations`は空である
- `options.bit_width`が値を持つ場合、その値を`V`として次のことが成り立つ
    - `meta::is_integral_type(type) || meta::is_enum_type(type)`が`true`
    - `options.alignment`が値を持たない
    - `options.no_unique_address`は`false`
    - `V`は非負
    - `V == 0`の場合、`options.name`は値を持たない
    - `options.name`が値を持たない場合、`meta::is_const(type) || meta::is_volatile(type)`は`false`
- `options.alignment`が値を持つ場合、その値は`meta::alignment_of(type)`以上
    - 当然負の値もng
- `options.annotations`に含まれる全ての映象`r`について、次の事が成り立つ
    - `r`は何かしら型を持つものを表現している
    - `meta::type_of(r)`が配列型ではないオブジェクト型を表現している
    - `meta::constant_of(r)`の評価が例外によって終了しない

複雑ですが、データメンバ記述に対応するメンバを手動で定義しようとしたときに定義できないような組み合わせを弾くものです。

```cpp
// メンバ変数の型として不正
data_member_spec(^^::, { .name = "m" });  // ng

// 識別子に使用できない文字が含まれている
data_member_spec(^^int, { .name = "💩" });  // ng

// 名前かビットフィールド幅のどちらかが必要
data_member_spec(^^int, {});  // ng

// 無名ビットフィールドはアノテーションを持てない
data_member_spec(^^int, { .bit_width = 3, .annotations = { reflect_constant(2) } });  // ng

// ビットフィールドにアライメント指定できない
data_member_spec(^^int, { .bit_width = 3, .alignment = 4 });  // ng

// ビットフィールド幅は0以上
data_member_spec(^^int, { .bit_width = -1 });  // ng

// 本来のアライメントより厳しいアライメントを指定できない
data_member_spec(^^int, { .name = "m", .alignment = 1 });  // ng
```

この関数で取得したデータメンバ記述の映象は、`meta::define_aggregate()`に渡して1つのメンバ変数の指定になります。

> `meta::is_data_member_spec(info r)`

この関数は、`r`がデータメンバ記述を表現する映象である場合に`true`を返し、それ以外の場合に`false`を返します。

```cpp
constexpr info r = data_member_spec(^^int, { .name = "n" });

static_assert(is_data_member_spec(r));
static_assert(is_data_member_spec(^^int) == false);
```

## `meta::define_aggregate()`

```cpp{style=cppstddecl}
namespace std::meta {
  template<reflection_range R = initializer_list<info>>
  consteval info define_aggregate(info class_type, R&& mdescrs);
}
```

`C`を`class_type`が表現するクラス型、`mdescrs`内の`k`番目の映象を`r_k`、`r_k`のデータメンバ記述を`(T_k, N_k, A_k, W_k, NUA_k, ANN_k)`とします。

まず、この関数は次の条件のいずれかが満たされない場合にコンパイルエラー（例外送出ではない）になります

- `C`がCV修飾されていないクラス型
- `C`が評価コンテキスト内のどの時点においても不完全型
- 全ての`r_k`に対して、`meta::is_data_member_spec(r_k)`が`true`
- 全ての`r_k`に対して、`meta::is_complete_type(T_k)`が`true`
- ある`r_k`に対して`k < l`となる`r_l`との組`(r_k, r_l)`について、`N_k`も`N_l`も空ではない場合、次のいずれかが成立する
    - `N_k`と`N_l`が同一の識別子ではない
    - `N_k`が`_`

最後の条件は少しややこしいですが、1回の呼び出しにおいて注入しようとしているメンバ変数の名前に重複が無いこと（ただし`_`名は何回でも使える）を言っています。

この関数は定数式における副作用として`C`の定義を完成させます。より正確には、その呼び出しにおいて次のような特性を持つ注入された宣言（injected declaration）`D`を生成します

- `D`のターゲットスコープは`C`と同じ
- `D`の宣言位置（locus）は現在評価中のコア定数式の直後
- `D`の特性シーケンスは映象`r_k`の列
- `C`がクラステンプレート`T`の特殊化であり、`C`がローカルクラスではない場合、`D`は`T`の明示的特殊化となる
- 各`r_k`に対して`D`のクラススコープに属する`public`アクセス可能な対応するエンティティ`M_k`が存在し、次のプロパティを持つ
    - `N_k`が空の場合、`M_k`は無名ビットフィールド
    - `N_k`が空ではない場合、`M_k`は`N_k`を名前とする非静的メンバ変数
    - `M_k`の型は`T_k`
    - `NUA_k`が`true`の場合のみ、`M_k`は`[[no_unique_address]]`を伴って宣言される
    - `W_k`が空ではない場合、`M_k`はその値を幅とするビットフィールド
    - `W_k`が空の場合、`M_k`はビットフィールドではない
    - `A_k`が空ではない場合、`M_k`はアライメント指定`alignas(A_k)`を持つ
    - `A_k`が空の場合、`M_k`はアライメント指定を持たない
    - `ANN_k`内の各映象`r`に対して、`M_k`はその値が`r`であるアノテーションを持つ
- ある`r_k`に対して`k < l`となる`mdescrs`内の`r_l`について、`r_k`に対応する宣言は`r_l`に対応する宣言よりも前に記述される

最後に、この関数は`class_type`を戻り値として返します。

### 呼び出せる場所の制限

`meta::define_aggregate()`は`consteval`ブロック内からのみ呼び出すことができます。定数式を実行できるほかの場所、例えば`constexpr`変数の初期化式や`consteval`ブロック外の`consteval`関数呼び出し内などの他の場所からでは呼び出すことができず、コンパイルエラーになります。

```cpp
struct S1;

consteval {
  define_aggregate(^^S1, { data_member_spec(^^int, { .name = "m" }) }); // ok
}

struct S2;

constexpr auto r = define_aggregate(^^S2, { data_member_spec(^^int, { .name = "m" }) });  // ng

struct S3;

consteval void call() {
  // この時点ではまだ呼ばれておらず、エラーにはならない
  define_aggregate(^^S3, { data_member_spec(^^int, { .name = "m" }) });
}

int main() {
  call(); // ng
}
```

任意の場所から呼び出せるようにすると、定義が完成されるタイミングとテンプレートのインスタンス化やSFINAE判定、他の定数式評価やメタ関数の判定タイミングなどと複雑に干渉するため、ある程度評価タイミングが自明かつ規定されている`consteval`ブロック内からの生成のみが許可されています。

ただし、これは`meta::define_aggregate()`を別の関数内で呼び出しできないということではなく、`meta::define_aggregate()`を評価する一連の定数式（評価コンテキスト）が`consteval`ブロックであれば良いということです。

```cpp
template <info R>
consteval void f() {
  // まだ評価されない
  define_aggregate(R, { data_member_spec(^^int, { .name = "m" }) });
}

struct S;

consteval {
  f<^^S>();  // ok、Sの定義が生成される
}
```

この場合、`f()`内の`meta::define_aggregate()`の呼び出しにおいてはその評価コンテキスト内から生成対象のクラス宣言が見えていればよく、このような場合の評価コンテキストには`meta::define_aggregate()`を呼び出している関数の呼び出し地点（上記例では`f<^^S>()`の呼び出し地点）も含まれます。

これは`f()`が関数テンプレートではなくても同様です。

```cpp
consteval void f(info R) {
  define_aggregate(R, { data_member_spec(^^int, { .name = "m" }) });
}

struct S;

consteval {
  f(^^S);  // ok、Sの定義が生成される
}
```

### 宣言の注入場所、スコープ

`meta::define_aggregate()`の評価によって注入された宣言（injected declaration）は、その呼び出しを行っている定数式の直後に注入されます。`meta::define_aggregate()`は`consteval`ブロックからしか呼び出せないため、注入された宣言はその呼び出しを行っている`consteval`ブロックの直後に注入されます。

この注入とは、その位置に対応する宣言が記述されているような状態になることで、`meta::define_aggregate()`が生成するクラス定義は注入位置より後ろで参照することができるようになります。

```cpp
struct S;

consteval {
  define_aggregate(^^S, { data_member_spec(^^int, { .name = "m" }) }); // ok

  S s{};  // ng、まだ定義は到達可能ではない
}

S s{ .m = 10 }; // ok、定義が到達可能
```

ただし、注入された宣言の属するスコープは`meta::define_aggregate()`が呼ばれた場所ではなく、元のクラス宣言と同じになります。

```cpp
struct S;

namespace NS {
  consteval {
    define_aggregate(^^S, { data_member_spec(^^int, { .name = "m" }) }); // ok
  }
}

S s{ .m = 10 }; // ok、NS::Sではない
```

クラスにネストしたクラスの定義においては、外側クラスの直接のメンバとして参照する場合には名前空間の場合と同じ注入位置を基準として定義を参照します。一方で、外側のクラスのメンバ関数内からはそうではなく、クラスのメンバ関数はそのクラスの定義完了位置を基準としてクラスメンバの定義を参照します。

```cpp
struct S {
  // 生成対象
  struct N;

  // メンバ関数からの使用
  void f() {
    N n{ .m = 10 }; // ok
  }
  N g();  // ok

  // 直接のメンバとしての使用
  N n{};  // ng、Nは不完全型
  static constexpr std::size_t size = sizeof(N);  // ng、Nは不完全型

  consteval {
    define_aggregate(^^S::N, { data_member_spec(^^int, { .name = "m" }) }); // ok
  }

  N n{};  // ok、定義済
};
```

名前空間スコープは対象外ですが、クラスや関数スコープに関しては生成対象と生成する`consteval`ブロックは同じスコープに属している必要があります。

```cpp
struct S {
  // 生成対象
  struct N;
    
  consteval {
    define_aggregate(^^S::N, { data_member_spec(^^int, { .name = "m" }) }); // ok
  }
};

consteval {
  // 上のconstevalブロックが無いとして
  define_aggregate(^^S::N, { data_member_spec(^^int, { .name = "m" }) }); // ng、異なるクラススコープ
}

struct S2;

void f() {
  consteval {
    define_aggregate(^^S2, { data_member_spec(^^int, { .name = "m" }) }); // ng、異なる関数スコープ
  }

  // ローカルクラス
  struct S3;

  consteval {
    define_aggregate(^^S3, { data_member_spec(^^int, { .name = "m" }) }); // ok
  }
}
```

この場合の異なるスコープには`consteval`ブロック自身も含まれます。すなわち、`consteval`ブロックの中にある`consteval`ブロックは異なるスコープとみなされます。これは`consteval`ブロックが実質ラムダ式の関数呼び出し演算子のスコープであるためです。

```cpp
struct S1;

consteval {
  consteval {
    // このconstevalブロックはS1と同じスコープではない
    define_aggregate(^^S1, { data_member_spec(^^int, { .name = "m" }) }); // ng
  }
}

template <std::meta::info R>
consteval void f() {
  // 評価はインスタンス化まで遅延される
  consteval { 
    define_aggregate(R, { data_member_spec(^^int, { .name = "m" }) });
  }
}

struct S2;

consteval {
  f<^^S2>(); // ng、S2とは異なる別の関数スコープから呼び出されている
}

consteval {
  // ローカルクラス
  struct S3;

  // このconstevalブロックのスコープはS3よりも外側
  define_aggregate(^^S3, { data_member_spec(^^int, { .name = "m" }) }); // ng

  consteval {
    // このconstevalブロックのスコープはS3と同じ
    define_aggregate(^^S3, { data_member_spec(^^int, { .name = "m" }) }); // ok
  }
}
```

あるクラス内からそれより外部のクラス定義を生成することもできません。

```cpp
struct S1;

struct S2 {
  consteval {
    define_aggregate(^^S1, { data_member_spec(^^int, { .name = "m" }) }); // ng
  }
};
```

同じクラススコープにあり対象がまだ不完全型であっても、対象クラスの定義内からそのクラス定義を生成することはできません。

```cpp
struct S {
  consteval {
    define_aggregate(^^S, { data_member_spec(^^int, { .name = "m" }) }); // ng
  }
};
```

### 重複呼び出し

重複、あるいはすでに定義を持つクラスに対する`meta::define_aggregate()`の呼び出しはコンパイルエラーになります。

```cpp
struct S;

consteval {
  define_aggregate(^^S, { data_member_spec(^^int, { .name = "m" }) }); // ok、初回
  define_aggregate(^^S, { data_member_spec(^^int, { .name = "m" }) }); // ng、2回目
}

class C {};

consteval {
  define_aggregate(^^S, { data_member_spec(^^int, { .name = "m" }) }); // ng、3回目

  define_aggregate(^^C, { data_member_spec(^^int, { .name = "m" }) }); // ng、Cは不完全型ではない
}
```

これは`meta::define_aggregate()`の説明の際にあったコンパイルエラーになる条件の2つ目

> `C`が評価コンテキスト内のどの時点においても不完全型

で示されている条件に抵触するためです。

上の例の1つ目の`consteval`ブロックにおける評価コンテキストはその呼び出しが行われている`consteval`ブロック内であり、1回目の`meta::define_aggregate()`呼び出しによって`S`が完全型になることで、定義宣言自体が2回目の`meta::define_aggregate()`呼び出しに先行しなくても（宣言は`consteval`ブロック直後に注入される）、2回目の呼び出しにおいてはその評価コンテキスト内で`S`の定義は完成しており、コンパイルエラーになります。

### 共用体

リフレクション機能とは直接関係ないのですが、C++26では共用体の仕様の調整がいくつか行われています。その中で、共用体のデフォルトコンストラクタとデストラクタがトリビアルになる条件の緩和は`meta::define_aggregate()`によって共用体を作成する際に影響があります。

C++11以降C++23まで、共用体はそのメンバのいずれかがトリビアルなデフォルトコンストラクタを持たない場合にその共用体のデフォルトコンストラクタは削除され、同様にデストラクタもメンバのいずれかがトリビアルなデストラクタを持たない場合にその共用体のデストラクタは削除されていました。

```cpp
union U {
  std::string s;
};

// C++23まで
static_assert(std::is_trivially_default_constructible_v<U> == false);
static_assert(std::is_destructible_v<U> == false);
static_assert(std::is_trivially_destructible_v<U> == false);
```

共用体のデフォルトコンストラクタが暗黙に定義されるのは、そのメンバが全てトリビアルなデフォルトコンストラクタを持つ場合のみで、デストラクタが暗黙に定義されるのはそのメンバが全てトリビアルなデストラクタを持つ場合でした。そしてその場合、デフォルトコンストラクタとデストラクタはトリビアルなものになります。

C++26からはこの制限が緩和され、多くの場合にデフォルトコンストラクタとデストラクタが削除されず、トリビアルになりやすくなります。具体的には

- 共用体のデフォルトコンストラクタ: 常に定義され、デフォルトメンバ初期化子を持つメンバが存在しない場合にのみトリビアルになる
- 共用体のデストラクタ: 次のいずれか
    - ユーザー定義のデフォルトコンストラクタが存在する、あるいはデフォルトコンストラクタの呼び出しが失敗するような場合: 削除される
    - デフォルトメンバ初期化子を持つメンバが存在し、そのメンバのデストラクタがトリビアルではない場合: 削除される
    - それ以外の場合: トリビアルに定義される

このことは他の特殊メンバ関数でも似た事情がありますが、C++26ではデフォルトコンストラクタとデストラクタのみの変更です。

```cpp
union U1 {
  std::string s;
};

// C++26から
static_assert(std::is_trivially_default_constructible_v<U1>);
static_assert(std::is_trivially_destructible_v<U1>);

union U2 {
  std::string s = "str";
};

// C++26から
static_assert(std::is_trivially_default_constructible_v<U2> == false);
static_assert(std::is_destructible_v<U2> == false);
static_assert(std::is_trivially_destructible_v<U2> == false);
```

`meta::define_aggregate()`においては注入するメンバにデフォルトメンバ初期化子を指定できないため、共用体の定義生成を行う場合にこの緩和がほぼ常に適用されます。

```cpp
union U;

consteval {
  define_aggregate(^^U, { data_member_spec(^^std::string, { .name = "s" }) });
}

static_assert(is_trivially_default_constructible_type(^^U));
static_assert(is_trivially_destructible_type(^^U));
```

これによって、`meta::define_aggregate()`によって生成される共用体はデフォルトコンストラクタとデストラクタに関してはそのメンバ型によらずにトリビアルに暗黙定義されるようになるため、`std::variant`などのように共用体を内部に持ちながらそのメンバのトリビアル性をなるべく継承しようとするクラスを実装しやすくなります。

### クラステンプレート

`meta::define_aggregate()`はインスタンス化前のクラステンプレートに対して定義の生成を行うことができ、この場合注入された宣言はそのクラステンプレートをプライマリテンプレートとした明示的特殊化になります。

```cpp
template<typename T>
struct S {
  T t;
};

consteval {
  // 特殊化S<int>の定義を生成する
  define_aggregate(^^S<int>, { data_member_spec(^^int, { .name = "m" }) });
}
/*
次のような宣言が注入される
template<>
struct S<int> {
  int m;
};
*/

int main() {
  S<int> s{ .m = 10 };
  s.m = 0;  // ok
  s.t = 0;  // ng、プライマリテンプレートにしかない
}
```

この時、`meta::define_aggregate()`の呼び出し時にそのテンプレートの特殊化がインスタンス化済みであるとコンパイルエラーになります。これは、既に定義されているクラスの定義を生成しようとするためです。

```cpp
template<typename T>
struct S {
  T t;
};

// S<int>のインスタンス化が発生する
constexpr std::size_t N = sizeof(S<int>);

consteval {
  define_aggregate(^^S<int>, { data_member_spec(^^int, { .name = "m" }) }); // ng
}
```

\clearpage

# 使用例

ここではリフレクション機能の実際の使用例をいくつかおいておきます。これらは主にP2996R13で例示されているものであり、そちらにより多数の例があります。

この章でも、コードの先頭で`using namespace std::meta`しているものとしてコード例での`std::meta::`を省略します。

## 列挙型の文字列化

リフレクション機能と言えば定番の列挙型の列挙値をその列挙値名文字列に変換する処理です。

```cpp
template<typename E, bool Enumerable = is_enumerable_type(^^E)>
  requires std::is_enum_v<E>
constexpr std::string_view enum_to_string(E value) {
  if constexpr (Enumerable) {
    template for (constexpr auto e : std::define_static_array(enumerators_of(^^E)))
    {
      if (value == [:e:]) {
        return identifier_of(e);
      }
    }
  }

  return "<unnamed>";
}

enum class Color : int {
  red, green, blue
};

int main() {
  static_assert(enum_to_string(Color::red) == "red");
  static_assert(enum_to_string(Color(42)) == "<unnamed>");

  std::println("Color 0: {}", enum_to_string(Color(0)));
}
```
```{style=planetext}
Color 0: red
```

定数テンプレートパラメータ`Enumerable`は、`E`がその評価コンテキストにおいて列挙可能でない、すなわちまだ定義されていない場合を検出するためのものです。これが無いと、そのような型に対して`std::meta::enumerators_of()`がエラーになります。

```cpp
int main() {
  enum Color : int;
  static_assert(enum_to_string(Color(0)) == "<unnamed>");
  std::println("Color 0: {}", enum_to_string(Color(0)));
}
```
```{style=planetext}
Color 0: <unnamed>
```

展開文によるこの定義は、`enum_to_string()`呼び出しの度に列挙子の数`N`に対して`N`回の比較が発生します。例えば`std::map`を使用することで`O(logN)`回の比較に抑えることができます。

```cpp
template<typename E, bool Enumerable = is_enumerable_type(^^E)>
  requires std::is_enum_v<E>
constexpr std::string_view enum_to_string(E value) {
  if constexpr (Enumerable) {
    constexpr auto enumerators = enumerators_of(^^E)
             | std::views::transform([](info e){
                 return std::pair<E, std::string_view>(extract<E>(e), identifier_of(e));
               })
             | std::ranges::to<std::map>();

    auto it = enumerators.find(value);
    if (it == enumerators.end()) {
      return "<unnamed>";
    } else {
      return it->second;
    }
  }

  return "<unnamed>";
}
```

C++26からはすべての標準コンテナが定数式で使用可能になるので、コンパイル時の処理に`std::map`を使用できます。

## ビットマスク列挙型の演算子自動実装

これはP4313（本書執筆時点ではP4313R1）で提案されている機能で、ビットマスク列挙型の定義において特定のアノテーションを付与することで、ビット操作演算子オーバーロードを自動実装するものです。

```cpp
enum class [[=std::bitmask_type]] Permission {
  None    = 0,
  Read    = 1 << 0,
  Write   = 1 << 1,
  Execute = 1 << 2,
};

int main () {
  // Combine permissions
  Permission user_perms = Permission::Read | Permission::Write | Permission::Execute;

  if ((user_perms & Permission::Read) == Permission::Read) {
    std::println("Can read");
  }

  Permission can_read_and_write = Permission::Read | Permission::Write;
  if ((user_perms & can_read_and_write) == can_read_and_write) {
    std::println("Can read and write");
  }
}
```

提案文書には参照実装が記載されています。

```cpp{style=cppstddecl}
namespace std {
  inline constexpr struct BitmaskType {} bitmask_type;

  template <typename T>
  concept BitmaskTypeLike =
      std::is_enum_v<T> and
      (!meta::annotations_of_with_type(^^T, meta::type_of(^^bitmask_type)).empty());
}

template <std::BitmaskTypeLike T>
constexpr T operator|(T lhs, T rhs) {
  return static_cast<T>(std::to_underlying(lhs) | std::to_underlying(rhs));
}

template <std::BitmaskTypeLike T>
constexpr T operator&(T lhs, T rhs) {
  return static_cast<T>(std::to_underlying(lhs) & std::to_underlying(rhs));
}

template <std::BitmaskTypeLike T>
constexpr T operator^(T lhs, T rhs) {
  return static_cast<T>(std::to_underlying(lhs) ^ std::to_underlying(rhs));
}

template <std::BitmaskTypeLike T> constexpr T operator~(T lhs) {
  return static_cast<T>(~std::to_underlying(lhs));
}

template <std::BitmaskTypeLike T>
constexpr T& operator|=(T &lhs, T rhs) {
  lhs = lhs | rhs;
  return lhs;
}

template <std::BitmaskTypeLike T>
constexpr T& operator&=(T &lhs, T rhs) {
  lhs = lhs & rhs;
  return lhs;
}

template <std::BitmaskTypeLike T>
constexpr T& operator^=(T &lhs, T rhs) {
  lhs = lhs ^ rhs;
  return lhs;
}
```

グローバル名前空間に定義しておいた演算子オーバーロードを`BitmaskTypeLike`コンセプトで制約することでアノテーションがなされている型でのみ利用可能にしています。

コンセプト`BitmaskTypeLike<T>`では、`T`に付与されているアノテーションに`BitmaskType`型の値を持つものがあれば`true`を返す事で特定のアノテーションが付与されているかどうかをチェックしています。

C++29に入るかは未確定ですが、アノテーションを活用する良い例になっています。

## メンバへのインデックスアクセス

```cpp
struct S {
  int i;
  int j;
};

consteval auto member_number(int n) {
  auto ctx = access_context::current();
  return nonstatic_data_members_of(^^S, ctx)[n];
}

int main() {
  S s{0, 0};
  s.[:member_number(1):] = 42;  // s.j = 42 と等価

  std::println("{{ {}, {} }}", s.i, s.j);
}
```
```{style=planetext}
{ 0, 42 }
```

メンバ変数の数以上のインデックスによるアクセスは、コンパイル時の`std::vector`の範囲外アクセスとしてコンパイルエラーになります。

```cpp
  s.[:member_number(5):] = 42;  // ng
```

## tuple/variantの実装

`std::tuple`は任意の型を任意の個数受け取って内部に保持する型ですが、これは素直に実装することが難しく（パラメータパックを展開して直接メンバ宣言できないため）、実際は継承を駆使した複雑な実装が行われています。

C++26静的リフレクション機能を用いることでより単純な実装が可能になります。

```cpp
template<typename... Ts>
struct Tuple {
  // 保存先の型
  struct storage;
  consteval {
    const auto dmds
      = std::vector{^^Ts...}
      | std::views::enumerate
      | std::views::transform([](auto elem) {
        const auto [i, type_r] = elem;
        const auto name = "m_" + std::to_string(i);

        return data_member_spec(type_r, { .name = name });
      });

    // storage型の作成
    define_aggregate(^^storage, dmds);
  }

  // 要素の保存先
  storage data;

  // コンストラクタ
  Tuple(): data{} {}
  Tuple(const Ts&... vs): data{ vs... } {}
};

using test = Tuple<int, double>;  // ok
```

このようにすることでメンバの`data`に`Ts...`の要素を保持させることができます。

このようなtuple実装に対するタプルプロトコルの実装もリフレクション機能を使用して実装可能です。

```cpp
// std::tuple_size特殊化
template<typename... Ts>
struct std::tuple_size<Tuple<Ts...>>: public integral_constant<size_t, sizeof...(Ts)> {};

// std::tuple_element特殊化
template<std::size_t I, typename... Ts>
struct std::tuple_element<I, Tuple<Ts...>> {
  static constexpr std::array types = {^^Ts...};
  using type = [: types[I] :];
};

// get<I>(t)の実装

consteval info get_nth_field(info r, std::size_t n) {
  return nonstatic_data_members_of(r, access_context::current())[n];
}

template<std::size_t I, typename... Ts>
constexpr auto get(Tuple<Ts...> &t) noexcept -> std::tuple_element_t<I, Tuple<Ts...>>& {
  return t.data.[:get_nth_field(^^decltype(t.data), I):];
}
```

`get_nth_field()`は前の例の`member_number()`と同じ事をしていて、`get<I>()`で与えられたインデックス`I`を使用することでメンバ名を使用せずにアクセスしています。

```cpp
int main() {
  Tuple<int, double> tup{10, 2.0};
  std::println("{}, {}", get<0>(tup), get<1>(tup));
}
```
```{style=planetext}
10, 2
```

`std::variant`も、保存先が`union`になっただけで`std::tuple`と同じような実装の問題を抱えていますが、こちらも近しいアプローチでリフレクション機能によって実装できるようになります。

```cpp
template<typename... Ts>
struct Variant {
  // 保存先の型
  union storage;  // 👈 unionになっただけ
  consteval {
    const auto dmds
      = std::vector{^^Ts...}
      | std::views::enumerate
      | std::views::transform([](auto elem) {
        const auto [i, type_r] = elem;
        const auto name = "m_" + std::to_string(i);

        return data_member_spec(type_r, { .name = name });
      });

    // storage型の作成
    define_aggregate(^^storage, dmds);
  }

  // タグ
  std::size_t tag_index;
  // 要素の保存先
  storage data;

  // コンストラクタ
  template <size_t I, class... Args>
  Variant(std::in_place_index_t<I>, Args&&... args)
    :tag_index{I}
  {
    constexpr auto r = get_nth_field(^^storage, I);
    std::construct_at(std::addressof(data.[:r:]), std::forward<Args>(args)...);
  }
};

// std::get_if()のようなアクセサ
template<std::size_t I, typename... Ts>
auto* get_if(Variant<Ts...>& var) {
  constexpr auto r = get_nth_field(^^decltype(var.data), I);
  using PTI = [:add_pointer(type_of(r)):];

  if (var.tag_index == I) {
    return std::addressof(var.data.[:r:]);
  } else {
    return PTI{nullptr};
  }
}

int main() {
  Variant<int, double> var{ std::in_place_index<1>, 3.14 }; // ok

  std::println("{}", *get_if<1>(var));
}
```
```{style=planetext}
3.14
```

## 万能フォーマッター

任意のクラス型に対して適用可能な`std::formatter`実装です。

```cpp
struct universal_formatter {
  constexpr auto parse(auto& ctx) { return ctx.begin(); }

  template <typename T>
  auto format(const T& t, auto& ctx) const {
    const std::string_view name = 
      has_identifier(^^T) ? identifier_of(^^T)
                          : "(unnamed-type)";

    // Tのクラス名の出力
    auto out = std::format_to(ctx.out(), "{}{{", name);

    // 各サブオブジェクト毎に区切り文字", "を挿入するもの
    auto delim = [&, first=true]() mutable {
      if (!first) {
        *out++ = ',';
        *out++ = ' ';
      }
      first = false;
    };

    constexpr auto ac = access_context::unchecked();

    // 基底クラスの再帰フォーマット
    template for (constexpr auto base : std::define_static_array(bases_of(^^T, ac))) {
      delim();
      out = std::format_to(out, "{}", (typename [: type_of(base) :] const&)(t));
    }

    // 現在のクラスTの直接のメンバの出力
    template for (constexpr auto mem :
                  std::define_static_array(nonstatic_data_members_of(^^T, ac))) {
      delim();
      std::string_view mem_label = has_identifier(mem) ? identifier_of(mem)
                                                       : "(unnamed-member)";
      out = std::format_to(out, ".{}={}", mem_label, t.[:mem:]);
    }

    // 現在のクラスフォーマットの末尾の閉じ}
    *out++ = '}';
    return out;
  }
};

// format対象の型
struct B { int m0 = 0; };
struct X { int m1 = 1; };
struct Y { int m2 = 2; };
class Z : public X, private Y { int m3 = 3; int m4 = 4; };

// std::formatter特殊化定義
template<>
struct std::formatter<B> : universal_formatter { };
template<>
struct std::formatter<X> : universal_formatter { };
template<>
struct std::formatter<Y> : universal_formatter { };
template<>
struct std::formatter<Z> : universal_formatter { };

int main() {
  std::println("{}", Z());
}
```
```{style=planetext}
Z{X{.m1=1}, Y{.m2=2}, .m3=3, .m4=4}
```

## コマンドライン引数パーサー

実装は長くなるので割愛しますが、Rustのclapというコマンドライン引数パーサーライブラリとかなり近い使用感のコマンドライン引数パーサーを実装することができます。

```cpp
struct Args {
  [[=clap::Help("Name of the person to greet")]]
  [[=clap::Short, =clap::Long]]
  std::string name;

  [[=clap::Help("Number of times to greet")]]
  [[=clap::Short, =clap::Long]]
  int count = 1;
};

int main(int argc, char** argv) {
  Args args = clap::parse<Args>(argc, argv);

  for (int i = 0; i < args.count; ++i) {
    std::cout << "Hello " << args.name << '\n';
  }
}
```

これはアノテーションの提案文書であるP3394R4に簡単な解説と実装へのリンクがあります。C++26静的リフレクション機能の範囲で実装可能なはずなので、どのように実装されているかを考えてみるのもいいかもしれません。

## その他参考になりそうな用例

紙面と時間の都合で詳しく解説できませんが、C++26 静的リフレクション機能を使用した興味深い実装についてのリンクを貼っておきます。

- Reflecting JSON into C++ Objects | Barry's C++ Blog  
  （https://brevzin.github.io/c%2B%2B/2025/06/26/json-reflection/）
    - `{"inner":{"number":2996}}`のようなjsonを構造体にデシリアライズして、`v.inner.number`の様にアクセスできるようにする例です
- Eugene Hutorny › Practical C++26 reflection for Protobuf  
  （https://hutorny.in.ua/projects/c/practical-c26-reflection-for-protobuf）
    - protobufのデシリアライザをリフレクション機能を用いて実装する例です
- Can I memcpy This Type Across a Boundary? — Fanchen Su  
  （https://github.com/CppCon/CppCon2026/blob/main/Presentations/Can_I_memcpy_This_Type_Across_a_Boundary.pdf）
    - プロセス間の共有メモリのような場所でオブジェクトのバイト列をやり取りする際の検証をリフレクション機能を用いて行う例です
- Zero Cost Scripting Languages For Game Engines With C++26 Reflection  
  （https://www.youtube.com/watch?v=_qGOijkWh8o）
    - ゲームエンジンにおける組み込みスクリプト言語を、リフレクション機能を用いてコンパイル時にC++のテンプレートコードに変換し、実行時オーバーヘッドをゼロにすることを目指す例です
- Using Reflection to Generate C++ Python Bindings  
  （https://accu.org/video/spring-2025-day-3/piper/）
    - pybind11を用いてC++のpythonバインディングを作成する際のボイラープレートコードを、リフレクション機能を用いて削減する例です

\clearpage

# 謝辞

本書を執筆するに当たっては以下のサイトをとても参照しました。サイト管理者及び編集者・執筆者の方々に厚く御礼申し上げます。

- cpprefjp(https://cpprefjp.github.io/ : ライセンスはCC-BY 3.0)
- cppreference(https://ja.cppreference.com/w/cpp : ライセンスはCC-BY-SA 3.0)
- Compiler Explorer(https://godbolt.org/)
- yohhoyの日記(https://yohhoy.hatenadiary.jp/)

リフレクションに関連する提案文書

- P2996R13 Reflection for C++26  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html）
- P3560R2 Error Handling in Reflection  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3560r2.html）
- P3289R1 `consteval` blocks  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3289r1.html）
- P1306R5 Expansion Statements  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1306r5.html）
- P3096R12 Function Parameter Reflection in Reflection for C++26  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3096r12.pdf）
- P3394R4 Annotations for Reflection  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3394r4.html）
- P3795R2 Miscellaneous Reflection Cleanup  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3795r2.html）
- P4101R1 Consteval-only Values for C++26  
  （https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4101r1.html）

\clearpage