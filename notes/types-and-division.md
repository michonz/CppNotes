---
title: int / long long と割り算・小数出力
categories: [基本・型, 入出力]
---

整数型（`int` / `long long`）の範囲と、整数・小数の割り算および小数点以下の桁指定。

## 基本のルール
- **`int` の目安と `long long`**：`int` は約 -21億 〜 +21億（±2 × 10^9 程度）まで。超えそうなときや迷ったときは `long long` を使う。`using ll = long long;` を定義しておくと短い。
- **整数の割り算と余り**：整数同士の `/` は小数点以下を切り捨てた商、`%` は余りを返す。
- **小数の割り算とキャスト**：小数まで出したいときは `(double)a / b` のように**割る前に片方を `double` にキャスト**する。
- **桁数指定の出力**：`cout << fixed << setprecision(10) << ans << "\n";` のように余裕を持った桁数を指定する（`<iomanip>` が必要）。

## 使用例

```cpp
#include <iomanip>
#include <iostream>
using namespace std;
using ll = long long;

int main() {
    ll n, k;
    cin >> n >> k;
    cout << n / k << " " << n % k << "\n";

    int a = 5, b = 2;
    double avg = (double)a / b; // 2.5
    cout << fixed << setprecision(10) << avg << "\n";
}
```

## 注意点
- `(double)(a / b)` は整数同士で切り捨てられた後に `double` へ変換されるため、`2.0` になってしまう。必ず割る前に片方をキャストする。
- `static_cast<double>(x)` と `(double)x` は数値変換では同じ動作になる。
- 大きい整数同士を割って小数を出すときは、`ll` で受けてから `double` に変換すると精度落ちを防げる。
