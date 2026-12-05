+++
title = "健全な型システムを持つTypeScriptコンパイラの構想"
date = "2026-12-05T12:57:16+09:00"
draft = false
tags = ["typescript", "compiler", "type-system"]
+++

TypeScriptの型システムは健全ではない．これは意図的な設計であり，TypeScriptのDesign Goals[^design-goals]は，健全な型システム，あるいは正しさを証明できる型システムを適用することをNon-goalsの1つに挙げ，代わりに正しさと生産性のバランスを取るとしている．この設計により，TypeScriptはJavaScriptのライブラリや外部APIが返す型の曖昧な値を扱いながら，型エラーの早期発見によって開発効率を高められる．

一方で，型付けが健全ではないため，TypeScriptの型情報をコンパイラの最適化に利用することは難しい．本記事では，TypeScriptを入力として受け取り，健全な型システムを用いて高速なバイナリを生成するコンパイラの方針を，先行事例の調査に基づいて整理する．

<!--more-->

## TypeScriptの型は実行時の値を保証しない

次のコードを例にする．

```typescript
function add(a: number, b: number): number {
  return a + b
}

const a = "8" as any as number
const b = 2
const c = add(a, b)
console.log(c, typeof c)
```

`add` 関数の型は，数値を2つ受け取り，数値を返すことを表している．実行時に渡される値がこの型に従うことが保証されていれば，`a + b` は数値の加算命令にコンパイルできる．

しかし，TypeScriptの型はJavaScriptへの変換時に削除される．`as` による型アサーションも同様に削除され，実行時に値は検査されない[^handbook]．そのため，`a` には文字列 `"8"` が代入される．このコードをDenoで実行すると，`a + b` は文字列の結合として評価され，`c` は文字列 `"82"` になる．

```console
$ deno run example.ts
82 string
```

したがって，`add` 関数を数値の加算命令にコンパイルすることはできない．

型と実行時の値が一致しなくなる箇所は `as` だけではない．JavaScriptでは，配列の範囲外の要素を読み取ると `undefined` が返る．一方，TypeScriptは `noUncheckedIndexedAccess` オプションが無効の場合，`number[]` の要素アクセスの型を `number` とする．このオプションは `strict` を有効にしても有効にならない[^tsconfig]．

```typescript
const xs: number[] = []
const n: number = xs[0] // 型検査を通過するが，n の値は undefined になる
```

このように，TypeScriptの型をそのまま最適化の根拠として利用することはできない．

## 動機

そこで，TypeScriptを入力として受け取り，健全な型システムを用いて高速なバイナリを生成するコンパイラを作りたいと考えた．特に関心があるのは，TypeScriptの利便性と既存のコードとの互換性をどこまで維持できるかという点である．

## 先行事例

TypeScriptまたはJavaScriptを事前コンパイルする処理系のうち，Porffor，Perry，Static Hermesの3つについて，型情報の扱いを調査した．

### Porffor

[Porffor](https://github.com/CanadaHonk/porffor)は，JavaScriptをC言語に変換してネイティブバイナリを生成する事前コンパイラである．TypeScriptの型注釈をコンパイラへのヒントとして使う機能を持ち[^porffor-types]，この機能は既定で有効になっている[^porffor-prefs]．入力ファイルの拡張子が `.ts` の場合，Porfforは型注釈を解析し，最適化に使用する．Porffor自身は型検査を行わない．

`add` の例をPorfforで実行すると，`1850` という数値が出力された．`"8"` を `"hello"` に置き換えても出力は `1850` のままであり，出力される値は文字列の内容と無関係である．型注釈の利用を無効にすると，出力はDenoと同じ `82 string` になる．この結果から，Porfforは型注釈が実行時の値と一致することを前提にコードを生成しており，一致しない場合はJavaScriptと異なる結果になることがわかる．

### Perry

[Perry](https://github.com/PerryTS/perry)は，TypeScriptをネイティブバイナリにコンパイルするコンパイラである．Perryのドキュメントは，宣言されたTypeScriptの型はそれだけでは実行時の値の表現を証明しないと明記している[^perry-evidence]．Perryは型注釈の代わりに，リテラルや演算からの型推論と，モジュールをまたいだデータフロー解析を用いる[^perry-type-system]．そして，型を証明できた箇所に限り，値を，型を示す情報を含む汎用の表現ではなく，ネイティブの数値やポインタとして扱う．

つまり，Perryは型に基づく最適化を行うが，その根拠はTypeScriptの型注釈ではなくコンパイラ自身の解析結果である．`add` の例をPerryでコンパイルして実行すると，出力はDenoと同じ `82 string` になる．

### Static Hermes

Static Hermesは，JavaScriptエンジン[Hermes](https://github.com/facebook/hermes)を拡張し，静的型付けとネイティブコードへのコンパイルを可能にしたものである．型注釈を利用する typed mode は開発中であり，HermesのREADMEはまだ利用できる段階ではないと記載している[^hermes-readme]．typed mode はFlowの型構文を対象とし，TypeScriptの型構文はFlowの構文に変換してから処理する．

Static Hermesは，型が実行時に成り立つように言語の意味論を強める方針を取っている[^hermes-typed]．

- 配列の添字アクセスで範囲を検査し，範囲外アクセスでは例外を投げる．
- `any` 型の値や型注釈のない関数から得た値を型付きの変数に代入する箇所には，checked cast(実行時の型検査)を挿入する．値が期待される型でなければ例外を投げる．
- オブジェクト型の値は，型で宣言されたプロパティ以外のプロパティを持てない．
- クラスの型は名前で区別される．同じプロパティを持つ2つのクラスでも，名前が異なれば互換性はない．

健全な型付けを行い，型に基づいて最適化されたコードを生成するという点で，Static Hermesは自分が目指しているものに最も近い．

現時点では，TypeScript構文の typed mode は `as` 式に対応しておらず，配列型を含むコードもコンパイルできなかった．そのため，同じ内容をFlow構文で記述して動作を確認した．

```javascript
function add(a: number, b: number): number {
  return a + b;
}

const a: number = ("8": any);
const b = 2;
const c = add(a, b);
print(c, typeof c);
```

```console
$ shermes -typed -exec example.js
Uncaught TypeError: Checked cast failed
    at global (native)
```

配列の範囲外アクセスは次のようになる．

```javascript
function get(arr: number[], i: number): number {
  return arr[i] || 0;
}
const xs: number[] = [1, 2, 3];
print(get(xs, 1));
print(get(xs, 10));
```

```console
$ shermes -typed -exec oob.js
2
Uncaught RangeError: array load index out of range
    at global (native)
```

JavaScriptでは `get(xs, 10)` は `0` を返すが，Static Hermesの typed mode では `RangeError` が投げられる．

### 研究

TypeScriptの型を実行時に成り立たせる研究として，Safe TypeScriptとStrongScriptがある．Safe TypeScript[^safets]は，TypeScriptより厳しい静的検査と，出力するJavaScriptへの実行時検査の挿入によって健全性を保証する．StrongScript[^strongscript]は，値の型を保証する concrete type をTypeScriptに追加し，改変したV8でその型を最適化に利用する．どちらもダウンキャストを実行時に検査する．

## 方針

以上を踏まえ，作成するコンパイラの方針を次のように定める．

### 健全性を維持する

型に基づいてバイナリを生成するには，型が実行時の値を正しく表している必要がある．そのため，型システムは健全なものにする．

### JavaScriptの実行時の意味論を維持する

既存のコードの動作を変えないように，JavaScriptの実行時の意味論は変更しない．例えば，配列の範囲外アクセスは例外を投げずに `undefined` を返す．Static Hermesの typed mode のように例外を投げると，`array[idx] || 0` のように `undefined` が返ることを前提にしたコードが，意図した動作をしなくなる．

健全性と両立させるため，配列の要素アクセスの型は `T | undefined` とする．これはTypeScriptで `noUncheckedIndexedAccess` を有効にした場合と同じ型付けである．

ただし，`noUncheckedIndexedAccess` を有効にしても，穴のある配列(疎配列)によって型と値が一致しなくなる場合は検出されない．次のコードは `strict` と `noUncheckedIndexedAccess` を有効にしたTypeScriptの型検査を通過するが，実行すると `x` に `undefined` が代入され，`sum` は `NaN` になる．穴のある配列の扱いは別に検討する必要がある．

```typescript
const a: number[] = []
a[2] = 1
let sum = 0
for (const x of a) {
  sum += x // x の型は number だが，値は undefined, undefined, 1 の順になる
}
console.log(sum) // NaN
```

### 型アサーションを実行時に検査する

冒頭で述べたとおり，TypeScriptの型アサーション(`as`)は値の型を検査せずに式の型を変更し，JavaScriptへの変換時に削除される．この挙動は健全性と両立しない．そこで，このコンパイラでは，`as` による型アサーションで実行時に値の型を検査し，検査に失敗した場合は例外を投げる．ユーザーは意図的に型アサーションを書いており，それより後のコードはアサーションで指定した型を前提に記述されている．そのため，前提が成り立たないことが判明した時点で例外を投げるのが適切だと考える．この方式は，Static Hermesの checked cast と同じである．

冒頭の例では，`"8" as any as number` を評価した時点で例外が投げられる．

`as` はJavaScriptの構文ではないため，この変更はJavaScriptの構文で書かれた部分の実行時の意味論を変えない．ただし，型アサーションで指定した型と実行時の値の型が一致しない場合は，`tsc` で変換したJavaScriptとは異なる結果になる．

### 最適化を妨げる機能はサポートしない

`eval` や組み込みオブジェクトのプロトタイプの書き換えなど，最適化されたコードの生成を明らかに妨げる機能はサポートしない．

### 漸進的型付けは行わない

漸進的型付けは行わず，JavaScriptのライブラリとの連携は考慮しない．

## おわりに

これらの方針を採用すると，作成する言語はTypeScriptの構文を持つ静的型付け言語に近いものになる．それでも，JavaScriptのライブラリに依存しない既存のTypeScriptのコードであれば，少ない変更でコンパイルできるのではないかと考えている．

## 参考文献

[^design-goals]: [TypeScript Design Goals](https://github.com/microsoft/TypeScript/wiki/TypeScript-Design-Goals)
[^handbook]: [TypeScript Handbook: Everyday Types (Type Assertions)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)
[^tsconfig]: [TSConfig Reference: strict](https://www.typescriptlang.org/tsconfig/#strict)
[^porffor-types]: [Porffor: Type annotations for performance](https://honk.foo/porffor-types)
[^porffor-prefs]: [Porffor: compiler/prefs.js](https://github.com/CanadaHonk/porffor/blob/09fd45a0898e845950c883cbe124c1d7b883f96e/compiler/prefs.js)
[^perry-evidence]: [Perry: Local binding type evidence](https://github.com/PerryTS/perry/blob/72bdf9b88fec8b70138d22ff5362aaa3f9d296b7/docs/src/internals/local-binding-type-evidence.md)
[^perry-type-system]: [Perry: Type System](https://github.com/PerryTS/perry/blob/72bdf9b88fec8b70138d22ff5362aaa3f9d296b7/docs/src/language/type-system.md)
[^hermes-readme]: [Hermes: README](https://github.com/facebook/hermes/blob/d29121c17a44b8cc24db753dbf7f89576b18179a/README.md)
[^hermes-typed]: [Hermes: Typed Language](https://github.com/facebook/hermes/blob/d29121c17a44b8cc24db753dbf7f89576b18179a/doc/TypedLanguage.md)
[^safets]: Aseem Rastogi, Nikhil Swamy, Cédric Fournet, Gavin Bierman, Panagiotis Vekris. [Safe & Efficient Gradual Typing for TypeScript](https://doi.org/10.1145/2676726.2676971). POPL 2015.
[^strongscript]: Gregor Richards, Francesco Zappa Nardelli, Jan Vitek. [Concrete Types for TypeScript](https://doi.org/10.4230/LIPIcs.ECOOP.2015.76). ECOOP 2015.
