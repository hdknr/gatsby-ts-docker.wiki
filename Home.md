## Typescript化

### 初期化

~~~bash
npm install -g gatsby-cli yarn
nodenv rehash
gatsby options set package-manager yarn
gatsby new gatsby-ts-docker https://github.com/gatsbyjs/gatsby-starter-blog
cd gatsby-ts-docker
~~~

### Typscript

~~~
yarn add typescript -D
npx tsc --init
~~~


gatsby-plugin-typegen:

~~~
yarn add gatsby-plugin-typegen 
~~~

- [tsconfig.json 設定](https://github.com/hdknr/gatsby-ts-docker/commit/06085a477c1701af459829995a4d3ac8287e1291)

Typescript化:

- d92ebf9ca7387cece61d499abd271cd535ef0b82

## 資料

- [Gatsby.jsのTypeScript化 2020](https://zenn.dev/ryo_kawamata/articles/gatsby-ts-2020)
- [Gatsby で config ファイルを TypeScript化する](https://miyauchi.dev/ja/posts/gatsby-typescript/)
- [Gatsby.js を完全TypeScript化する](https://qiita.com/Takepepe/items/144209f860fbe4d5e9bb)
