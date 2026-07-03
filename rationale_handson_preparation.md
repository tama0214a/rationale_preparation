# 医学研究の rationale 構築ハンズオン

このハンズオンでは、LLM（AI）と対話しつつ研究疑問をPECOで整理し、AIに「rationale を書かせる」のではなく、AI と文献管理ツールを使って「rationale の材料を整理する」。Deep Research は関連論文の候補を集める役割、Paperpile は文献と PDF を管理する役割を持つ。NotebookLM を用いて集めた文献を整理し、これらの知見を踏まえた対話を通して研究のrationaleをブラッシュアップする。

## 事前準備ガイド

最終更新: 2026-06-20

この資料は、医学研究の rationale を組み立てるハンズオンで使うアプリケーション（Deep Research、Paperpile、Google Drive、NotebookLM）について、事前に行う準備作業をまとめたものである。単なる持ち物確認ではなく、研究疑問を整理し、各アプリケーションにログインし、必要な設定を済ませ、PDF を Google Drive に同期できる状態まで整えておくことを目的とする。設定の細かい点はまずググるか AI に聞いてください。大抵は解決するはずだが、それでも不明な点があれば多田まで問い合わせてほしい。まず準備するものは次のとおり。

## まず準備するもの

- 自分のノート PC
- Google アカウント
- Google Chrome
- Deep Research / Research を使える Web 上の AI アプリ（ChatGPT、Gemini、Claude のいずれか）
- Paperpile
- Paperpile Chrome extension
- Google Drive
- NotebookLM
- 自分の研究疑問

研究疑問は、現在なんとなくやってみたいと考えているものでよい。まだ明確になっていなくても、対象となる患者や疾患、評価したい介入・曝露・診断法、アウトカムなどがふわっと浮かんでいる段階で構わない。この後の作業で明確にしていく。

## 当日の全体像

1. LLM（ChatGPT、Gemini、Claude のいずれか）と対話しながら研究疑問を明確化する。
2. ChatGPT、Gemini、Claude のいずれかの Deep Research / Research 機能で、研究疑問に関連する論文を調べる。
3. PMIDで書誌情報をPaperpileにまとめて取り込む。
4. Paperpileで論文のPDFをGoogle Driveにまとめてダウンロードする。
5. Google Drive上の PDF を NotebookLM にソースとして追加し、賢いlibraryを作る。
6. NotebookLM上で、rationale の骨格を作る。

この流れでは、AI が出したまとめや文献リストをそのまま鵜呑みにしない。文献が実在することを確認し、原文 PDF を入手した上で、それらに基づいて回答する NotebookLM の環境で背景知識を整理する。

## 前日までに行う準備作業

### 1. 自分の研究疑問を PECO で構造化する

ハンズオンでは、最初に自分の研究疑問を PECO で構造化する。PECO は、研究疑問を文献検索や rationale 作成に使いやすい形へ整理するために用いる。

準備作業:

- [ ] PECO のスライドを参考に、自分の研究疑問を PECO で構造化している。

参考スライド:

- PECO のスライド: <https://drive.google.com/file/d/1gnD0NhxH63FRvlnvD0pj2QE6srcniCr7/view?usp=sharing>

ChatGPT などの LLM に、次のように相談して手伝ってもらってもよい。

```text
あなたは疫学、臨床研究のデザインをサポートします。
以下の研究疑問を PECO の形式に落とし込んでください。
複数の PECO が考えられるときは、それぞれの疫学的な長所、短所を挙げ、どちらにするか私に確認してください。

以下、研究疑問:
```

### 2. Google アカウント

Google アカウントは、Paperpile、Google Drive、NotebookLM の中心になる。ハンズオンでは同じ Google アカウントでログインしておく。

準備作業:

- [ ] Google Drive を開ける。
- [ ] Google Drive の空き容量が十分にある。
- [ ] Google アカウントには最大15GBの無料クラウドストレージがある。ただし、Google Drive、Gmail、Google Photos で共有されるため、空き容量を事前に確認する。

無料枠を超える場合は、Google One などの有料ストレージ追加が必要になることがある。

### 3. Google Chrome

Paperpile への論文の取り込みには Chrome 拡張機能が便利なのでWebブラウザは Chrome に統一する。

準備作業:

- [ ] Chrome がインストールされている。
- [ ] Chrome で Google アカウントにログインしている。
- [ ] 拡張機能のインストールが禁止されていない。

インストール先:

- Windows: <https://www.google.com/chrome/?platform=win64>
- Mac: <https://www.google.com/chrome/?platform=mac>

拡張機能が使えることの確認方法:

1. Chrome のアドレスバーに `chrome://extensions/` と入力して開く。
2. 拡張機能の画面が開けることを確認する。

> 注: 大学や病院から貸与された PC では、管理ポリシーにより拡張機能の追加・有効化が制限されている場合があるので自分の PC を推奨。

### 4. Deep Research を使う Web 上の AI アプリ

Deep Research は、研究テーマに関連する論文を Web 上から自動で調べ、引用付きのレポートにまとめる AI の機能である。ハンズオンでは、ここから関連論文と PMID の候補を集める。

ChatGPT、Gemini、Claude の3つのうち、どれか1つを当日使える状態にする。いずれも Chrome から Web 版にアクセスできればよく、PC に専用アプリをインストールする必要はない。普段課金しているものがあればそれでよい。課金していない場合は、ChatGPT か Gemini の無料版でもよいが、軽量なモデルに制限されるとhallucinaitonが生じやすいので要注意（存在しない論文を引用する）。

準備作業:

- [ ] 選んだサービス（ChatGPT、Gemini、Claude のいずれか）にログインできる。
- [ ] Deep Research / Research が選べることを確認している。

当日は、PECOで整理した研究疑問をもとに Deep Research / Research へ調査を依頼し、関連論文と PMID を集める。

### 5. Paperpile

Paperpile は、文献情報と PDF を一元管理する文献管理ソフトである。PMID から文献情報をまとめて取り込み、一括してPDF をダウンロードし、Google Drive に同期するために使う。

アクセス先・インストール先:

- 本体（Web アプリ。ブラウザで利用し、インストールは不要）: <https://paperpile.com/>
- Chrome 拡張機能（Chrome ウェブストアからインストール）: <https://chromewebstore.google.com/detail/paperpile-extension/bomfdkbfpdhijjbeoicnfhjbdhncfhig>

準備作業:

- [ ] [Paperpile](https://paperpile.com/) に Google アカウントでログインできる。
- [ ] Paperpile のライブラリ画面を開ける。
- [ ] Paperpile Chrome extension をインストールしている。
- [ ] Chrome のツールバーに Paperpile ボタンをピン留めしている。
- [ ] Paperpile の 左下の名前をクリックし、`Settings > Data and files` で Google Drive sync をオンにしている。
- [ ] テスト用に1本の論文を Paperpile に追加し、PDF が Drive に同期されることを確認した。

### 6. NotebookLM

NotebookLM は、参照させたソースの内容に基づいて回答し、一般的なLLMと異なりhallucinationを抑制することができる。取得した論文 PDF 群を読み込ませ、研究目的に応じて関連文献を整理しながら、rationale を対話的に作るために使う（Introductionも書ける）。

準備作業:

- [ ] [NotebookLM](https://notebooklm.google.com/) を開ける。
- [ ] 新しい notebook を作成できる。
- [ ] `Add source` から Google Drive の PDF を選べる。
- [ ] Paperpile の PDF が Google Drive 上で見える。

### 費用負担の目安

このハンズオンでは、すでに各サービスを利用できる参加者は追加費用なしで進められる場合がある。ただし、無料枠や試用期間を超える場合、参加者本人に費用が発生する可能性がある。

| アプリ | 費用負担の考え方 |
|---|---|
| Google アカウント / Google Drive | Google アカウントには最大15GBの無料ストレージがある。Drive、Gmail、Photos で共有されるため、PDF を多数保存する場合は空き容量を確認する。容量不足時は Google One などの有料プランが必要になることがある。 |
| Paperpile | 30日間の無料試用がある。試用期間後も継続利用する場合は有料契約が必要。学生、教職員、研究者などは academic discount の対象になる場合がある。 |
| NotebookLM | 無料で使える範囲がある。より多いソース数、NotebookLM の高い利用上限、追加機能を使う場合は Google AI Pro / Ultra などの有料プランが必要になる場合がある。 |
| ChatGPT Deep Research | 無料または有料プランで利用できる範囲が異なる。Deep Research を十分に使うには、Plus / Pro / Business などの有料プランが必要になる場合がある。 |
| Gemini Deep Research | 無料で使える範囲がある。利用上限を増やす場合や追加機能を使う場合は Google AI Plus / Pro / Ultra などの有料プランが必要になる場合がある。 |
| Claude Research | Claude の無料プランでも Web search などは使えるが、Research 機能は Pro 以上の有料プランで提供される。Claude を使う場合は、事前に自分のプランで `Research` が選べるか確認する。 |

## 当日持参・最終確認

準備するものの詳細は冒頭の「まず準備するもの」と各準備作業の項目にまとめている。当日は、特に次の点を確認する。

- [ ] 自分のノート PC と電源アダプタを持参する。
- [ ] Google アカウントのログイン情報が分かる。
- [ ] 2段階認証に使うスマートフォンを持参する。
- [ ] PECOで定式化した研究疑問のメモを開ける。

## 問い合わせ先

準備や当日の内容について不明な点があれば、下記までお問い合わせください。

- 多田 昌史（名古屋市立大学医学部附属東部医療センター 臨床研究開発支援部）
- メール: <tada.masafumi.76r@kyoto-u.jp>


## 参考リンク

- OpenAI Help: [Deep research in ChatGPT](https://help.openai.com/en/articles/10500283-deep-research-faq)
- Google Blog: [Try Deep Research in Gemini](https://blog.google/products-and-platforms/products/gemini/google-gemini-deep-research/)
- Anthropic Blog: [Claude takes research to new places](https://claude.com/blog/research)
- Paperpile Help: [Get started with Paperpile on the web](https://paperpile.com/h/get-started-web/)
- Paperpile Help: [Install and use the Chrome extension](https://paperpile.com/h/chrome-extension/)
- Paperpile Help: [Find and download PDFs automatically](https://paperpile.com/h/find-download-pdfs/)
- Paperpile Help: [Sync with Google Drive](https://paperpile.com/h/sync-google-drive/)
- NotebookLM Help: [Create a notebook](https://support.google.com/notebooklm/answer/16206563)
- NotebookLM Help: [Add or discover new sources](https://support.google.com/notebooklm/answer/16215270)
- NotebookLM Help: [Privacy and Terms of Use](https://support.google.com/notebooklm/answer/17004255)
