<div align="center">
  <img src="./assets/header.svg" alt="moo. - Web Engineer | Ruby on Rails" width="100%" />
</div>

## About Me

**デザインの目線で、使う人がクスッと笑えて手触りのいい Web アプリを作っています。**

- Web デザインスクールでデザイン（Figma / Illustrator / Photoshop）と HTML / CSS / JavaScript を学び、卒業後も独学で架空サイトやバナーを制作
- 独学の孤独を抜け出して「仲間と一緒に走りたい」と思い、2026年からプログラミングスクール RUNTEQ（83期）で Ruby on Rails を中心に Web 開発を学習中
- Ruby on Rails を中心に、企画・UI デザイン・実装・Docker での環境構築・CI・デプロイまで一人で一通り手がけて個人開発
- 「人とつながりながら成長して、自分なりの Give で循環させる」が軸。受講生向けの LT 会や懇親会を企画・運営しています

<a href="https://x.com/moo_v_zz"><img src="https://img.shields.io/badge/X-@moo__v__zz-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
<a href="https://note.com/moo_zzz"><img src="https://img.shields.io/badge/note-もー-41C9B4?style=for-the-badge&logo=note&logoColor=white" /></a>
<a href="https://qiita.com/mmsbox"><img src="https://img.shields.io/badge/Qiita-articles-55C500?style=for-the-badge&logo=qiita&logoColor=white" /></a>

## Main Project

### 🥀 絶望えらぁ短歌

**エラーログを貼ると、AI がその絶望を五・七・五・七・七の短歌に詠みあげてくれる、エンジニアのための供養アプリ**

<img src="./assets/zetsubou_tanka.gif" alt="絶望えらぁ短歌のデモ" width="720" />

**Problem**　開発中に出会うエラーは、つらいのに一人で抱えこみがちです。そして解決すると、そのとき何に苦しんだのかもすぐに忘れてしまいます。

**Solution**　エラーログを短歌に変えて「笑える作品」にし、ほかのユーザーと共有できるようにしました。同じエラーに苦しんだ仲間が見える仕組みで、ひとりの絶望を「あるある」に変えます。

**Highlights**
- **AI の弱点をアプリ側で補う設計**：LLM は音の数（モーラ数）を数えるのが苦手です。そこで Rails 側で「ひらがなに直して音数を数える → 各句 ±1 音以内かを検証 → 不合格なら自動でリトライ（最大3回）」という仕組みを入れ、五・七・五・七・七の形を担保しました
- **対戦の公平性を DB で担保**：かるたモード「絶望百人一首」（CPU 戦・2人対戦）で、2人が同時に札を取ったときの競合を行ロックで制御し、先に取った人だけが得点になるようにしました
- **動的 OGP 画像の生成**：ImageMagick / MiniMagick で、投稿した短歌ごとに SNS 用のシェア画像を生成しています
- **同調バッジ**：同じ型のエラーを詠んだユーザーを可視化し、「自分だけじゃない」と感じられるようにしました
- **世界観のある UI**：ダークな和風デザインに縦書きの短冊表示を合わせています。Hotwire（Turbo）で、ページを再読み込みしない SPA 風の操作感にしました。ほかにも「クソコードのお焚き上げ」やおみくじなど、遊べる機能があります
- **開発基盤**：Docker（docker compose）で開発環境を作り、GitHub Actions で RuboCop と Brakeman を自動で実行しています

- RUNTEQ 内のピッチコンテスト「BATTLE OF RUNTEQ Vol.7」で**ファイナリスト**に選ばれ、本戦で発表しました


<img src="https://skillicons.dev/icons?i=ruby,rails,docker,githubactions&theme=light" alt="Ruby, Rails, Docker, GitHub Actions" />

**Tech:** Ruby 3.3 / Rails 8.1 / Hotwire (Turbo) / OpenAI API / ImageMagick・MiniMagick / Docker / GitHub Actions / Render

🌐 App: https://despair-tanka.onrender.com/<br>
💻 Repo: https://github.com/mmsbox/zetsubou_tanka<br>
📝 開発記: [エラーログが風流な短歌になる「絶望えらぁ短歌」開発してみた（Qiita）](https://qiita.com/mmsbox/items/12e2b7e06468e1c0a98f)

## Other Works

| Work | Description | Tech | Links |
| :-- | :-- | :-- | :-- |
|  🦩&nbsp;Animal☆Sight | 実写の動物たちを攻略する、シュールな乙女ゲーム。全3ルートで、エンディングのスチルは自分で描きました。RUNTEQ祭に出展 | Rails / Render / Neon | [App](TODO) ・ [Repo](https://github.com/mmsbox/animal_otome) |
|📝&nbsp;ひとめ日報 | 部下の日報を「要約」と「要確認の印」でひと目で把握できる、上司のための日報管理アプリ。企業 × RUNTEQ の合同ハッカソン（3人チーム・約2週間）で開発し、**5チーム中2位**。PM と画面デザインを担当 | Rails 7.2 / PostgreSQL / Devise / Render | [Repo](https://github.com/koN-dot-coder/nippou-kanri) |
| 💪&nbsp;全力で励ますボタン | 押すとひたすら全力で励ましてくれる、息抜きのアプリ | HTML / CSS / JS | [App](https://mmsbox.github.io/oogesa-hagemashi/) ・ [Repo](https://github.com/mmsbox/oogesa-hagemashi) |

## Activities

- 🏆 **BATTLE OF RUNTEQ Vol.7 ファイナリスト**（『絶望えらぁ短歌』で本戦に出場）
- 🌟 スクール内の推薦数ランキングで **2026年11月 1位**（LT 会・懇親会の主催や、ハッカソンへの参加が推薦の理由）
- 🎤 受講生向けの「ゆるゆるゆーるゆるな LT 会」を主催（2026年9月に毎週開催、11月に再開）
- 🍵 期をまたいで交流する懇親会「いきなり自己紹介懇親会！？」を企画・開催
- 🥈 企業 × RUNTEQ の合同ハッカソンで **5チーム中2位**（『ひとめ日報』で PM・画面デザインを担当）
- ✍️ RUNTEQ Advent Calendar 2026 に参加。エラーの原因と解決策は Qiita に、学習の振り返りは note に毎月まとめています

## Tech Stack

| Category | Skills |
| :-- | :-- |
| **Backend** | <img src="https://skillicons.dev/icons?i=ruby,rails,postgres&theme=light" height="48" alt="Ruby, Rails, PostgreSQL" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=html,css,js,ts,react&theme=light" height="48" alt="HTML, CSS, JavaScript, TypeScript, React" /> |
| **Design** | <img src="https://skillicons.dev/icons?i=figma,ai,ps&theme=light" height="48" alt="Figma, Illustrator, Photoshop" /> |
| **Infra / Tool** | <img src="https://skillicons.dev/icons?i=docker,githubactions,git,github&theme=light" height="48" alt="Docker, GitHub Actions, Git, GitHub" /> |

<sub>ほかにも：Hotwire / RSpec / Render / Neon</sub>

## 🍒 Stats

<div align="center">
  <img src="https://streak-stats.demolab.com?user=mmsbox&card_width=1200&card_height=220&background=135,FFE3EC,EDE4FF&hide_border=true&border_radius=24&stroke=F7C6D3&ring=F0577E&fire=F0577E&currStreakNum=3B3355&currStreakLabel=E0668E&sideNums=3B3355&sideLabels=7A5FC4&dates=9A8FB0&date_format=M%20j%5B%2C%20Y%5D" width="100%" alt="GitHub Streak" />
</div>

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
