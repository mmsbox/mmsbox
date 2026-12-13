<div align="center">
  <img src="./assets/header.svg" alt="moo. - Web Engineer | Ruby on Rails" width="100%" />
</div>

## About Me

**デザインの目線で、使う人がクスッと笑えて手触りのいい Web アプリを作っています。**

- Web デザインスクールでデザイン（Figma / Adobe）と HTML / CSS / JavaScript を学び、卒業後も独学で架空サイトやバナーを制作
- 独学の孤独を抜け出して「仲間と一緒に走りたい」と思い、2026年からプログラミングスクール RUNTEQ（83期）で Ruby on Rails を中心に Web 開発を学習中
- Ruby on Rails を中心に、企画・UI デザイン・実装・Docker での環境構築・CI・デプロイまで一人で一通り手がけて個人開発
- 「人とつながりながら成長して、自分なりの Give で循環させる」が軸。受講生向けの LT 会や懇親会を企画・運営しています
- 現在、Web エンジニアとして就職活動中

<a href="https://x.com/moo_v_zz"><img src="https://img.shields.io/badge/X-@moo__v__zz-000000?style=flat-square&logo=x&logoColor=white" /></a>
<a href="https://note.com/YOUR_NOTE_ID"><img src="https://img.shields.io/badge/note-もー-41C9B4?style=flat-square&logo=note&logoColor=white" /></a>
<a href="https://qiita.com/YOUR_QIITA_ID"><img src="https://img.shields.io/badge/Qiita-articles-55C500?style=flat-square&logo=qiita&logoColor=white" /></a>

## Main Project

### 🥀 絶望えらぁ短歌

**エラーログを貼ると、AI がその絶望を五・七・五・七・七の短歌に詠みあげてくれる、エンジニアのための供養アプリ**

<!-- TODO: スクショ or デモGIFを assets/zetsubou_tanka.png に置いてコメントを外す -->
<!-- <img src="./assets/zetsubou_tanka.png" alt="絶望えらぁ短歌" width="720" /> -->

**Problem**　開発中に出会うエラーは、つらいのに一人で抱えこみがちです。そして解決すると、そのとき何に苦しんだのかもすぐに忘れてしまいます。

**Solution**　エラーログを短歌に変えて「笑える作品」にし、ほかのユーザーと共有できるようにしました。同じエラーに苦しんだ仲間が見える仕組みで、ひとりの絶望を「あるある」に変えます。

**Highlights**
- **AI の弱点をアプリ側で補う設計**：LLM は音の数（モーラ数）を数えるのが苦手です。そこで Rails 側で「ひらがなに直して音数を数える → 各句 ±1 音以内かを検証 → 不合格なら自動でリトライ（最大3回）」という仕組みを入れ、五・七・五・七・七の形を担保しました
- **動的 OGP 画像の生成**：ImageMagick / MiniMagick で、投稿した短歌ごとに SNS 用のシェア画像を生成しています
- **同調バッジ**：同じ型のエラーを詠んだユーザーを可視化し、「自分だけじゃない」と感じられるようにしました
- **世界観のある UI**：ダークな和風デザインに縦書きの短冊表示を合わせています。Hotwire（Turbo）で、ページを再読み込みしない SPA 風の操作感にしました。ほかにも「クソコードのお焚き上げ」やおみくじなど、遊べる機能があります
- **開発基盤**：Docker（docker compose）で開発環境を作り、GitHub Actions で RuboCop と Brakeman を自動で実行しています
- RUNTEQ 内のピッチコンテスト「BATTLE OF RUNTEQ Vol.7」で**ファイナリスト**に選ばれ、本戦で発表しました

![Ruby](https://img.shields.io/badge/Ruby_3.3-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Rails](https://img.shields.io/badge/Rails_8.1-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)
![Hotwire](https://img.shields.io/badge/Hotwire-5CB85C?style=flat-square)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![ImageMagick](https://img.shields.io/badge/ImageMagick-6E4C9C?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

🌐 App: https://despair-tanka.onrender.com/
💻 Repo: https://github.com/mmsbox/zetsubou_tanka

## Other Works

| Work | Description | Tech | Links |
| :-- | :-- | :-- | :-- |
| 🦩 Animal☆Sight | 実写の動物たちを攻略する、シュールな乙女ゲーム。全3ルートで、エンディングのスチルは自分で描きました。RUNTEQ祭に出展 | Rails / Render / Neon | [App](TODO) ・ [Repo](https://github.com/mmsbox/animal_otome) |
| 📝 ひとめ日報 | チームで開発した日報アプリ。フロントエンドと進行管理を担当 | Rails | [Repo](TODO) |
| 💪 全力で励ますボタン | 押すとひたすら全力で励ましてくれる、息抜きのアプリ | HTML / CSS / JS | [App](https://mmsbox.github.io/oogesa-hagemashi/) ・ [Repo](https://github.com/mmsbox/oogesa-hagemashi) |
| ✅ react-task-app（開発中） | React の学習を兼ねたタスク管理アプリ。Feature-Based ＋ Container / Presentational の構成で開発 | React 19 / TypeScript / Vite / Docker | [Repo](TODO) |

## Activities

- 🏆 **BATTLE OF RUNTEQ Vol.7 ファイナリスト**（『絶望えらぁ短歌』で本戦に出場）
- 🌟 スクール内の推薦数ランキングで **2026年11月 1位**（LT 会・懇親会の主催や、ハッカソンへの参加が推薦の理由）
- 🎤 受講生向けの「ゆるゆるゆーるゆるな LT 会」を主催（2026年9月に毎週開催、11月に再開）
- 🍵 期をまたいで交流する懇親会「いきなり自己紹介懇親会！？」を企画・開催
- 🤝 企業 × RUNTEQ の合同ハッカソンに参加
- ✍️ RUNTEQ Advent Calendar 2026 に参加。エラーの原因と解決策は Qiita に、学習の振り返りは note に毎月まとめています

## Tech Stack

| Backend | Frontend | Design | Infra / Tool |
| :-- | :-- | :-- | :-- |
| ![Ruby](https://img.shields.io/badge/-Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white) ![Rails](https://img.shields.io/badge/-Rails-CC0000?style=flat-square&logo=rubyonrails&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![RSpec](https://img.shields.io/badge/-RSpec-CC342D?style=flat-square&logo=ruby&logoColor=white) | ![HTML5](https://img.shields.io/badge/-HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/-React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Hotwire](https://img.shields.io/badge/-Hotwire-5CB85C?style=flat-square) | ![Figma](https://img.shields.io/badge/-Figma-F24E1E?style=flat-square&logo=figma&logoColor=white) | ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Render](https://img.shields.io/badge/-Render-46E3B7?style=flat-square&logo=render&logoColor=black) ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white) |

<details>
<summary>🐾 My Farm</summary>
<br />
<a href="https://www.gitanimals.org/en-US?utm_medium=image&utm_source=mmsbox&utm_content=farm">
  <img src="https://render.gitanimals.org/farms/mmsbox" width="600" alt="my gitanimals farm" />
</a>
</details>

<br />

<div align="center">
  <img src="./assets/footer.svg" alt="Thanks for visiting!" width="100%" />
</div>
