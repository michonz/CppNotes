---
title: getline
categories: [入出力]
---

標準入力から空白を含めて1行まるごと文字列として読み込む関数（`<iostream>`, `<string>`）。

## よく使う書き方
- `getline(cin, s);` : 改行までを1行として `s` に読み込む（末尾の改行は含まれない）
- `getline(cin, dummy);` : 直前の `cin >>` が残した改行 `\n` を空読みして捨てる
- `while (getline(cin, line))` : 入力の終わり（EOF）まで1行ずつ読み込む

## 使用例

```cpp
// 空白を含む 1 行を読み込む
string s;
getline(cin, s);
cout << s.size() << "\n";

// 件数 N を cin >> で読んだあと、N 行を getline で読み込む
int n;
cin >> n;
string dummy;
getline(cin, dummy); // cin >> が残した改行を捨てる

for (int i = 0; i < n; i++) {
    string line;
    getline(cin, line);
    cout << i + 1 << ": " << line << "\n";
}

// EOF まで 1 行ずつ読み込む
string row;
while (getline(cin, row)) {
    cout << row << "\n";
}
```

## 注意点
- 直前に `cin >>` を使った場合は（数値・文字列を問わず）改行 `\n` がバッファに残るため、必ず `getline(cin, dummy);` で空読みを1回挟む。`getline` → `getline` の連続なら空読み不要。
- 1文字しか捨てない `cin.ignore()` よりも、`getline(cin, dummy)` で1行ごと空読みする方が行末の空白や `\r\n` に強く安全。
