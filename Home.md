Welcome to the guild-story2-search wiki!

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

- スキル、ドロップを取得する場合、改行が入っているため「text()」ではなく「html()」で取得して、「```<br>```」を区切り文字に変換すると良いか。
    - ドロップはリンクが貼られている場合があるので正規表現で置換が必要。

### カタカナをひらがなに変換（Groovy）
- http://npnl.hatenablog.jp/entry/20090319/1237414611
    - 「ぷ」と「っ」がないので追加する。

### アイテムマスター、スキルマスターから紐付けのSQLを作成
```groovy
@Grab('com.xlson.groovycsv:groovycsv:1.1')
import com.xlson.groovycsv.CsvParser

def itemListPath = $/C:\work\workspace\guild-story2-search\guild-story2-search\master\item.csv/$
def itemListText = new File(itemListPath).text
def itemList = new CsvParser().parse(itemListText, separator: ',', quoteChar: '"')
def skillListPath = $/C:\work\workspace\guild-story2-search\guild-story2-search\master\skill.csv/$
def skillListText = new File(skillListPath).text
def skillList = new CsvParser().parse(skillListText, separator: ',', quoteChar: '"')

def outputPath = $/C:\work\20151211\import-item-skill.sql/$
def outputWriter = new File(outputPath).newWriter()

def skillMap = [:]
skillList.each {
  skillMap[it["スキル名"]] = it.ID
}

def l = []
itemList.each {
  def itemId = it.ID
  if (it["効果"]) {
    it["効果"].split("　").each {
      if (skillMap.containsKey(it)) {
        l << ["itemId" : itemId, "skillId" : skillMap[it]]
      } else {
        println "${itemId}, ${it}"
      }
    }
  }
}

l.each {
  outputWriter << "INSERT INTO item_skill(item_master_id, skill_master_id) VALUES('${it.itemId}','${it.skillId}'); "
  outputWriter << "\n"
}
outputWriter.close()
```

### スキルマスターからSQL作成
```groovy
@Grab('com.xlson.groovycsv:groovycsv:1.1')
import com.xlson.groovycsv.CsvParser

def skillListPath = $/C:\work\workspace\guild-story2-search\guild-story2-search\master\skill.csv/$
def skillListText = new File(skillListPath).text
def skillList = new CsvParser().parse(skillListText, separator: ',', quoteChar: '"')

def outputPath = $/C:\work\20151211\import-skill-master.sql/$
def outputWriter = new File(outputPath).newWriter()

skillList.each {
  outputWriter << "INSERT INTO m_skill(id, name, skill_type) VALUES(${it.ID},'${it.スキル名}','${it.種別}'); "
  outputWriter << "\n"
}
outputWriter.close()
null
```

### 超レアマスター、スキルマスターから紐付けのSQLを作成
```groovy
@Grab('com.xlson.groovycsv:groovycsv:1.1')
import com.xlson.groovycsv.CsvParser

def superRareListPath = $/C:\work\workspace\guild-story2-search\guild-story2-search\master\super_rare_master.csv/$
def superRareListText = new File(superRareListPath).text
def superRareList = new CsvParser().parse(superRareListText, separator: ',', quoteChar: '"')
def skillListPath = $/C:\work\workspace\guild-story2-search\guild-story2-search\master\skill.csv/$
def skillListText = new File(skillListPath).text
def skillList = new CsvParser().parse(skillListText, separator: ',', quoteChar: '"')

def outputPath = $/C:\work\20151227\import-supre-rare-skill/$
def outputWriter = new File(outputPath).newWriter()

def skillMap = [:]
skillList.each {
  skillMap[it["スキル名"]] = it.ID
}

def l = []
superRareList.each {
  def superRareId = it.ID
  if (it["効果"]) {
    it["効果"].split("　").each {
      if (skillMap.containsKey(it)) {
        l << ["superRareId" : superRareId, "skillId" : skillMap[it]]
      } else {
        println "${superRareId}, ${it}"
      }
    }
  }
}

l.each {
  outputWriter << "INSERT INTO super_rare_skill(super_rare_id, skill_master_id) VALUES('${it.superRareId}','${it.skillId}'); "
  outputWriter << "\n"
}
outputWriter.close()
```

### 超レアマスターからSQLを作成
```groovy
@Grab('com.xlson.groovycsv:groovycsv:1.1')
import com.xlson.groovycsv.CsvParser

def superRarePath = $/C:\work\workspace\guild-story2-search\guild-story2-search\master\super_rare_master.csv/$
def superRareText = new File(superRarePath).text
def superRareList = new CsvParser().parse(superRareText, separator: ',', quoteChar: '"')

def outputPath = $/C:\work\20151227\import-supre-rare-master.sql/$
def outputWriter = new File(outputPath).newWriter()

superRareList.each {
  outputWriter << "INSERT INTO m_super_rare(id, name, pronunciation) VALUES(${it.ID},'${it.名称}','${it.読みがな}'); "
  outputWriter << "\n"
}
outputWriter.close()
null
```

###  アイテムマスターからSQLを作成
```groovy
@Grab('com.xlson.groovycsv:groovycsv:1.1')
import com.xlson.groovycsv.CsvParser
def itemPath = $/C:\work\workspace\guild-story2-search\guild-story2-search\master\item.csv/$
def itemText = new File(itemPath).text
def itemList = new CsvParser().parse(itemText, separator: ',', quoteChar: '"')

def outputPath = $/C:\work\20160213\import-item-master.sql/$
def outputFile = new File(outputPath)
def outputWriter = outputFile.newWriter()

if (outputFile.exists()) {
  outputFile.delete()
}

itemList.each {
  outputWriter << "INSERT INTO m_item(id, name, type_name, type_info, drop_location, price, attack, dexterity, defense, evasion, magic_attack, magic_defense, critical, attack_count, max_hp, trap_release, magic_recovery, pronunciation) VALUES(${it.ID},'${it.名称}','${it.種別}','${it.種別詳細}','${it.ドロップ}',${it.価格&&it.価格!='GP'?it.価格.replace(',','').replace('GP',''):0},${it.攻撃力?:0},${it.命中精度?:0},${it.防御力?:0},${it.回避能力?:0},${it.魔法攻撃力?:0},${it.魔法防御力?:0},${it.必殺率?:0},${it.攻撃回数?:0},${it.最大HP?:0},${it.罠解除能力?:0},${it.魔法回復量?:0},'${it.読みがな}');"
  outputWriter << "\n"
}
outputWriter.close()
null
```