# 7. State

```
[構文] useState関数
const [state, setState] = useState(initial);
・ state: State値を管理するための変数
・ setState: State値を更新するための関数
・ initial: Stateの初期値
```

```
[構文] useRef関数
useRef(initial);
・ initial: 初期値

実際に参照をフォームに紐づけるために*ref属性*に設定する。
初期値のvalue属性で設定してはダメ。この場合は、値が変更できなくなる。
そのため、defaultValue属性を使用する。
```

```
[構文] createPortal関数
createPortal(child, container)
・ child: 埋め込むReact要素
・ container: 埋め込み先の要素
```