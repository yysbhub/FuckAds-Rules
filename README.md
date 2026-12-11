# FuckAds-Rules

[FuckAds](https://github.com/yysbhub/FuckAds) 通用声明式去广告 LSPosed 引擎的**公开规则库**（仅包含纯数据 `.json5` 规则包与索引 `index.json`，不包含任何可执行代码）。

当前共收录 **18** 款应用，合计 **328** 条声明式规则（**Schema v2** 需 `FuckAds v1.1.0+` / `minEngine >= 2`，**Schema v3** 需 `FuckAds v1.2.0+` / `minEngine >= 3`）。

## 在 FuckAds 中一键导入

1. 打开 **FuckAds** 主界面，点击 **「远端规则库」**。
2. 仓库地址默认指向本仓库：
   - **GitHub 直连**：`https://raw.githubusercontent.com/yysbhub/FuckAds-Rules/main/index.json`
   - **jsDelivr 加速**：`https://cdn.jsdelivr.net/gh/yysbhub/FuckAds-Rules@main/index.json`
   - **仓库简写**：直接填入 `yysbhub/FuckAds-Rules` 即可自动解析，并可在弹窗内一键切换直连 / jsDelivr / gh-proxy。
3. 勾选需要的规则包（自动识别 `新规则` / `可更新` / `已最新`），点击 **「导入选中」** 批量同步。
4. 在 LSPosed Manager 中为对应目标应用勾选 `FuckAds` 作用域，强行停止并重启目标应用即可生效。

## 已收录规则包清单

| 目标应用 | 包名 | Schema | 适配 versionCode | 规则数 | 规则文件 | 覆盖范围与保护说明 |
| :--- | :--- | :---: | :--- | :---: | :--- | :--- |
| 红魔时钟 (AlarmFix) | `zte.com.cn.alarmclock` | v1 | 任意版本 | 1 | [alarmfix_zte.com.cn.alarmclock.json5](rules/alarmfix_zte.com.cn.alarmclock.json5) | 迁移自 AlarmFix 2.0：修复红魔系统时钟 AlarmReceiver#isZdmForeground 空列表崩溃（全进程生效） |
| 高德地图 | `com.autonavi.minimap` | v1 | `170000` | 12 | [amap_com.autonavi.minimap.json5](rules/amap_com.autonavi.minimap.json5) | 冷启开屏/动态启动遮罩、实时开屏预请求、首页运营云控弹窗与 Banner 广告拦截 |
| 百度网盘 | `com.baidu.netdisk` 等 3 变体 | **v2** | 多版本 | 40 | [baidu_netdisk_com.baidu.netdisk.json5](rules/baidu_netdisk_com.baidu.netdisk.json5) | [Schema v2] 国内/三星/国际 3 变体多包名扇出：开屏与热启、广告下载服务、when 营销/好评/推送弹窗守卫、搜索净化与路径重定向、底栏红点/非核心 Tab/续费按钮清理（参考 PureDuPan） |
| 酷安 | `com.coolapk.market` | v1 | `2609291` | 24 | [coolapk_com.coolapk.market.json5](rules/coolapk_com.coolapk.market.json5) | 冷/热启开屏、全信息流/帖子评论区优惠券条幅/评论卡片广告（纯 exact + attach，适配易盾） |
| 嘀嗒出行 | `com.didapinche.booking` | v1 | `2026110401` | 14 | [dida_com.didapinche.booking.json5](rules/dida_com.didapinche.booking.json5) | 冷/热启开屏、首页营销弹窗与穿山甲/优量汇等聚合广告拦截 |
| 滴滴出行 | `com.sdu.didi.psnger` | v1 | `1206091804` | 7 | [didi_com.sdu.didi.psnger.json5](rules/didi_com.sdu.didi.psnger.json5) | 冷/热启开屏缓存快速退出、首页运营横幅与 AdPopUtil 营销弹窗拦截（保护司乘 IM 与行程悬浮窗） |
| 番茄小说 | `com.dragon.read.oversea.gp` | v1 | `70732` | 37 | [fanqie_com.dragon.read.oversea.gp.json5](rules/fanqie_com.dragon.read.oversea.gp.json5) | 开屏、阅读器底栏/插页/章末原生广告与信息流广告拦截（保留用户主动激励视频） |
| 京东 | `com.jingdong.app.mall` | v1 | `102160` | 8 | [jd_com.jingdong.app.mall.json5](rules/jd_com.jingdong.app.mall.json5) | 冷/热启开屏、首页浮层活动图标、XView/XView2 自动营销弹窗与推荐信息流付费广告数据源过滤 |
| 肯德基 | `com.yek.android.kfc.activitys` | v1 | `63800` | 24 | [kfc_com.yek.android.kfc.activitys.json5](rules/kfc_com.yek.android.kfc.activitys.json5) | 冷启/首页续播开屏秒过、新版首页 Overlay 营销弹屏 (AI/NFC/附近门店，保留隐私与关怀模式)、HomePopupad/PopupadModule 全系插屏、百胜会营销悬浮球与极光推广弹窗（纯 exact + activity + attach，适配网易易盾；含 1 条可选非强制升级弹窗屏蔽） |
| 米家 | `com.xiaomi.smarthome` | v1 | `11010706` | 21 | [mijia_com.xiaomi.smarthome.json5](rules/mijia_com.xiaomi.smarthome.json5) | 冷/热启开屏、首页与多进程插件页运营 Banner/弹窗拦截 |
| 米游社 | `com.mihoyo.hyperion` | **v3** | `2102001` | 19 | [miyoushe_com.mihoyo.hyperion.json5](rules/miyoushe_com.mihoyo.hyperion.json5) | [Schema v3] 开屏广告与后台拉取屏蔽、青少年模式提醒弹窗、首页全屏运营弹窗、推送通知引导弹窗、发帖/底栏/评论气泡与论坛/搜索广告横幅过滤；含 6 条可选（默认关闭）消息红点/角标、底栏加号移除及等宽修复、消息页右上角扫帚直点清未读（设置图标左移）与屏蔽更新弹窗规则 |
| 应用中心 (红魔/努比亚) | `cn.nubia.neostore` | **v2** | `20020` | 26 | [neostore_cn.nubia.neostore.json5](rules/neostore_cn.nubia.neostore.json5) | [Schema v2] 全局广告/洗量总开关、开屏秒过、五类插屏弹窗、首页悬浮挂件、搜索/轮播原生广告零超时、SSP/聚合 SDK 初始化及下载页推荐屏蔽；含 5 条可选屏蔽自身更新弹窗与静默自更新规则 |
| 手机性能排行 | `com.nasoft.socmark` | v1 | `232` | 2 | [socmark_com.nasoft.socmark.json5](rules/socmark_com.nasoft.socmark.json5) | 8 个排行/对比/搜索页内淘宝/京东商品条幅广告拦截（保留数码好物页与正常更新） |
| SteamPY | `com.steampy.app` | v1 | `138` | 4 | [steampy_com.steampy.app.json5](rules/steampy_com.steampy.app.json5) | 冷/热启开屏、SplashCardManager 浮层与第三方聚合广告拦截（attach 模式） |
| 天津地铁 | `com.bwton.tjmetro` | v1 | `30019000` | 5 | [tjmetro_com.bwton.tjmetro.json5](rules/tjmetro_com.bwton.tjmetro.json5) | 冷/热启开屏、首页营销弹窗与聚合广告 SDK 拦截（attach 模式） |
| 中国联通 | `com.sinovatech.unicom.ui` | v1 | `186` | 29 | [unicom_com.sinovatech.unicom.ui.json5](rules/unicom_com.sinovatech.unicom.ui.json5) | 冷/热启开屏 (WelcomeClient/AdvertiseActivty)、全 Tab 福利与 WebView 营销弹窗、首页/活动浮窗、好评与满意度弹窗及穿山甲/优量汇/自有被动广告拦截（纯 exact + activity + attach，适配梆梆企业版，完整保留激励视频） |
| 闲鱼 | `com.taobao.idlefish` | **v2** | `502` | 20 | [xianyu_com.taobao.idlefish.json5](rules/xianyu_com.taobao.idlefish.json5) | [Schema v2] 冷/热启开屏及聚合渠道、福利弹窗、CloudAd 横幅、PopLayer 浮层与首页/同城/关注/鱼塘嵌套 JSON DinamicX 信息流广告数据源过滤（保护闲鱼币激励视频） |
| 知乎 | `com.zhihu.android` | **v2** | `41608` | 35 | [zhihu_com.zhihu.android.json5](rules/zhihu_com.zhihu.android.json5) | [Schema v2] 开屏、全量分页信息流/回答/评论广告过滤 (listField)、热榜头图与热点浮条、领现金/消费任务/金币倒计时/红包与奖励中心入口屏蔽、我的页会员卡与底栏红点/非核心 Tab 精简（知乎 11.16.0 DEX 核验） |

## 索引格式说明 (`index.json`)

```json
{
  "schema": 1,
  "repo": "yysbhub/FuckAds-Rules",
  "updatedAt": "2026-11-27",
  "packs": [
    {
      "package": "com.example.app",
      "packages": ["com.example.app", "com.example.intl"],
      "name": "示例应用",
      "file": "rules/example_com.example.app.json5",
      "versionCodes": [100],
      "ruleCount": 5,
      "sha256": "<LF UTF-8 SHA-256>",
      "updatedAt": "2026-11-27",
      "description": "简要说明"
    }
  ]
}
```
