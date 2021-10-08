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
- [package.json](https://github.com/hdknr/gatsby-ts-docker/commit/0eef451d229784d7d8d4d0357ada948c9cc2de71)

Typescript化:

- https://github.com/hdknr/gatsby-ts-docker/commit/4a7df76836f90b48b58d372d951df75c4d58a47f

## 資料

- [Gatsby.jsのTypeScript化 2020](https://zenn.dev/ryo_kawamata/articles/gatsby-ts-2020)
- [Gatsby で config ファイルを TypeScript化する](https://miyauchi.dev/ja/posts/gatsby-typescript/)
- [Gatsby.js を完全TypeScript化する](https://qiita.com/Takepepe/items/144209f860fbe4d5e9bb)
