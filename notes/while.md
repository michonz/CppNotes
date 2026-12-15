---
title: while
categories: [制御構文]
---

条件が成り立つあいだ処理を繰り返すループ構文。終了条件が回数ではない処理に使う。

## よく使う書き方
- `while (条件)` : 条件が `true` のあいだ繰り返す
- `while (cin >> x)` : 入力が続く限り（EOF まで）読み込みを繰り返す
- `if (x == 0) break;` : 終了合図を受け取ったらループを抜ける
- `do { ... } while (条件);` : 最低1回は処理を実行してから条件を判定する

## 使用例

```cpp
// 終了合図（0）が来るまで入力を読み込んで合計・平均を求める
int x, total = 0, cnt = 0;
while (cin >> x) {
    if (x == 0) break; // 終了判定は必ず集計の前に書く
    total += x;
    cnt++;
}
if (cnt > 0) {
    cout << total << " " << fixed << setprecision(2) << (double)total / cnt << "\n";
}

// 整数の各桁を取り出す（10 で割り続ける）
int n = 12345;
int digit_sum = 0;
while (n > 0) {
    digit_sum += n % 10;
    n /= 10;
}

// 2 で何回割り切れるか数える
int val = 24, div_cnt = 0;
while (val % 2 == 0) {
    val /= 2;
    div_cnt++;
}
```

## 注意点
- `while (cin >> x)` で `-1` や `0` などの終了合図を扱うときは、終了判定（`break`）を必ず**ループの先頭**（集計処理の前）に書く。
- 条件を変化させる処理（`n /= 10;` や `i++;`）を書き忘れると無限ループになる。
