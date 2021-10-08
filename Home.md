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

- [404: .js -> .tsx](/hdknr/gatsby-ts-docker/commit/d322a60a3863f5bb0957587034c3a1f09e5e3adf)
- [bio: .js -> .tsx](/hdknr/gatsby-ts-docker/commit/589d3dd1f3498cc0031af00f5da932b9c2e3ab2a)
- [component: seo: .js ->            .tsx](/hdknr/gatsby-ts-docker/commit/6f62c611f250b0e12e3774bbb1b682ea3e1a5d69)
- [yarn add @types/react-helmet            -D](/hdknr/gatsby-ts-docker/commit/93215072683af92b42ac0cdcdc6da8a66fd99465)
- [component: layout: 型を定義](/hdknr/gatsby-ts-docker/commit/aadae79bb325e86ef7b86fe7d20146c46316571d)
- [__PATH_PREFIX__ の型定義(定数)](/hdknr/gatsby-ts-docker/commit/2258b938a343e0c178a1f31159419a20b6ddb04b)
- [component: layout: .js ->            .tsx](/hdknr/gatsby-ts-docker/commit/4646cb50ea9ecabc7cc256c46553f7cf328c406a)
- [component: layout: .js ->            .tsx](/hdknr/gatsby-ts-docker/commit/a0612bd919fc5517b8c021326c92ead66368b928)
- [component:bio: js ->            tsx](/hdknr/gatsby-ts-docker/commit/22f6f543a9a3a5e5ae2db3e84f3f986b2b4a596d)
- [index:js ->tsx](/hdknr/gatsby-ts-docker/commit/4a7df76836f90b48b58d372d951df75c4d58a47f)
- [gatsby build: gatsby-types.ts            生成](/hdknr/gatsby-ts-docker/commit/d92ebf9ca7387cece61d499abd271cd535ef0b82)
- [GraphQL: query names](/hdknr/gatsby-ts-docker/commit/eb15c2a249d069476a9a8ddcd6cc2e73be0fb7f3)

## 資料

- [Gatsby.jsのTypeScript化 2020](https://zenn.dev/ryo_kawamata/articles/gatsby-ts-2020)
- [Gatsby で config ファイルを TypeScript化する](https://miyauchi.dev/ja/posts/gatsby-typescript/)
- [Gatsby.js を完全TypeScript化する](https://qiita.com/Takepepe/items/144209f860fbe4d5e9bb)
