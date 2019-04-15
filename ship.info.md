## Introduction 介绍

Ship's figure&other text info.

Don't be afraid of the length of the article,

you can use it with just a few readings about parameter's description.

舰娘属性，以及其他能用文本表述的内容。

不要害怕文章长度，你只需读一下关于参数的介绍便可使用。

Query URL quick example 简单示例URL :

**host/v1/ship/info? `match=?` & [ `matchfmt=?` &  `resfmt=?`]**

## ~~Resource status code 资源状态码~~ 

not yet designed

HTTP code?Or in json customize response code?

## Parameter 参数

### 0. Overall list	一览表

For details, please refer to the corresponding section below.

具体属性介绍请参见下文对应部分。

|parameter name|mandatory parameter|values|default value|brief description|
|---|---|---|---|---|
|match|Yes|user input|N/A|ship'name in some format|
|matchfmt|No|`ja_kana`<br>`ja_jp`<br>`ja_romaji` <br>`zh_hans`|`zh_hans`|舰娘名格式|
|resfmt|No|`json`<br>`img`|`json`|响应数据的格式|
---
|参数名|是否必须|取值|默认值|简单说明|
|---|---|---|---|---|
|match|是|用户输入|N/A|某种格式的舰娘名字|
|matchfmt|否|`ja_kana`<br>`ja_jp`<br>`ja_romaji` <br>`zh_hans`|`zh_hans`|舰娘名格式|
|resfmt|否|`json`<br>`img`|`json`|响应数据的格式|

### 1. match	(match text)	匹配文字（舰娘名）

|Mandatory parameter?|是否必须？|Yes|
|---|---|---|
|-|-|-|

#### Values&meaning 取值与含义

* `name string`
	* The name of the ship mother expressed in a certain format, 
	* the specific format refers to the `matchfmt` parameter.
	* 以某种格式表达的舰娘名字，具体格式参照`matchfmt`参数。

#### Additional explanation 额外说明

The server will use the value of the `match` parameter to search for the ship name.

Specifically, the string header matching is used to match ship. 
That is, in regex: ^(name string).

服务器会以`match`参数的值为舰娘名搜索结果。

具体是以字符串首匹配实现的。即以正则 ^(name string) 搜索数据集。

### 2. matchfmt (match format)	舰娘名格式

|Mandatory parameter?|是否必须？|No|
|---|---|---|
|Default value|默认值|`zh_hans`|

#### Values&meaning 取值与含义

* `ja_jp`
	* Japanese kanji format, for example : 長門
	* 日文汉字格式，例：長門
	* -space-line-
	* 台灣朋友應該也可以使用該格式作為繁體中文的搜索模式
	* p s : 如果不能的話，請原諒我的狹窄知識面，
	* 只是粗略搜索了一下，發現日本自造字在艦c中都沒有使用
	* 而且我知道Unicode編碼的話，同形漢字是同一個碼
	
* `ja_kana`
	* Japanese kana format, example : ながと
	* 日语假名格式，例：ながと

* `ja_romaji`
	* Japanese romaji format, example : nagato
	* Not case sensitive
	* English native speaker can use this format
	* 日语罗马音格式，例：nagato
	* 大小写不敏感
	
* `zh_hans`
	* Simplified Chinese format, example : 长门
	* 简体中文格式，例：长门
	* 不支持玩梗式别称，所以别忘了丸优、秋津丸之类的正名，会伤心的，她们。
	* 使中文的朋友当然还是用这个格式更顺手，如果有中文输入法的话。

#### Additional explanation 额外说明

\1. There seem to be some missing names in the dataset. 

* especially languages other than Chinese,

* I am not inconvenient to check.

* If you encounter a missing name, please post an issue in this project 

* or help update and commit to the project [WhoCallsTheFleet-DB](https://github.com/TeamFleet/WhoCallsTheFleet-DB/tree/master/db).

* If there is a lot missing, I will write Python reptile to get them on wiki,

* or set up a POST form webpage.
 
\2.Regarding the matching of non_japan ships, the translation may be ambiguous.
 
* Please use the Roman tone as the priority format.(but jp_romaji format=en_us format, so DM.)

\1.数据集里好像有一些名字是缺失的，我一个人实在不方便检查。

* 碰到缺失情况请在本项目发issue或帮忙更新并commit到项目 [WhoCallsTheFleet-DB](https://github.com/TeamFleet/WhoCallsTheFleet-DB/tree/master/db)。

* 如果缺失很多的话我会

	* 写python爬虫从各wiki上抓取数据

	* 或者写一个POST页面请热心网友帮忙补全。

\2. 关于海外舰的匹配，译名可能引起歧义，请以罗马音为优先格式。

### 3. resfmt	(response format)	响应的数据格式

|Mandatory parameter?|是否必须？|No|
|---|---|---|
|Default value|默认值|`json`|

#### Values&meaning 取值与含义

* `json`
	* Server respond in the json format
	* 以json格式作为响应
	
* `img`
	* Server respond as a low resolution jpg|png format image,
	* image contains the data that user cares most about.
	* Such as figure, default equipment, and so on.
	* BTW, language on the image is Chinese, due to the data I hold now.
	* -space-line-
	* 以一张低分辨率的jpg|png图片作为响应
	* 图片包含了一些最重要的信息，比如属性和初始装备等。
	* (其实是萌百舰C板的数据表格的截图)

#### Additional explanation 额外说明

I wrote a small story in Chinese about why I design image format,

which is irrelevant for API usage, so I will not translate it.

The story tries to argue that the graphic is a data format 

that is easy to handle and "human friendly".

设置image这个格式，是我对于人机交互方面的一种观察，

说一个小故事：

给我图片数据集的眠，在我们玩家QQ群里架设了一个机器人分享舰c信息，而她本人是一个非it专业人士。

她，优先使用了图片作为数据存储与展示的手段（给wiki大量截图并保存到本地）。

这使我意识到（想起大学时学的HCI课），在现有人机交互手段中，图形仍然是很“人类友好”的通信方式。

一张图片的信息量很大，像本项目的舰娘数据图片数据集，本身就是一个暗含封装思想的信息集合。

而且如果抛开修改不便的缺点，图像很方便保存，索引与展示（给人类）。

本项目暂时不考虑GET以外的HTTP方法，服务对象是类似酷Q机器人一样的终端，这个图片格式很适合本项目。

（而且，正好我拿到了这个数据集。）

<!--
	### ~~lng	(language)	语言~~

	If the response contains lines, language becomes a usable parameter.

	At first I wanted to add the lines to the data set,

	but after analysis, I dismissed the idea.

	Maybe We'll use it later?

	开始我想把台词也加进去，这时需要本地化属性，但是

	1. 我手头没数据，要去写爬虫爬 

	2. 我觉得快速交付可用产品更重要。

	3. 台词并不Yes目标用户的关注重点，也不方便在IM那么窄的对话框里展示。

	所以我打消了这个念头。

	但...也不能这么绝对，所以我想了想还是把这个属性写Wiki里头了。
-->

## Response description 响应属性解释

### 1. Json format	json格式

```
{
	"response": {
		"rescode": ?,
		"resmsg": ?,
	},
	"data": {
		"ship_form_num":number,
		"ship_data":[
			{form1},
			{form2},
			{form3}...
			
			for ship_data's element's description,
			see ship_data page, it's too long to write here.
		]
	}
}
```

* `response`
	* `rescode` response code
	* `resmsg` response message
	* Don't know where the resource status code stay,
	* so I give it a place in json.
	* 暂时还没看到消息状态码怎么设计，我先给它在json里留了一个位置。
	
* `data`
	* `ship_form_num` *number*
		* *Number of this ship's  form, also*`ship_data`*'s length* 
		* 该舰娘形态数量
	* `ship_data` *[object]*
		* Each form's detail info in a json list, too detail to write here.
		* 包含每个形态的具体信息的一个json列表，太长了以至于我另写了一个页面来介绍。
		* [ship_data description	详细介绍](https://github.com/boholder/KanColleREST/wiki/ship_data)

### 2. Image format	图片格式

Oh... please don't care about ugly colors.

![](https://i.ibb.co/WvcLDD8/e1.png)

中文省略啦，本来就是中文图片。

## Example 例子

Take Shiratsuyu Class Destroyer: **Murasame** as an example.

以白露型驱逐舰:**村雨**为例。

### 1. Json format	json格式

URL :

**host/v1/ship/info? `match=村雨` & `matchfmt=zh_hans` & `resfmt=json`**

```
Haven't written yet
```

### 2. Image format	图片格式

URL :

**host/v1/ship/info? `match=村雨` & `matchfmt=zh_hans` & `resfmt=img`**

![](https://i.ibb.co/wQLdQ01/1.jpg)