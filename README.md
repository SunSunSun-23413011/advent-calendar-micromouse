# マイクロマウス Advent Calendar 記事集

マイクロマウスおよびクラシックマウスに関するアドベントカレンダーの記事を、年度・カレンダー別に管理するリポジトリです。

## 2026年

### [マイクロマウス Advent Calendar 2026](https://adventar.org/calendars/13543)

| 記事 | 状態 |
| --- | --- |
| [H8からESP32へ ― クラシックマウスの開発環境を現代化する](2026/general/h8-to-esp32/README.md) | 完成稿 |

### マイクロマウス学生アドベントカレンダー 2026

[学生向け記事一覧](2026/student/README.md)

- 12月18日：[薄型ステッピングモーターを使いこなすには](articles/micromouse-pkp242d23a2.md)（Zenn下書き）

## ディレクトリ構成

```text
<年度>/
├── general/        # 一般向けカレンダー
│   └── <記事名>/
│       ├── README.md
│       └── images/ # 画像追加時に作成
└── student/        # 学生向けカレンダー
    └── <記事名>/
        ├── README.md
        └── images/
```

各記事の `README.md` を個別の記事URLとして利用します。写真、図、サンプルコードなどは原則として各記事のディレクトリに配置します。

Zenn向けの記事はリポジトリ直下の `articles/` に配置します。
