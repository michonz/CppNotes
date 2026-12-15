---
title: getline と終了合図つき入力（while）
categories: [入出力, 制御構文]
---

空白を含む1行の文字列を読み込む `getline` と、個数不明・終了合図つきの `while` 入力パターン。

## 基本の書き方
- **空白を含む1行の読み込み**：`getline(cin, s);` で空白込みの1行を読み込める。
- **`cin >>` の後のゴミ掃除**：直前に `cin >>` を使った場合は（数値・文字列を問わず）改行 `\n` が入力バッファに残るため、`getline(cin, dummy);` で空読みして改行ごと捨てる。`getline` → `getline` の連続なら空読み不要。
- **終了合図つきの入力**：`while (cin >> x)` で読み込み、終了判定（`if (x == 0) break;` など）は必ず**ループの先頭**（集計処理の前）に書く。

## 使用例

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    int n;
    cin >> n;
    string dummy;
    getline(cin, dummy); // cin >> の後に残った改行を捨てる

    for (int i = 0; i < n; i++) {
        string line;
        getline(cin, line);
        cout << i + 1 << ": " << line << "\n";
    }

    int x, total = 0;
    while (cin >> x) {
        if (x == 0) break; // 終了判定は集計の前に書く
        total += x;
    }
}
```

## 注意点
- 1文字しか捨てない `cin.ignore()` よりも、`getline(cin, dummy)` で1行ごと空読みする方が行末の空白や `\r\n` に強く安全。
- `while (cin >> x)` の終了判定をループ末尾に書くと、`0` や `-1` などの終了合図まで集計に混ざってしまう。
