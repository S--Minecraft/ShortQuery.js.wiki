# DOM
`ShortQuery`と`$$`は同値です

## DOM取得
### `$$(query)`
`document.querySelectorAll(query)`のショートハンドです  
CSSと同じクエリでDOMを取得します

### `$$.id(id)` `$$.I(id)`
`document.getElementById(id)`のショートハンドです  
id名でDOMを取得します

### `$$.class(class)` `$$.C(class)`
`document.getElementsByClassName(class)`のショートハンドです  
class名でDOMを取得します  
IE8以下(2016/01/11でサポート終了されるそうです)では動作しません

### `$$.tag(tag)` `$$.T(tag)`
`document.getElementsByTagName(tag)`のショートハンドです  
タグ名でDOMを取得します

### `$$.query(query)` `$$.$(query)`
`document.querySelector(query)`のショートハンドです  
CSSと同じクエリでDOMを一つ取得します

### `$$.queryAll(query)` `$$.$$(query)`
`document.querySelectorAll(query)`のショートハンドです  
CSSと同じクエリでDOMを取得します

## DOM作成
### `$$.create(tag)` `$__(tag)`
`document.createElement(tag)`のショートハンドです  
DOMを作成します

## その他
### `$$.each(DOM, cb)`
`DOM`にDOMの配列(ex.あるDOMのchildrenなど)を流すと
`cb(それぞれのDOM, i)`に指定した関数をそれぞれ実行します

# DOM
## DOM検索
### `DOM.childClass()` `DOM.C()`
`DOM.getElementsByClassName()`のショートハンドです  
class名からそのDOMの子のDOMを取得します  
IE8以下(2016/01/11でサポート終了されるそうです)では動作しません

### `DOM.childTag()` `DOM.T()`
`DOM.getElementsByTagName()`のショートハンドです  
タグ名からそのDOMの子のDOMを取得します

### `DOM.query()` `DOM.$()`
`DOM.querySelector()`のショートハンドです  
CSSと同じクエリからそのDOMの子のDOMを1つ取得します

### `DOM.queryAll()` `DOM.$$()`
`DOM.querySelectorAll()`のショートハンドです  
CSSと同じクエリからそのDOMの子のDOMを取得します

## DOM追加/削除
### `DOM.addLast(DOM)`
`DOM.appendChild(DOM)`のショートハンドです  
そのDOMの子の最後にDOMを追加します

### `DOM.addFirst(DOM)`
そのDOMの子の最初にDOMを追加します

### `DOM.addBefore(DOM)`
そのDOMの前にDOMを追加します

### `DOM.addAfter(DOM)`
そのDOMの後にDOMを追加します

### `DOM.remove(DOM)`
そのDOMを削除します

### `DOM.removeChildren(DOM)`
そのDOMの子をすべて削除します  
IE8(2016/01/11でサポート終了されるそうです)以下では動作しません

## DOMプロパティ取得
### `DOM.getAttr(attrName)` `DOM.attr(attrName)`
`DOM.getAttribute()`のショートハンドです  
属性を取得します

### `DOM.setAttr(attrName, value)` `DOM.attr(attrName, value)`
`DOM.setAttribute()`のショートハンドです  
属性を設定します

### `DOM.removeAttr(attrName)` `DOM.rmvAttr(attrName)`
`DOM.removeAttribute()` のショートハンドです
属性を削除します

### `DOM.getClass()` `DOM.class()`
classを取得します  
IE9以下では動作しません(IE9でも動作するようにするつもりです)

### `DOM.setClass(class)` `DOM.class(class)`
配列または文字列(一つの場合など)でclassを設定します

### `DOM.addClass(class)`
classを追加します  
IE9以下では動作しません(IE9でも動作するようにするつもりです)

### `DOM.removeClass(class)`
classを削除します  
IE9以下では動作しません(IE9でも動作するようにするつもりです)

### `DOM.toggleClass(class)`
classをトグルします  
IEでは動作しません(IE9～では動作するようにするつもりです)

### `DOM.hasClass(class)`
classがついているか確認します  
IE9以下では動作しません(IE9でも動作するようにするつもりです)