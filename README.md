<div align="center">

# Satoru Kamiko

**Web エンジニア志望｜Ruby on Rails**

<a href="https://trace-the-effort.onrender.com/"><img src="https://img.shields.io/badge/App-マイ取説ラボ-184735?style=for-the-badge"/></a>
<a href="https://qiita.com/310tea"><img src="https://img.shields.io/badge/Qiita-310tea-55C500?style=for-the-badge&logo=qiita&logoColor=white"/></a>

</div>

---

## About Me

- 電子部品商社の営業内勤 → 英国でワーキングホリデー（カフェ勤務）→ ホテルのフロントとして勤務しながら、2025年11月からプログラミングスクール RUNTEQ で Web 開発を学習中
- 商社では Excel VBA で在庫計画ツールを作り、発注数量の整理から発注依頼までの作業時間を 120分から60分に短縮
- FitStart | 渡英中にエンジニアを目指し、働きながら独学でフィットネスアプリを開発（React / Node.js・Express、2025年1月〜11月）
- RUNTEQ | Ruby on Rails を中心に、設計・実装・テスト・CI・ステージング環境での確認・デプロイまで個人で開発
- 現在、Web エンジニアとして就職活動中

---

## Main Project

### 📝 マイ取説ラボ

日々の小さな気づきが、あなた専用の学習 Tips になる。忙しい社会人のための学習の振り返りアプリ

<a href="https://trace-the-effort.onrender.com/"><img src="https://raw.githubusercontent.com/3106ksk/MyTorisetsuLab/develop/public/ogp.png" width="600" alt="マイ取説ラボ"/></a>

**Problem**
学習を成果だけで測ると、成果が出ない時期の頑張りも、成果が出たときに何が効いたのかも見えなくなる。学習時間や達成した数は残っても、その数字を生んだ工夫は残らず、記録もアプリやノートに分かれて見返しにくい

**Solution**
学習を始めてから記録するまでを1つのアプリで行い、学習後の気づき（よかったこと・次への改善点）から自分だけの Tips を作る。週のはじめに良くしたい点（始めやすさ・集中・決めた内容への取り組み）を選ぶと、週の記録からそれに合わせた傾向を返す

**Highlights**

- MVP を友人に使ってもらい、「目標ごとの自分の記録が分かるとよい」という声を受けて、目標ごとに記録・集計し、週の傾向を返す設計に変更
- Tips を中間テーブル `goal_skill_settings` で目標ごとに設定（1つの目標に最大3つ）し、学習開始時に目標に設定済みかを検証
- 学習記録に4つの学習ステータス（実行中・一時停止中・評価待ち・評価済み）を持たせ、戻る・再読み込み・別タブでも今の状態の画面へ戻す。進行中の記録は DB の部分一意インデックスでも1件に保つ
- 週の傾向は、集計・判定・選択を3つの Service Object に分けて判定。記録が少ない週の揺れを考え、比べる条件（両方の週に3回以上・35ポイント以上の差）を決めた
- 学習後評価の評価・Rank・ステータス・気づきを1つのトランザクションで保存し、どれかが失敗したらすべてロールバック
- GitHub Actions で RSpec / RuboCop / Brakeman / bundler-audit を自動実行。本番と同じ構成のステージング環境で確かめてから公開

![Ruby](https://img.shields.io/badge/Ruby_3.4-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Rails](https://img.shields.io/badge/Rails_8.1-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)
![Hotwire](https://img.shields.io/badge/Hotwire-5CB85C?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(Neon)-316192?style=flat-square&logo=postgresql&logoColor=white)
![Devise](https://img.shields.io/badge/Devise-4B0000?style=flat-square&logo=ruby&logoColor=white)
![RSpec](https://img.shields.io/badge/RSpec-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

- 🌐 App: https://trace-the-effort.onrender.com/
- 💻 Repo: https://github.com/3106ksk/MyTorisetsuLab

---

## 📝 Articles（Qiita）

開発中に出会った技術課題を、再現・検証の過程と設計判断まで含めて記事にしています。

- [Rails 8 + Devise でユーザー名重複時に 500 エラーが発生する仕組みと、create からビュー表示までの流れ](https://qiita.com/310tea/items/9d8bb69d5d28c749779c)（2026-12）
- [【Rails8】Rails8標準のSolid Trifecta思想でRenderデプロイしたら cable database エラーが出た話と対処方法](https://qiita.com/310tea/items/a4ec45a5a685b6af1ea3)（2026-05）
- [Rubyのクラス、インスタンス、メソッドについて理解のために解説してみた](https://qiita.com/310tea/items/19f6d8645b200556c046)（2025-12）
- [【解決済み】Strava OAuth認証で"redirect_uri invalid"エラーが出た時の対処法とENV設定の落とし穴](https://qiita.com/310tea/items/3be0a8d2ff82a2c7df25)（2025-09）

<a href="https://qiita.com/310tea"><img src="https://img.shields.io/badge/Qiita-310tea-55C500?style=flat-square&logo=qiita&logoColor=white"/></a>

---

## Other Works

| Work | Description | Tech | Links |
| --- | --- | --- | --- |
| 🏃 FitStart<br><img src="https://raw.githubusercontent.com/3106ksk/fittrack-app/main/frontend/public/og-image-fitstart.png" width="200" alt="FitStart"/> | 運動記録と健康指標に基づくスコアを可視化し、運動の振り返りと継続を支援するフィットネスアプリ（2025年1月〜11月・開発終了） | React / Vite / Node.js・Express / PostgreSQL | [App](https://fitstart-frontend.vercel.app/login) ・ [Repo](https://github.com/3106ksk/fittrack-app) |

---

## Tech Stack

<table align="center">
<tr>
<td width="50%" align="center" valign="top">

### Backend

<img src="https://skillicons.dev/icons?i=ruby,rails,nodejs,express" />

### Frontend

<img src="https://skillicons.dev/icons?i=js,react,vite,tailwind" />

</td>
<td width="50%" align="center" valign="top">

### Database

<img src="https://skillicons.dev/icons?i=postgres" />

### Tool

<img src="https://skillicons.dev/icons?i=docker,git,github,githubactions" />

</td>
</tr>
</table>
