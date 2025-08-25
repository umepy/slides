---
theme: penguin
highlighter: shiki
lineNumbers: false
info: |
  ## AI×エンジニア キャリア戦略
  非エンジニア・ジュニアエンジニア向け講演会
  2025年8月25日 @ 恵比寿ビジネスタワー
drawings:
  persist: false
transition: slide-left
title: 【AI×エンジニア】未経験から時給1万円を目指すエンジニアキャリア戦略
mdc: true
download: true
layout: intro
fonts:
  # 標準テキスト用
  sans: Noto Sans JP
  # UnoCSS で `font-serif` クラスを指定したとき用
  serif: Noto Serif JP
  # コードブロック用
  mono: Fira Code
---
# 【AI×エンジニア】<br/>未経験から**時給1万円**を目指す<br/>エンジニアキャリア戦略

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    生成AI・NLPの最前線で活躍する梅本晴弥氏が語る<br/>
    初心者でも市場価値を高める方法
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <span>2025年8月25日</span>
</div>

---
transition: fade-out
layout: two-cols
---

# 自己紹介

<div class="text-sm">

**梅本 晴弥**（うめもと はるや）

<v-clicks>

- 🏢 **Tripia株式会社** 代表取締役
- 🤖 MLエンジニア / AI顧問
- 🎓 青山学院大学大学院 修士（工学）
- 🏆 生成AIハッカソン優秀賞受賞
- 📜 GCP Professional Data Engineer認定

</v-clicks>

</div>

::right::

<div class="ml-8 mt-8">

<v-clicks>

### 専門分野

- **強化学習**
- **自然言語処理（NLP）**
- **生成AI**
- **画像処理**

### 使用技術

- Python / PyTorch
- Google Cloud Platform
- 対話システム開発

</v-clicks>

</div>

---
layout: intro
---

# 今日お話しすること

<div class="text-2xl" style="line-height: 2.5;">

<v-clicks>

📈 **エンジニア市場の変化**

🎯 **稼げるスキルマップ**

🚀 **効率的な学習方法**

💡 **明日から始める第一歩**

</v-clicks>

</div>

---
transition: slide-up
---

# Part 1

## エンジニアキャリア戦略入門

### ～AIは敵か？味方か？～

---

# あなたの不安、共感します

<div class="text-xl mt-8">

<v-clicks>

- 「**AIに仕事を奪われる**のでは？」

- 「今からプログラミングを学んでも**遅い**のでは？」

- 「エンジニアとして**食べていける**のか？」

- 「何から**始めればいい**かわからない」

</v-clicks>

</div>

<v-click>

<div class="mt-12 text-center text-2xl font-bold text-green-400">
その不安、チャンスに変えましょう！
</div>

</v-click>

---
layout: two-cols
---

# ChatGPT登場前後で何が変わった？

### Before（〜2022年）

<v-clicks>

- 🔧 コードは全て手書き
- 📚 ドキュメントも手作業
- 🐛 デバッグは経験頼み
- ⏰ 単純作業に時間を浪費

</v-clicks>

::right::

<div class="ml-4">

### After（2023年〜）

<v-clicks>

- 🤖 AIがコード生成をサポート
- 📝 ドキュメント自動生成
- 🎯 デバッグをAIが支援
- 💡 **創造的な仕事に集中**

</v-clicks>

</div>

<v-click>

<div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 text-xl font-bold text-blue-400">
→ AIは「仕事を奪う敵」ではなく「生産性を上げる相棒」
</div>

</v-click>

---

# データで見るAIエンジニアの需要

<div class="grid grid-cols-2 gap-8 mt-8">

<div>

### 求人数の推移

<div class="text-center mt-4">
<div class="text-5xl font-bold text-green-400">3.2倍</div>
<div class="text-sm mt-2">（2022年→2024年）</div>
</div>

</div>

<div>

### 平均単価の上昇

<div class="text-center mt-4">
<div class="text-5xl font-bold text-blue-400">+45%</div>
<div class="text-sm mt-2">AI活用スキル保有者</div>
</div>

</div>

</div>

<v-click>

<div class="mt-12 p-6 bg-gradient-to-r from-purple-500/20 to-pink-500/20 rounded-lg">
<div class="text-xl font-bold text-center">
💡 AIを「使える」エンジニアの市場価値は急上昇中
</div>
</div>

</v-click>

---
layout: center
---

# 時給1万円エンジニアの共通点

<div class="mt-8 space-y-6">

<v-clicks>

<div class="flex items-center gap-4">
<div class="text-4xl">1️⃣</div>
<div class="text-xl">**基礎技術**（Web/モバイル）がある</div>
</div>

<div class="flex items-center gap-4">
<div class="text-4xl">2️⃣</div>
<div class="text-xl">**AI活用スキル**を持っている</div>
</div>

<div class="flex items-center gap-4">
<div class="text-4xl">3️⃣</div>
<div class="text-xl">**掛け合わせ**で価値を生み出せる</div>
</div>

</v-clicks>

</div>

<v-click>

<div class="mt-12 text-center text-2xl font-bold text-yellow-400">
= 「Web開発 × AI」「データ分析 × AI」など
</div>

</v-click>

---

# 稼げるスキルマップ

<div class="mt-8">

```mermaid {scale: 0.8}
graph LR
    A[基礎スキル] --> B[専門スキル]
    B --> C[AI活用]
    C --> D[高単価案件]
    
    A1[HTML/CSS/JS] --> B
    A2[Python基礎] --> B
    A3[Git/GitHub] --> B
    
    B --> B1[Web開発]
    B --> B2[データ分析]
    B --> B3[モバイル開発]
    
    C --> C1[ChatGPT API]
    C --> C2[画像生成AI]
    C --> C3[自然言語処理]
    
    style D fill:#f9f,stroke:#333,stroke-width:4px
```

</div>

<v-click>

<div class="mt-8 text-center text-xl">
📍 あなたの現在地はどこですか？<br/>
🎯 次に目指すステップを明確にしましょう
</div>

</v-click>

---
transition: slide-left
---

# Part 2

## "稼げるスキル"の磨き方

### ～再現可能な学習ロードマップ～

---

# 挫折しない学習ロードマップ

<div class="mt-8">

```mermaid {theme: 'neutral', scale: 0.7}
graph TD
    A[スタート] --> B[基礎固め<br/>2-3ヶ月]
    B --> C[AIに触れる<br/>1-2ヶ月]
    C --> D[実践プロジェクト<br/>2-3ヶ月]
    D --> E[専門分野深掘り<br/>継続]
    E --> F[時給1万円達成！]
    
    style A fill:#90EE90
    style F fill:#FFD700
```

</div>

<v-clicks>

<div class="grid grid-cols-2 gap-4 mt-8 text-sm">

<div class="p-4 bg-blue-500/10 rounded">
**Step 1: 基礎固め**
- Python基礎
- Git/GitHub
- 基本的なWeb技術
</div>

<div class="p-4 bg-green-500/10 rounded">
**Step 2: AIに触れる**
- ChatGPT API
- 簡単な自動化
- プロンプトエンジニアリング
</div>

</div>

</v-clicks>

---

# Step 1: 基礎固めの具体例

<div class="mt-8 space-y-6">

<v-clicks>

### 📚 おすすめ学習リソース（無料）

<div class="grid grid-cols-2 gap-4">

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">
**Python基礎**
- [Python公式チュートリアル](https://docs.python.org/ja/3/tutorial/)
- [Progate Python コース](https://prog-8.com/courses/python)
- 学習時間: 約30時間
</div>

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">
**Git/GitHub**
- [GitHub Skills](https://skills.github.com/)
- [サル先生のGit入門](https://backlog.com/ja/git-tutorial/)
- 学習時間: 約10時間
</div>

</div>

### 💡 学習のコツ

- 毎日30分でもいいから**継続**する
- 完璧を求めず、**まず動かす**
- わからないことは**AIに聞く**（ChatGPT、Claude）

</v-clicks>

</div>

---

# Step 2: AIに触れてみよう

<div class="mt-6">

### 🚀 最初の一歩：ChatGPT APIを使ってみる

```python {all|1-2|4-8|10-13}
import openai
openai.api_key = "your-api-key"

# シンプルな質問応答
response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": "Pythonとは？"}]
)

# これだけで動く！
print(response.choices[0].message.content)
# 出力: Pythonは、読みやすく書きやすい...
```

</div>

<v-click>

<div class="mt-8 p-4 bg-yellow-500/10 rounded">
💡 **ポイント**: 難しい理論は後回し。まず動かして「できた！」を体験
</div>

</v-click>

---

# インプット < アウトプット

<div class="text-center text-3xl font-bold mt-8">
知識を詰め込むより<br/>
<span class="text-5xl text-gradient-primary">作る</span>ことが最速
</div>

<v-clicks>

<div class="grid grid-cols-3 gap-4 mt-12">

<div class="p-4 bg-gradient-to-br from-blue-500/20 to-purple-500/20 rounded-lg">
<div class="text-lg font-bold mb-2">📚 インプット</div>
<div class="text-sm">20%</div>
</div>

<div class="col-span-2 p-4 bg-gradient-to-br from-green-500/20 to-yellow-500/20 rounded-lg">
<div class="text-lg font-bold mb-2">🔨 アウトプット</div>
<div class="text-sm">80%</div>
</div>

</div>

<div class="mt-8 text-center text-xl">
「完璧な知識」より「動くプロダクト」
</div>

</v-clicks>

---

# 初心者でも作れるポートフォリオ例

<div class="grid grid-cols-2 gap-6 mt-8">

<v-clicks>

<div class="p-4 bg-blue-500/10 rounded-lg">
<div class="text-lg font-bold mb-2">🤖 AIチャットボット</div>
<div class="text-sm">
- 特定分野の専門家Bot
- 例：料理レシピ提案Bot
- 使用技術：ChatGPT API + Streamlit
</div>
</div>

<div class="p-4 bg-green-500/10 rounded-lg">
<div class="text-lg font-bold mb-2">🎨 画像生成アプリ</div>
<div class="text-sm">
- 指定スタイルで画像生成
- 例：アニメ風変換アプリ
- 使用技術：Stable Diffusion API
</div>
</div>

<div class="p-4 bg-purple-500/10 rounded-lg">
<div class="text-lg font-bold mb-2">📊 データ分析ツール</div>
<div class="text-sm">
- SNS投稿の感情分析
- 例：X(Twitter)ポジネガ分析
- 使用技術：Python + NLP
</div>
</div>

<div class="p-4 bg-yellow-500/10 rounded-lg">
<div class="text-lg font-bold mb-2">📝 文章自動生成</div>
<div class="text-sm">
- ブログ記事の下書き生成
- 例：SEO最適化記事作成
- 使用技術：GPT-4 API
</div>
</div>

</v-clicks>

</div>

<v-click>

<div class="mt-8 text-center p-4 bg-gradient-to-r from-pink-500/20 to-orange-500/20 rounded-lg">
💡 **ポイント**: 自分の興味×AI = オリジナルプロダクト
</div>

</v-click>

---

# 最強の学習サイクル

<div class="mt-8">

```mermaid {theme: 'neutral', scale: 0.9}
graph LR
    A[学ぶ] --> B[作る]
    B --> C[発信する]
    C --> D[フィードバック]
    D --> A
    
    style C fill:#FFD700
```

</div>

<v-clicks>

<div class="grid grid-cols-3 gap-4 mt-8">

<div class="text-center">
<div class="text-3xl mb-2">📚</div>
<div class="font-bold">学ぶ</div>
<div class="text-sm mt-2">
新しい技術や<br/>概念を理解
</div>
</div>

<div class="text-center">
<div class="text-3xl mb-2">🔨</div>
<div class="font-bold">作る</div>
<div class="text-sm mt-2">
実際に手を動かして<br/>プロダクト作成
</div>
</div>

<div class="text-center">
<div class="text-3xl mb-2">📢</div>
<div class="font-bold text-yellow-400">発信する</div>
<div class="text-sm mt-2">
GitHub/X(Twitter)<br/>で共有
</div>
</div>

</div>

<div class="mt-8 p-4 bg-gradient-to-r from-blue-500/20 to-green-500/20 rounded-lg text-center">
**発信のメリット**：フィードバックがもらえる・モチベーション維持・仲間が見つかる
</div>

</v-clicks>

---

# 私の学習法を公開

<div class="mt-8 space-y-6">

<v-clicks>

### 🎯 GCP Professional Data Engineer 取得時の勉強法

<div class="grid grid-cols-2 gap-4">

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">
**平日（1日2時間）**
- 朝30分：公式ドキュメント読む
- 昼30分：ハンズオン練習
- 夜1時間：模擬試験＆復習
</div>

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">
**週末（1日4時間）**
- プロジェクト実装
- ブログ記事執筆
- コミュニティで質問
</div>

</div>

### 🚀 新技術のキャッチアップ方法

1. **論文より実装**：arXivより先にGitHubのデモを触る
2. **コミュニティ活用**：Discord、Slackで最新情報収集
3. **週1アウトプット**：学んだことを必ず形にする

</v-clicks>

</div>

---
layout: center
---

# Q&Aセッション

<div class="text-2xl mt-8">

### よくある質問

<v-clicks>

❓ **文系でもエンジニアになれますか？**

❓ **何歳からでも始められますか？**

❓ **AIエンジニアに必要な数学レベルは？**

❓ **フリーランスと正社員、どちらがいい？**

</v-clicks>

</div>

<v-click>

<div class="mt-12 text-xl text-center">
その他のご質問もお気軽にどうぞ！
</div>

</v-click>

---

# まとめ：今日からできる3つのこと

<div class="mt-8 space-y-8">

<v-clicks>

<div class="flex items-start gap-4">
<div class="text-3xl">1️⃣</div>
<div>
<div class="text-xl font-bold">Python環境を構築</div>
<div class="text-sm mt-2">Google Colabなら5分で始められます</div>
</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">2️⃣</div>
<div>
<div class="text-xl font-bold">ChatGPT APIキーを取得</div>
<div class="text-sm mt-2">無料枠でも十分学習可能です</div>
</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">3️⃣</div>
<div>
<div class="text-xl font-bold">作りたいものを1つ決める</div>
<div class="text-sm mt-2">小さくてOK。まず「完成」を目指しましょう</div>
</div>
</div>

</v-clicks>

</div>

---
layout: center
class: text-center
---

# 最後に

<div class="text-2xl mt-8 leading-relaxed">

<v-clicks>

AIは仕事を奪う敵ではありません

あなたの可能性を広げる**最強の味方**です

今日この瞬間から、あなたの挑戦が始まります

</v-clicks>

</div>

<v-click>

<div class="mt-12 text-3xl font-bold text-gradient-primary">
一緒に時給1万円エンジニアを目指しましょう！
</div>

</v-click>

---

layout: end
class: text-center
---

# ご清聴ありがとうございました

<div class="mt-8">

### 梅本 晴弥

<div class="mt-4 space-y-2">

🏢 Tripia株式会社 代表取締役

🤖 MLエンジニア / AI顧問

</div>

</div>

<div class="mt-12 text-lg">
懇親会でお待ちしています！<br/>
お気軽にご質問・ご相談ください
</div>

---
layout: center
---

# 参加特典のご案内

<div class="mt-8 space-y-6">

<v-clicks>

### 🎁 本日の参加者限定特典

<div class="p-6 bg-gradient-to-r from-purple-500/20 to-pink-500/20 rounded-lg">

1. **AI時代のスキル＆キャリア設計コンサル**（1万円相当）
   - 個別相談30分

2. **適性年収診断**
   - スキルシート提出で詳細分析

3. **AI×エンジニア スキルアップコミュニティ**
   - 無料参加権（通常月額3,000円）

</div>

<div class="text-center mt-8">
📱 QRコードから申し込みページへ
</div>

</v-clicks>

</div>

---

# Appendix: おすすめリソース集

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div>

### 📚 学習サイト

- [Coursera - Machine Learning](https://www.coursera.org/learn/machine-learning)
- [Fast.ai](https://www.fast.ai/)
- [Kaggle Learn](https://www.kaggle.com/learn)
- [Google AI](https://ai.google/education/)

### 🛠 開発ツール

- [Google Colab](https://colab.research.google.com/)
- [Hugging Face](https://huggingface.co/)
- [Streamlit](https://streamlit.io/)
- [Gradio](https://www.gradio.app/)

</div>

<div>

### 👥 コミュニティ

- [AI勉強会 Tokyo](https://www.meetup.com/ai-tokyo/)
- [JDLA（日本ディープラーニング協会）](https://www.jdla.org/)
- [機械学習の勉強会](https://mlstudyjp.connpass.com/)

### 📖 書籍

- 「ゼロから作るDeep Learning」
- 「Pythonではじめる機械学習」
- 「仕事ではじめる機械学習」

</div>

</div>

<div class="mt-6 text-center text-sm">
💡 まずは無料リソースから始めましょう！
</div>
