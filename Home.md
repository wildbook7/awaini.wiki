Welcome to the awaini wiki!

***
### 目的
色々な技術に対する個人的な整理（今後のために使い方を蓄積しておく）

***
### 目的の背景
2021年から `React/TypeScript` を使用したWebアプリ開発業務を行ってきました。  
参画するプロジェクトにより使用技術が異なり、  
時間が経つと使用したことのある技術でも使い方のノウハウを忘れてしまいがちです。

ネット上には今欲しい情報に対する玉石混交な情報が溢れていて、  
組合せ技術のバージョン違いなどで動作しないなど、よく起こります。

生成AIに質問することで、だいぶ解決できるようにはなっていますが、  
個人的に整理していくことで理解も深まっていくと考えています。


***
### 技術スタック (アルファベット順)
* `ESLint`
* `Jest`
* `MUI`
* `Next.js`
* `PostgreSQL`
* `Prisma` ORM (オブジェクト リレーショナル マッピング ライブラリー)
* `React`
* `Redux Toolkit`
* `Storybook`
* `Tailwind CSS`
* `TypeScript`
* `Vercel` インフラ環境(デプロイ先 https://awaini.vercel.app/)

***
### 開発メモ
* モジュールのバージョン指定で `@latest` を気軽に使うと、モジュール間の相性などでうまく動かないことがあります。
* 書籍[『これからはじめるReact実践入門』](https://amzn.asia/d/8cJRsqJ)の Chapter 11 を元にして、JavaScript のコードを TypeScript に変えています。
* 書籍には記載されていませんが、Google Books API をクエリー形式で使用するには、環境変数 `GOOGLE_BOOKS_API_KEY` が必要になります。
* 技術スタックとして「Storybook」「Redux」「Jest」の順に追加しています。

***
### 参考 URL
* [メルカリグループの技術スタック](https://engineering.mercari.com/technology-stack/)
* [Build a Next.js app in Storybook with React Server Components and Mock Service Worker](https://storybook.js.org/blog/build-a-nextjs-app-with-rsc-msw-storybook/)
* https://storybook.js.org/tutorials/
* https://rakuraku-engineer.com/posts/tag/Nextjs/
* [Zenn での Lexical に関する記事](https://zenn.dev/topics/lexical)