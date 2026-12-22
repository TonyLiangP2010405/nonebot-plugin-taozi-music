# 2026-12-22 曲库更新记录

本次扩充新增 76 条可单独点播的曲目，编号 134–209，曲库由 133 条增至 209 条。覆盖 2026 年 12 月最新歌切、10 月歌回、5 月生日会、1–6 月寒洛茗/小羊五月/嗤纸条等切片，以及旧多 P 合集中尚未单独收录的分 P。

## 来源核验

使用 `agent-reach` 的 B 站后端 `bili-cli` 搜索视频并读取完整元数据，核对主播主页引用、发布日、分 P 页码与 CID。所有条目均逐一通过 B 站 `web-interface/view` 与 `player/playurl`（`fnval=16`）接口确认返回 DASH 音频流；下表 CID 为 2026-12-22 核验时的值。

筛选规则与之前保持一致：

- 只收录小小桃纸哟本人演唱或清唱的切片，排除 AI 翻唱/合成歌曲（如 BV1ekSczTEtL《桃纸请吃牛肉干》、`桃纸AI翻唱_*` 系列）及纯 reaction/闲聊视频。
- 同一场演唱被不同 UP 主转载时只保留一条，优先选用画面干净、标题明确为桃纸本人的来源。
- 多 P 视频按实际分 P 页码填写 `part`，不把整场合集当成一个连续音频。
- 日期为北京时间视频发布日期，不等同于实际演唱日期。

## 本次主要新增

- 2026-12-16 鸭鸭的呆毛 7 P 合集：BV1nnmDzmEix 含《昔涟》《痒》《凤凰于飞》《空港》《冻结》《圣诞星》《默》，正片标题只列了前五首，按实际分 P 全部收录（134–140）。
- 2026-12-02 鸭鸭的呆毛：《何者》（141）。
- 2026-10：BV1VGnd6NE1W 补入《烟火里的尘埃》《好想爱这个世界啊》（142–143）；记录园长的芋头《向天再借五百年》（144）。
- 2026-06-21 鸭鸭的呆毛 13 P 唱歌合集：BV1EujW6GEmf 收录《痴心绝对》《手放开》《成都》《当爱已成往事》《六月的雨》《逍遥叹》《一吻天荒》《简单爱》（两段）《范特西》《我可以》《你听得到》（146–157）；单曲视频 BV1EHj86tELk 收录《笨小孩 + 爱情买卖》（145）。
- 2026-05-03 生日会：寒洛茗 BV1b49fB7Eq8 4 P 含《耀斑（电音版）》《野火（电音版）》《Poker Face》《鲜花》（159–162）。
- 2026-04 寒洛茗/双刀纸袋布/涼城zzz：补充《太空曼波》《最长的电影》《泡沫》《心愿便利贴》《melody》《maps》《绅士》《Lydia》《断了的弦》（163–171）。
- 2026 年初切片：寒洛茗、小羊五月、嗤纸条、青之梦Dream、妙语卧瓜补充《白日梦蓝》《My Heart Will Go On》《普通Disco》《她说》《男孩别哭》《敕勒歌》《海阔天空》《水手》《喜欢你》《学猫叫》《默》《天堂》《套马杆》《阳光彩虹小白马》《千纸鹤》《chocolate ice》《夜空中最亮的星》、新春五连《好运来/好日子/恭喜发财/自由飞翔/好汉歌》，以及《朝天门》《搁浅》《生命因你而火热 + 泸沽湖》《哈基米曼波》《百年孤寂》《小猪佩奇拜年歌》《雨爱（清唱）》《宝贝（清唱）》（172–202）。
- 旧多 P 合集补录：歌剧2、三天三夜、Letting Go、怒放的生命、呼吸决定、我的好妈妈、奇妙能力歌（203–209）。

## 新增曲目明细

| 编号 | 歌曲 | 来源分P | 切片UP主 | 时长 | CID（核验时） |
|---:|---|---|---|---:|---:|
| 134 | 昔涟（桃纸12.16 live） | [BV1nnmDzmEix P1](https://www.bilibili.com/video/BV1nnmDzmEix/?p=1) | 鸭鸭的呆毛 | 2:53 | 44508906740 |
| 135 | 痒（桃纸12.16 live） | [BV1nnmDzmEix P2](https://www.bilibili.com/video/BV1nnmDzmEix/?p=2) | 鸭鸭的呆毛 | 4:12 | 44505368069 |
| 136 | 凤凰于飞（桃纸12.16 live） | [BV1nnmDzmEix P3](https://www.bilibili.com/video/BV1nnmDzmEix/?p=3) | 鸭鸭的呆毛 | 4:47 | 44505432549 |
| 137 | 空港（桃纸12.16 live） | [BV1nnmDzmEix P4](https://www.bilibili.com/video/BV1nnmDzmEix/?p=4) | 鸭鸭的呆毛 | 3:20 | 44505893231 |
| 138 | 冻结（桃纸12.16 live） | [BV1nnmDzmEix P5](https://www.bilibili.com/video/BV1nnmDzmEix/?p=5) | 鸭鸭的呆毛 | 4:47 | 44506022087 |
| 139 | 圣诞星（桃纸12.16 live） | [BV1nnmDzmEix P6](https://www.bilibili.com/video/BV1nnmDzmEix/?p=6) | 鸭鸭的呆毛 | 3:00 | 44506088337 |
| 140 | 默（桃纸12.16 live） | [BV1nnmDzmEix P7](https://www.bilibili.com/video/BV1nnmDzmEix/?p=7) | 鸭鸭的呆毛 | 4:47 | 44509563174 |
| 141 | 何者（桃纸12.02 live） | [BV1WxkvzhEJk](https://www.bilibili.com/video/BV1WxkvzhEJk/) | 鸭鸭的呆毛 | 2:31 | 44109794848 |
| 142 | 烟火里的尘埃（桃纸10.26 live） | [BV1VGnd6NE1W P1](https://www.bilibili.com/video/BV1VGnd6NE1W/?p=1) | 鸭鸭的呆毛 | 5:10 | 43071177201 |
| 143 | 好想爱这个世界啊（桃纸10.26 live） | [BV1VGnd6NE1W P4](https://www.bilibili.com/video/BV1VGnd6NE1W/?p=4) | 鸭鸭的呆毛 | 4:22 | 43071964048 |
| 144 | 向天再借五百年（桃纸10.15 live） | [BV1chJ16EEoc](https://www.bilibili.com/video/BV1chJ16EEoc/) | 记录园长的芋头 | 3:29 | 42772400785 |
| 145 | 笨小孩 + 爱情买卖（桃纸6.21 live） | [BV1EHj86tELk](https://www.bilibili.com/video/BV1EHj86tELk/) | 鸭鸭的呆毛 | 7:37 | 39292964328 |
| 146 | 痴心绝对（桃纸6.21 live） | [BV1EujW6GEmf P2](https://www.bilibili.com/video/BV1EujW6GEmf/?p=2) | 鸭鸭的呆毛 | 4:33 | 39273565268 |
| 147 | 手放开（桃纸6.21 live） | [BV1EujW6GEmf P3](https://www.bilibili.com/video/BV1EujW6GEmf/?p=3) | 鸭鸭的呆毛 | 4:02 | 39273631217 |
| 148 | 成都（桃纸6.21 live） | [BV1EujW6GEmf P4](https://www.bilibili.com/video/BV1EujW6GEmf/?p=4) | 鸭鸭的呆毛 | 5:35 | 39273693855 |
| 149 | 当爱已成往事（桃纸6.21 live） | [BV1EujW6GEmf P5](https://www.bilibili.com/video/BV1EujW6GEmf/?p=5) | 鸭鸭的呆毛 | 5:05 | 39273695681 |
| 150 | 六月的雨（桃纸6.21 live） | [BV1EujW6GEmf P6](https://www.bilibili.com/video/BV1EujW6GEmf/?p=6) | 鸭鸭的呆毛 | 3:39 | 39273696524 |
| 151 | 逍遥叹（桃纸6.21 live） | [BV1EujW6GEmf P7](https://www.bilibili.com/video/BV1EujW6GEmf/?p=7) | 鸭鸭的呆毛 | 2:16 | 39273759109 |
| 152 | 一吻天荒（桃纸6.21 live） | [BV1EujW6GEmf P8](https://www.bilibili.com/video/BV1EujW6GEmf/?p=8) | 鸭鸭的呆毛 | 4:46 | 39273760406 |
| 153 | 简单爱（桃纸6.21 live 一） | [BV1EujW6GEmf P9](https://www.bilibili.com/video/BV1EujW6GEmf/?p=9) | 鸭鸭的呆毛 | 2:30 | 39273761268 |
| 154 | 简单爱（桃纸6.21 live 二） | [BV1EujW6GEmf P10](https://www.bilibili.com/video/BV1EujW6GEmf/?p=10) | 鸭鸭的呆毛 | 4:52 | 39273762308 |
| 155 | 范特西（桃纸6.21 live） | [BV1EujW6GEmf P11](https://www.bilibili.com/video/BV1EujW6GEmf/?p=11) | 鸭鸭的呆毛 | 1:33 | 39273826903 |
| 156 | 我可以（桃纸6.21 live） | [BV1EujW6GEmf P12](https://www.bilibili.com/video/BV1EujW6GEmf/?p=12) | 鸭鸭的呆毛 | 4:58 | 39273827919 |
| 157 | 你听得到（桃纸6.21 live） | [BV1EujW6GEmf P13](https://www.bilibili.com/video/BV1EujW6GEmf/?p=13) | 鸭鸭的呆毛 | 1:58 | 39273890236 |
| 158 | 被窝演唱会串烧（桃纸7.12 live） | [BV1PxN36XEd4](https://www.bilibili.com/video/BV1PxN36XEd4/) | 记录园长的芋头 | 3:24 | 39888421797 |
| 159 | 耀斑（桃纸5.3生日会电音版） | [BV1b49fB7Eq8 P1](https://www.bilibili.com/video/BV1b49fB7Eq8/?p=1) | 寒洛茗 | 3:28 | 38063704969 |
| 160 | 野火（桃纸5.3生日会电音版） | [BV1b49fB7Eq8 P2](https://www.bilibili.com/video/BV1b49fB7Eq8/?p=2) | 寒洛茗 | 3:35 | 38063837112 |
| 161 | Poker Face（桃纸5.3生日会） | [BV1b49fB7Eq8 P3](https://www.bilibili.com/video/BV1b49fB7Eq8/?p=3) | 寒洛茗 | 3:31 | 38063967565 |
| 162 | 鲜花（桃纸5.3生日会） | [BV1b49fB7Eq8 P4](https://www.bilibili.com/video/BV1b49fB7Eq8/?p=4) | 寒洛茗 | 5:37 | 38064162209 |
| 163 | 太空曼波（桃纸4.20清唱） | [BV1ykoPBbEkY](https://www.bilibili.com/video/BV1ykoPBbEkY/) | 双刀纸袋布 | 3:17 | 37655544673 |
| 164 | 最长的电影（桃纸4.18 live） | [BV1yGdLBREGS](https://www.bilibili.com/video/BV1yGdLBREGS/) | 涼城zzz | 6:50 | 37590598719 |
| 165 | 泡沫（桃纸4.29 live） | [BV18u9DBoEYs](https://www.bilibili.com/video/BV18u9DBoEYs/) | 寒洛茗 | 4:09 | 37948426722 |
| 166 | 心愿便利贴（桃纸4.27 live） | [BV1BmoCBbETu P1](https://www.bilibili.com/video/BV1BmoCBbETu/?p=1) | 寒洛茗 | 4:08 | 37882037512 |
| 167 | melody（桃纸4.27 live） | [BV1BmoCBbETu P2](https://www.bilibili.com/video/BV1BmoCBbETu/?p=2) | 寒洛茗 | 4:21 | 37882039902 |
| 168 | maps（桃纸4.27 live） | [BV1BmoCBbETu P3](https://www.bilibili.com/video/BV1BmoCBbETu/?p=3) | 寒洛茗 | 3:09 | 37882103883 |
| 169 | 绅士（桃纸4.27 live） | [BV1BmoCBbETu P4](https://www.bilibili.com/video/BV1BmoCBbETu/?p=4) | 寒洛茗 | 4:49 | 37882167405 |
| 170 | Lydia（桃纸4.18 live） | [BV1k7dLBHEmE](https://www.bilibili.com/video/BV1k7dLBHEmE/) | 寒洛茗 | 3:49 | 37590664519 |
| 171 | 断了的弦（桃纸4.6 live） | [BV1M9SZBKEbX](https://www.bilibili.com/video/BV1M9SZBKEbX/) | 寒洛茗 | 4:49 | 37291295964 |
| 172 | 白日梦蓝（桃纸3.23 live） | [BV1eBQoB5EWL P1](https://www.bilibili.com/video/BV1eBQoB5EWL/?p=1) | 寒洛茗 | 4:42 | 36916560157 |
| 173 | My Heart Will Go On（桃纸3.23 live） | [BV1eBQoB5EWL P2](https://www.bilibili.com/video/BV1eBQoB5EWL/?p=2) | 寒洛茗 | 5:01 | 36916955240 |
| 174 | 普通Disco（桃纸3.23 live） | [BV1eBQoB5EWL P3](https://www.bilibili.com/video/BV1eBQoB5EWL/?p=3) | 寒洛茗 | 3:20 | 36917020147 |
| 175 | 她说（桃纸3.20 live） | [BV1BEApzJEWK](https://www.bilibili.com/video/BV1BEApzJEWK/) | 寒洛茗 | 5:09 | 36843225379 |
| 176 | 男孩别哭（桃纸3.12 live） | [BV1uRcrzDEhA P3](https://www.bilibili.com/video/BV1uRcrzDEhA/?p=3) | 寒洛茗 | 5:00 | 36649175099 |
| 177 | 敕勒歌（桃纸12.10 live） | [BV1nfmtBYEcA](https://www.bilibili.com/video/BV1nfmtBYEcA/) | 寒洛茗 | 4:03 | 34641677658 |
| 178 | 海阔天空（桃纸12.31 live） | [BV1SeigBiEuu](https://www.bilibili.com/video/BV1SeigBiEuu/) | 嗤纸条 | 5:28 | 35100560026 |
| 179 | 水手（桃纸12.19即兴 live） | [BV1CTBFBwEnE](https://www.bilibili.com/video/BV1CTBFBwEnE/) | 青之梦Dream | 2:06 | 34847262979 |
| 180 | 阿司匹林 + 给你呀 + 小跳蛙（桃纸12.18 live） | [BV1jCqQBvEUo](https://www.bilibili.com/video/BV1jCqQBvEUo/) | 嗤纸条 | 7:25 | 34823997506 |
| 181 | 喜欢你（桃纸1.3 live） | [BV1nHiqB8EQA](https://www.bilibili.com/video/BV1nHiqB8EQA/) | 寒洛茗 | 3:54 | 35166618637 |
| 182 | 学猫叫（桃纸1.3 live） | [BV12XiqBuEti](https://www.bilibili.com/video/BV12XiqBuEti/) | 寒洛茗 | 3:25 | 35166227190 |
| 183 | 默（桃纸1.3 live） | [BV1WfiqBNEHM](https://www.bilibili.com/video/BV1WfiqBNEHM/) | 寒洛茗 | 5:21 | 35165962928 |
| 184 | 天堂（桃纸1.9 live） | [BV1SbrNBAES8](https://www.bilibili.com/video/BV1SbrNBAES8/) | 寒洛茗 | 5:47 | 35284911291 |
| 185 | 套马杆（桃纸1.27 live） | [BV1Qy6uByEBF P1](https://www.bilibili.com/video/BV1Qy6uByEBF/?p=1) | 寒洛茗 | 1:18 | 35649028885 |
| 186 | 阳光彩虹小白马（桃纸1.27 live） | [BV1Qy6uByEBF P2](https://www.bilibili.com/video/BV1Qy6uByEBF/?p=2) | 寒洛茗 | 3:39 | 35649030405 |
| 187 | 千纸鹤（桃纸2.15 live） | [BV1mAZxBbEUf P1](https://www.bilibili.com/video/BV1mAZxBbEUf/?p=1) | 寒洛茗 | 4:00 | 36083663524 |
| 188 | chocolate ice（桃纸2.15 live） | [BV1mAZxBbEUf P2](https://www.bilibili.com/video/BV1mAZxBbEUf/?p=2) | 寒洛茗 | 2:47 | 36083731769 |
| 189 | 夜空中最亮的星（桃纸2.15 live） | [BV1mAZxBbEUf P3](https://www.bilibili.com/video/BV1mAZxBbEUf/?p=3) | 寒洛茗 | 4:11 | 36083925016 |
| 190 | 好运来（桃纸2.17新春限定） | [BV18gZ3BtEfe P1](https://www.bilibili.com/video/BV18gZ3BtEfe/?p=1) | 寒洛茗 | 3:25 | 36109616910 |
| 191 | 好日子（桃纸2.17新春限定） | [BV18gZ3BtEfe P2](https://www.bilibili.com/video/BV18gZ3BtEfe/?p=2) | 寒洛茗 | 2:46 | 36109877335 |
| 192 | 恭喜发财（桃纸2.17新春限定） | [BV18gZ3BtEfe P3](https://www.bilibili.com/video/BV18gZ3BtEfe/?p=3) | 寒洛茗 | 3:13 | 36109944913 |
| 193 | 自由飞翔（桃纸2.17新春限定） | [BV18gZ3BtEfe P4](https://www.bilibili.com/video/BV18gZ3BtEfe/?p=4) | 寒洛茗 | 4:09 | 36110076549 |
| 194 | 好汉歌（桃纸2.17新春限定） | [BV18gZ3BtEfe P5](https://www.bilibili.com/video/BV18gZ3BtEfe/?p=5) | 寒洛茗 | 3:03 | 36110207326 |
| 195 | 朝天门（桃纸2.8 live） | [BV1nzcwztEcS](https://www.bilibili.com/video/BV1nzcwztEcS/) | 小羊五月 | 3:52 | 35915304281 |
| 196 | 搁浅（桃纸独唱live） | [BV1hGkjBqEpc](https://www.bilibili.com/video/BV1hGkjBqEpc/) | 小羊五月 | 5:10 | 35507342653 |
| 197 | 生命因你而火热 + 泸沽湖（桃纸1.17 live） | [BV1ovrQByEb6](https://www.bilibili.com/video/BV1ovrQByEb6/) | 小羊五月 | 10:22 | 35447441857 |
| 198 | 哈基米曼波（桃纸1.10 live） | [BV1AM6UBCE4X](https://www.bilibili.com/video/BV1AM6UBCE4X/) | 小羊五月 | 3:12 | 35307914820 |
| 199 | 百年孤寂（桃纸1.10 live） | [BV1z76UBiEJY](https://www.bilibili.com/video/BV1z76UBiEJY/) | 小羊五月 | 5:31 | 35307720065 |
| 200 | 小猪佩奇拜年歌（桃纸1.10 live） | [BV1c56UBzEVM](https://www.bilibili.com/video/BV1c56UBzEVM/) | 小羊五月 | 3:12 | 35307589460 |
| 201 | 雨爱（桃纸1.13清唱） | [BV1GBriBtEB3](https://www.bilibili.com/video/BV1GBriBtEB3/) | 妙语卧瓜 | 4:40 | 35349925554 |
| 202 | 宝贝（桃纸11.28清唱） | [BV1KeS3BYELC](https://www.bilibili.com/video/BV1KeS3BYELC/) | 双刀纸袋布 | 4:13 | 34317536634 |
| 203 | 歌剧2（桃纸海豚音） | [BV1wcb163E9Y P1](https://www.bilibili.com/video/BV1wcb163E9Y/?p=1) | 鸭鸭的呆毛 | 3:17 | 40937393661 |
| 204 | 三天三夜（桃纸歌切） | [BV1NBh56aEMn P1](https://www.bilibili.com/video/BV1NBh56aEMn/?p=1) | 鸭鸭的呆毛 | 4:20 | 41257995981 |
| 205 | Letting Go（桃纸歌切） | [BV1LdtU6TEgr P1](https://www.bilibili.com/video/BV1LdtU6TEgr/?p=1) | 鸭鸭的呆毛 | 4:04 | 41531147223 |
| 206 | 怒放的生命（桃纸歌切） | [BV1rTckzrE5H P1](https://www.bilibili.com/video/BV1rTckzrE5H/?p=1) | 鸭鸭的呆毛 | 4:51 | 36649700135 |
| 207 | 呼吸决定（桃纸歌切） | [BV1GitV6PEJY P1](https://www.bilibili.com/video/BV1GitV6PEJY/?p=1) | 鸭鸭的呆毛 | 3:28 | 41495888548 |
| 208 | 我的好妈妈（桃纸歌切） | [BV1GitV6PEJY P2](https://www.bilibili.com/video/BV1GitV6PEJY/?p=2) | 鸭鸭的呆毛 | 1:08 | 41496152293 |
| 209 | 奇妙能力歌（桃纸歌切） | [BV1L4fcYnEqn P3](https://www.bilibili.com/video/BV1L4fcYnEqn/?p=3) | 三绿一百盒 | 3:16 | 29190456466 |

## 备注

- 本次未执行 QQ 语音发送实测，只核验了元数据与音频流可用性；原有测试与语音发送逻辑未改动。
- 因不同来源包含同一首歌的不同现场版本，曲库内存在同名曲目（如《默》《鲜花》《百年孤寂》等），但 `(bv, part)` 组合均不重复。
- 曲库仍保持 YAML 原生格式，`python` 直接解析即可校验；新增条目均通过 `yaml.safe_load` 与 `(id, bv, part)` 一致性检查。
