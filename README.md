# Jomon Imago

Web-ready images, fast and light. Jomon Imago is a free image tool for the Mac by
Kurashina Design.

This repository holds the releases and the bug reports for Jomon Imago. The
application's source code is not published here.

- Website: <https://imago.kurashina.jp/en/>
- Download: <https://imago.kurashina.jp/en/download>
- Guide: <https://imago.kurashina.jp/en/guide>

## Requirements

- macOS 14 or later
- A Mac with Apple silicon

## Download

Download the signed and notarized DMG from the website or from
[Releases](https://github.com/kurashina-design/jomon-imago-releases/releases).
Each release lists the SHA-256 checksum of its DMG. To check the file you
downloaded, run this in Terminal and compare the result:

```sh
shasum -a 256 Jomon-Imago-1.0.0.dmg
```

## Reporting a bug

1. In Jomon Imago, choose Help › Create Bug Report, then click Copy Report.
2. [Open an issue](https://github.com/kurashina-design/jomon-imago-releases/issues/new/choose)
   and paste it.

Issues are public. Do not attach images that you cannot share. If you attach one,
remove its location and other metadata first.

Before reporting, see [Troubleshooting](https://imago.kurashina.jp/en/guide/troubleshooting).

## Licenses

Jomon Imago is free to use, but it is not open source. It includes the following
libraries, whose licenses are in [`licenses/`](licenses/):

- libwebp: [`licenses/libwebp-COPYING.txt`](licenses/libwebp-COPYING.txt)
- mozjpeg: [`licenses/mozjpeg-LICENSE.txt`](licenses/mozjpeg-LICENSE.txt)

---

## 日本語

Web用の画像を、素早く、軽く。Jomon Imago は、Kurashina Design が作った Mac 用の無料の画像ツールです。

このリポジトリでは、Jomon Imago のリリースと不具合の報告を扱います。アプリのソースコードは公開していません。

- サイト：<https://imago.kurashina.jp/>
- ダウンロード：<https://imago.kurashina.jp/download>
- 使い方：<https://imago.kurashina.jp/guide>

### 動作環境

- macOS 14 以降
- Apple シリコンを搭載した Mac

### ダウンロード

署名と公証を済ませた DMG を、サイトか [Releases](https://github.com/kurashina-design/jomon-imago-releases/releases) からダウンロードしてください。各リリースに DMG の SHA-256 を載せています。ダウンロードしたファイルを確かめるには、ターミナルで次を実行し、結果を見比べてください。

```sh
shasum -a 256 Jomon-Imago-1.0.0.dmg
```

### 不具合の報告

1. Jomon Imago で「ヘルプ › 不具合レポートを作成」を選び、「レポートをコピー」を押します。
2. [Issue を作り](https://github.com/kurashina-design/jomon-imago-releases/issues/new/choose)、貼り付けます。

Issue は公開されます。人に見せられない画像は添付しないでください。添付するときは、位置情報などのメタデータを先に消してください。

報告の前に、[困ったときは](https://imago.kurashina.jp/guide/troubleshooting)もご覧ください。

### ライセンス

Jomon Imago は無料で使えますが、オープンソースではありません。次のライブラリを含んでおり、そのライセンスは [`licenses/`](licenses/) にあります。

- libwebp：[`licenses/libwebp-COPYING.txt`](licenses/libwebp-COPYING.txt)
- mozjpeg：[`licenses/mozjpeg-LICENSE.txt`](licenses/mozjpeg-LICENSE.txt)
