# 8. ルータ
*ルーティング*とは、リクエストURLに応じた処理の受け渡し先を決定すること、あるいはその仕組みのことを言う。   
*SPA(Single Page Application)*を実装する上で欠かせない仕組みです。   
*ルーティング機能*を提供するモジュールのことを**ルーター**という。

## 8.1. React Router
Reactでは、ルーティング機能を実現するライブラリとして、**React Router**が用意されている。  
**React Router**は、Create React App標準では組み込まれない為、以下のコマンドであらかじめプロジェクトに、  
組み込んむ必要がある。
```
npm install --save react-router-dom
```
### 8.1.1. ルート情報の定義
React Routerはルート定義する複数の関数/コンポーネントが存在しますが、まずは、   
**createBrowserRouter**関数を利用することをお勧めする。
```
[構文] createBrowserRouter 関数
createBrowserRouter(routes [,opts])

・ routes: ルート情報
・ opts: ルートオプション(「オプション名:値,・・・・」形式)
```
### 8.1.2. Route コンポーネントの主な属性
Routeコンポーネントには以下のような属性を渡せる  
|属性|意味|
|:---|:---|
|path|リクエストパス|
|element|ルーターによって呼び出されるコンポーネント|
|index|インデックスルートか|
|caseSensitive|大文字小文字を無視するか|
|loader|ルート描画時に使用するデータを提供するローダー|
|action|ルートからデータ送信された場合に呼び出されるアクション|
|errorElement|ルート描画時に例外が発生した場合に呼び出されるコンポーネント|

### 8.1.3. navigate関数
navigate関数はuseNavigate関数から取得できる。

### 8.1.4. ルートパラメータ
useParamsは、受け取ったルートパラメータ群を取得するための関数です。
戻り値からは、オブジェクトにアクセスするのと同じ要領で、「params.名前」または、「params[名前]」でアクセス可能。

```
import { useParams } from 'react-router-dom';

export default function MyArticle() {
    const params = useParams();
    return (
        <div>
            No. {params.id}の記事情報です。
        </div>
    );
}
```

### 8.1.5. クエリ情報
クエリ情報を取得する場合はuseSearchParams関数を利用する。   
useSearchParams関数の戻り値は、クエリ情報の集合paramsとクエリ情報を更新するための関数setParamsの配列。   
変数paramsの実体はURLSearchParamsオブジェクト。よって、個々のクエリ情報にはgetメソッドでアクセスが可能です。   
```
import { useSearchParams } from "react-router-dom";

export default function MyAirticle() {
    const [params, setParams] = useSearchParams();
    return (
        <div>
            No. {params.get('id')}の記事情報です。
        </div>
    );
}
```