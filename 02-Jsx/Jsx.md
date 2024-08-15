# 2. JSXのルール

## 2.1. 唯一のルート要素を持つこと
1. 以下のコードは不可
```
root.render(
    <p>Reactをはじめよう！</p>
    <p>JSXの基本</p>
);
```
2. 上記、1の例では要素全体を「\<div\>」などの要素で括る
```
root.render(
    <div>
        <p>Reactをはじめよう！</p>
        <p>JSXの基本</p>
    </div>
);
```
3. ダミー要素として\<React.Fragment\>を使用する
```
root.render(
    <React.Fragment?>
        <p>Reactをはじめよう！</p>
        <p>JSXの基本</p>
    </React.Fragment>
):
```
4. 上記、3の省略系\<\>～\</\>
```
root.render(
    <>
        <p>Reactをはじめよう！</p>
        <p>JSXの基本</p>
    </>
);
```
5. 空要素は「～/\>」で終えること
6. 名前の異なる属性が存在する
   1. class ⇒ className
   2. for ⇒ htmlFor
   3. tabindex ⇒ tabIndex
7. コメント構文\<!-- ～ --\>は利用できない。
   
## 2.2. JSX式にJavaScript式を埋め込む {・・・}
1. エスケープ処理を解除する
```
const str = "こんにちは、世界!<br />さようなら、私";
root.render(<p dangerouslySetInnerHTML={{ __html: str }}></p>);
```
2. 属性値前後のクォートはつけない。
```
const url = "https://wings.msn.to/";
root.render(
    <a href={url}>サポートサイト</a>
);
```
3. style属性の指定にはオブジェクトを利用する
オブジェクトリテラルではハイフン形式の名前(background-color)は、camelCase記法(backgroundColor)とする
```
const style = {
    color: 'Red',
    backgroundColor: 'Yellow'
};
```
4. 属性を纏めて設定する
オブジェクトリテラルと「...」演算子を利用することで、複数の属性を纏めて設定することが可能
```
const attrs = {
    src: 'https://wings.msn.to/image/wings.jpg',
    alt: '',
    title: 'WINGSプロジェクト'
};

root.render(
    <img {...attrs} />
);
```

