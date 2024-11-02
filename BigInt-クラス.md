巨大な符号なし整数を扱うためのクラスです。

<br />

## 目次

**[定数](#定数)**

* [`ZERO`](#zero)
* [`ONE`](#one)
* [`INT_MAX`](#int_max)


**[プロパティ](#プロパティ)**

* [`is_zero`](#is_zero)
* [`digits`](#digits)

**[メソッド](#メソッド)**

* [`from`](#from) <sup>**static**</sup>
* [`upper`](#upper)
* [`lower`](#lower)
* [`equals`](#equals)
* [`less`](#less)
* [`increment`](#increment)
* [`can_decrement`](#can_decrement)
* [`decrement`](#decrement)
* [`add`](#add)
* [`can_subtract`](#can_subtract)
* [`subtract`](#subtract)
* [`multiply`](#multiply)
* [`can_divide`](#can_divide)
* [`divide`](#divide)
* [`modulo`](#modulo)
* [`to_int`](#to_int)
* [`to_string`](#to_string) <sup>**override**</sup>

<br />

## 定数

`BigInt` は以下の定数を定義します。

<br />

### `ZERO`
<sup>`: BigInt`</sup>

0 を表す `BigInt`。

<br />

### `ONE`
<sup>`: BigInt`</sup>

1 を表す `BigInt`。

<br />

### `INT_MAX`
<sup>`: BigInt`</sup>

$2^{63}-1$ を表す `BigInt`。

> [!NOTE]
> `BigInt` で表現できる最大値ではありません。

<br />

## プロパティ

`BigInt` は以下のプロパティを定義します。

<br />

### `is_zero`
<sup>`: bool`</sup>

この `BigInt` が 0 の場合 `true`、それ以外の場合は `false` を返します。

<br />

### `digits`
<sup>`: int`</sup>

この `BigInt` の桁数を返します。

<br />

## メソッド

`Awaitable` は以下のメソッドを定義します。

<br />

### `from`
<sup><code>(value: Variant) -> BigInt</code></sup> <sup><strong>static</strong></sup>

`BigInt` を作成します。

> [!NOTE]
> `value` 引数は以下の型の値を受け取ることができます。
>
> * `int`
> * `String`
> * `PackedByteArray`
> * `PackedInt32Array`
> * `PackedInt64Array`
> * `BigInt`

<br />

### `upper`
<sup>`(index: int) -> int`</sup>

この `BigInt` の指定した位置の上ケタを取得します。

<br />

### `lower`
<sup>`(index: int) -> int`</sup>

この `BigInt` の指定した位置の下ケタを取得します。

<br />

### `equals`
<sup>`(value: Variant) -> bool`</sup>

この `BigInt` が与えられた値と等値か判定します。

<br />

### `less`
<sup>`(value: Variant) -> bool`</sup>

この `BigInt` が与えられた値より小さいか判定します。

<br />

### `increment`
<sup>`() -> BigInt`</sup>

この `BigInt` をインクリメントした新たな `BigInt` を返します。

<br />

### `can_decrement`
<sup>`() -> bool`</sup>

この `BigInt` をデクリメントできるかを返します。

<br />

### `decrement`
<sup>`() -> BigInt`</sup>

この `BigInt` をデクリメントした新たな `BigInt` を返します。

<br />

### `add`
<sup>`(value: Variant) -> BigInt`</sup>

この `BigInt` と与えられた値の和を求め新たな `BigInt` として返します。

<br />

### `can_subtract`
<sup>`(value: Variant) -> bool`</sup>

この `BigInt` と与えられた値の差を求めることができるかを返します。

<br />

### `subtract`
<sup>`(value: Variant) -> BigInt`</sup>

この `BigInt` と与えられた値の差を求め新たな `BigInt` として返します。

<br />

### `multiply`
<sup>`(value: Variant) -> BigInt`</sup>

この `BigInt` と与えられた値の積を求め新たな `BigInt` として返します。

<br />

### `can_divide`
<sup>`(value: Variant) -> bool`</sup>

この `BigInt` と与えられた値の商を求めることができるかを返します。

<br />

### `divide`
<sup>`(value: Variant) -> BigInt`</sup>

この `BigInt` と与えられた値の商を求め新たな `BigInt` として返します。

<br />

### `modulo`
<sup>`(value: Variant) -> BigInt`</sup>

この `BigInt` と与えられた値の剰余を求め新たな `BigInt` として返します。

<br />

### `to_int`
<sup>`() -> int`</sup>

この `BigInt` を `int` 型として表現される整数に変換します。

<br />

### `to_string`
<sup>`() -> String`</sup> <sup>**override**</sup>

この `BigInt` を `String` 型として表現される文字列に変換します。

<br />
