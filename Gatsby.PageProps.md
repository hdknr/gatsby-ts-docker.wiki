- [gatsby/index.d.ts](https://github.com/gatsbyjs/gatsby/blob/master/packages/gatsby/index.d.ts#L80)

~~~ts
export type PageProps<
    DataType = object,
    PageContextType = object,
    LocationState = WindowLocation["state"]
    > = {
        path: string                                // ページのパス
        uri: string                                 // ページのURI
        location: WindowLocation<LocationState>     // @reat/routeが渡す window.document 
        navigate: NavigateFn                        // ナビゲーションコントローラー
        children: undefined                         // ルートの user-land コンポーネント
        params: Record<string, string>              // `matchPath` されたページの URL パラメータ
        pageResources: {                            // コンポーネントんビルドプロセス情報
            component: React.Component
            json: {
                data: DataType
                pageContext: PageContextType
            }
            page: {
                componentChunkName: string
                path: string
                webpackCompilationHash: string
                matchPath?: string
            }
        }
        /**
         * GraphQLクエリで渡されたデータ
         * [generics](https://www.typescriptlang.org/play/#example/generic-functions),
         * 
         * 例)
         * 
         * import {PageProps} from "gatsby"
         *
         * type IndexQueryProps = { downloadCount: number }
         * type IndexPageProps = PageProps<IndexQueryProps>
         *
         * export default (props: IndexPageProps) => {
         *   ..
         *
         */
        data: DataType


        /**
         * ページの作成中に渡されたコンテキスト。
         * `createPage` をつかうとジェネリックスで拡張可能
         * 
         * 例)
         *
         * import {PageProps} from "gatsby"
         *
         * type IndexQueryProps = { downloadCount: number }
         * type LocaleLookUpInfo = { translationStrings: any } & { langKey: string, slug: string }
         * type IndexPageProps = PageProps<IndexQueryProps, LocaleLookUpInfo>
         *
         * export default (props: IndexPageProps) => {
         *   ..
         */
        pageContext: PageContextType
    }
~~~