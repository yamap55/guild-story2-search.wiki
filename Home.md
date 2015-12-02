Welcome to the guild-story2-memo wiki!

## メモ
### アイテムマスタ
アイテムのマスタは[wiki](http://wikiwiki.jp/guildmono2/)の[アイテム一覧](http://wikiwiki.jp/guildmono2/?%A5%A2%A5%A4%A5%C6%A5%E0%B0%EC%CD%F7)で下記のスクリプトで取得し、適当にフォーマット。

```javascript
var list = []
$(".style_table tr").each(function(i,d){
  var a = $(d).find("td").map(function(j,dd){return $(dd).text()});
  if (a[1]) {
    list.push(a[1]);
  }
});
$.each(list,function(i,d){console.log(d)});
```

- スキルを取得する場合、改行が入っているため「text()」ではなく「html()」で取得して、「```<br>```」を区切り文字に変換すると良いか。

### カタカナをひらがなに変換（Groovy）
- http://npnl.hatenablog.jp/entry/20090319/1237414611
    - 「ぷ」と「っ」がないので追加する。