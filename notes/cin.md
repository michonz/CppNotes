---
title: cin
categories: [入出力]
---

標準入力からデータを読み込むストリーム（`<iostream>`）。空白と改行を区切りとして自動で読み飛ばす。

## よく使う書き方
- `cin >> x;` : 1つの値を読み込む（型に応じて整数・小数・文字列・1文字を自動判別）
- `cin >> a >> b >> c;` : 複数の値を空白・改行をまたいで連続で読み込む
- `cin >> v[i];` : `vector` の要素へ直接読み込む
- `while (cin >> x)` : 入力が続く限り（EOF まで）繰り返し読み込む

## 使用例

```cpp
// 複数行・空白区切りをまとめて読み込む
int a, b, c;
cin >> a >> b >> c;

// N 個の整数を vector に読み込む
int n;
cin >> n;
vector<int> v(n);
for (int i = 0; i < n; i++) {
    cin >> v[i];
}

// 異なる型を混在して読み込む
string name;
int age;
double height;
cin >> name >> age >> height;

// 入力が続く限り読み込む
int n, total = 0;
while (cin >> n) {
    total += n;
}

// 終了合図（0）が来るまで読み込む
int x, total = 0;
while (cin >> x) {
    if (x == 0) break;
    total += x;
}
```

## 注意点
- `cin >> s` は空白や改行で読み込みが止まるため、空白を含む1行を読みたいときは `getline(cin, s)` を使う。
- `cin >>` を使った直後には改行文字 `\n` が入力バッファに残るため、続けて `getline` を使う場合は間にダミーの `getline(cin, dummy);` を1回挟んで改行を捨てる。
