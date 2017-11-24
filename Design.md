# 主页面

![main-page-design.jpeg](https://bitbucket.org/repo/Gga7y4B/images/791628776-main-page-design.jpeg)

### 排名板块，目前按不同排名进行划分: editor's choice 编辑推荐，created 新游排名, payout 收入排名, votes 投票排名 等等
 * 游戏的收入和投票信息可以通过steem的API或者steemsql数据库查询获取到，我们在本地建一个数据库，缓存这些信息，这样可以加快访问速度；
 * 本地数据库与steem区块链的同步频率可以暂时设定为每30分钟同步一次
 * API接口见这里：[https://github.com/steemit/steem-js/tree/master/doc](https://github.com/steemit/steem-js/tree/master/doc)

### 每个排名版块的设定

* 每个排名版块在首页上只显示排名前10个游戏的图标信息
* 每个排名版本的后面，有一个'more>>>'按钮，点击后进入该版块，可以查看更多的隶属于这个版块的游戏

### 每个游戏在首页的显示由如下几个方面构成

* 图标
* 标题
* 开发者
* 当前收入
* 点赞数量
* 如果玩家点击图标，或者标题，则可以进入游戏页面，进行游戏

### 主页右上角

* 创建新游戏按钮
* 登录按钮
* 退出按钮


# 新建游戏页面

![new-game-design.jpeg](https://bitbucket.org/repo/Gga7y4B/images/1672034297-new-game-design.jpeg)

* 图标

* 标题

* 描述

* tag(游戏分类)：暂时预留，具体实现方式是通过预定义的列表让玩家选择，还是可以让玩家自定义填写，待定

* 上传文件

* 提交 - 玩家提交后，就直接发布到steemit上了；提交成功后，我们再在本地数据库中缓存游戏信息，方便开发者在7天以后“更新发布”；这个时候还没有在我们的网站上显示出来，数据库中的状态为“待审核”


# 游戏维护(编辑)页面

![edit-game-design.jpeg](https://bitbucket.org/repo/Gga7y4B/images/1692255461-edit-game-design.jpeg)

* 大部分同上述的“新建游戏页面”
* 发布方式分为2种：Update Publish(更新发布) 和 Renew Publish(Renew发布) 
* Update Publish只是更新之前发布的帖子的信息，以及更新游戏本身
* Renew Publish 的目的，是为了能够让开发者在第一个帖子7天到期结算后，可以再次发帖子来募集点赞。这个功能需要开发者自己每次手工点击“Renew Publish” - 后台实现就是在steemit上发一次新帖子，并且这次不需要我们的人工审核，直接发布到我们网站即可


# 审核/上架/下架页面

* 这个功能是为了确保开发者在创建游戏后，由审核团队人工验证是否允许在steemitgame网站上显示出来

* 系统保存一份可配置的“审核团队”数据库列表信息，可以增加、删除、修改

* 审核团队成员必须也使用steem账户进行登录后，才能进行审核操作

* 审核操作包括3种：待审核、允许发布、拒绝发布

* 审核操作允许填写审核信息，可以用steem的comment api来实现；相当于在开发者的post下面直接留comment

* 只有游戏的状态变为“允许发布”，才能在我们的主页上显示出来


# 游戏展示(就是玩游戏的)页面

![game-play-design.jpeg](https://bitbucket.org/repo/Gga7y4B/images/1481994311-game-play-design.jpeg)

* 标题

* 开发者

* 游戏canvas

* 当前收入

* 点赞数量

* 举报 - 需要弹出一个小对话框，填写举报原因，在我们自己本地数据库中保存 (这个也会调用steem的api对帖子进行downvote)

* 描述

* 讨论回复列表 - 这个直接在浏览器客户端从steem的区块链获取列表信息，不通过我们的服务器拿到再发给客户端；玩家可以在登录后，直接回复，回复也是直接通过steem api发给steem区块链，不经过我们的服务器

* 如果是游戏开发者自己登陆后进入这个页面，则还提供一个“编辑”按钮，点击后可以进入“游戏维护页面”


# 本地数据库

* 本地数据库用来缓存一部分有用的用户信息，加快访问速度

* 和steem区块链之间的同步频率，目前暂定为每30分钟同步一次 - 主要是同步payout,vote,是否已经结算等信息