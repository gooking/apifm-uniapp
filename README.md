<div align="center">

<h1>🚀 apifm-uniapp</h1>

<p><b>api工厂 · uni-app 官方 SDK</b></p>
<p>开放的 SaaS 开发平台 —— 你只管写前端，后台与接口全部现成。<br/>无需服务器 · 无需写接口 · 无需开发后台 · 开箱即用</p>

<p>
  <a href="https://www.npmjs.com/package/apifm-uniapp"><img src="https://img.shields.io/npm/v/apifm-uniapp?style=for-the-badge&logo=npm&color=cb3837" alt="npm version"/></a>
  <a href="https://www.npmjs.com/package/apifm-uniapp"><img src="https://img.shields.io/npm/dm/apifm-uniapp?style=for-the-badge&logo=npm&color=blue" alt="downloads"/></a>
  <img src="https://img.shields.io/badge/uni--app-Vue2%20%7C%20Vue3-42b883?style=for-the-badge&logo=vuedotjs" alt="uni-app"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="license"/>
</p>

<p>
  <a href="https://www.it120.cc/"><b>🌐 官方网站</b></a> ·
  <a href="https://www.it120.cc/help/uq920k.html"><b>📦 开源项目大全</b></a> ·
  <a href="https://www.it120.cc/">📚 SDK 文档</a> ·
  <a href="https://www.it120.cc/">🛠 在线调试</a> ·
  <a href="https://www.it120.cc/">🤖 AI 一键开发</a>
</p>

</div>

---

## ✨ 为什么选择 api工厂

api工厂提供现成的 SaaS 管理后台，并开放**全部前台、后台接口**与多端 SDK。小程序、App、H5、网站共用一套数据。

| 维度 | 传统 SaaS 产品 | api工厂 |
| --- | --- | --- |
| 产品形态 | 完整封装的系统，只能在既定功能内操作 | 灵活的开发平台，可二次开发与深度定制 |
| 自由度 | 受限于固定界面与功能模块 | 通过 SDK 快速集成功能，界面与交互完全自定义 |
| 目标用户 | 普通用户、企业管理者 | 开发者与技术团队 |
| 接口开放度 | 通常仅开放有限接口 | 开放全部前后台接口，可自建后台或集成进 ERP 等现有系统 |

### 🌍 全端覆盖

`微信小程序` `支付宝小程序` `抖音小程序` `QQ 小程序` `H5 / Web` `uni-app` `Flutter` `Android / iOS` `鸿蒙 HarmonyOS`

---

## ⚡ 快速开始

### 第 0 步：获取专属域名与商户 ID

1. 登录 [管理后台](https://www.it120.cc/)
2. 左侧菜单进入 **工厂设置 → 商户信息**
3. 复制 **商户ID** 与 **专属域名**（`subDomain`）

> 专属域名默认是 32 位，可自行改成更短、好记的域名；修改后代码中需同步替换。

### 第 1 步：安装 SDK

```bash
npm install apifm-uniapp
```

### 第 2 步：在 `main.js` 中全局初始化

```javascript
import WXAPI from 'apifm-uniapp'

WXAPI.init('你的subDomain')
WXAPI.setMerchantId(你的商户ID)
Vue.prototype.$wxapi = WXAPI
```

### 第 3 步：调用接口

**方式一：无需引入，直接通过 `this.$wxapi` 调用**

```javascript
const res = await this.$wxapi.banners()
if (res.code == 0) {
  this.banners = res.data
}
```

**方式二：按需引入**（已全局初始化，无需再次 `init`）

```javascript
const WXAPI = require('apifm-uniapp')
const res = await WXAPI.banners()
```

### 第 4 步：后台维护，实时生效

在后台修改商品、Banner、内容，应用端立即同步，发布无需改代码。

> 接口返回结构统一为 `{ code, data, msg }`，`code == 0` 表示成功。

---

## 🧩 其他平台 SDK

| 平台 | 安装 | 初始化 |
| --- | --- | --- |
| 微信小程序 | `npm install apifm-wxapi` | `const WXAPI = require('apifm-wxapi')`，在 `app.js` 执行 `init` 与 `setMerchantId`，并在开发者工具中「构建 npm」 |
| Vue / H5 | `npm install apifm-webapi` | `import WEBAPI from 'apifm-webapi'`，在 `main.js` 初始化并挂载 `Vue.prototype.$wxapi` |
| 抖音小程序 | `npm install apifm-ttapi` | `const WXAPI = require('apifm-ttapi')`，基础库 ≥ 2.12.0，开发者工具 ≥ 3.1.1 |
| Flutter | `pubspec.yaml` 添加 `apifm: ^0.0.5` 后 `flutter pub get` | `import 'package:apifm/apifm.dart' as WXAPI;` |
| uni-app | `npm install apifm-uniapp` | 见上文 |
| 纯 HTML | 无需 npm、无需打包 | 引入 `<script src="https://www.apifm.com/apifm.min.js"></script>`，使用全局 `APIFM` |

<details>
<summary><b>纯 HTML 示例</b></summary>

```html
<script src="https://www.apifm.com/apifm.min.js"></script>
<script>
  APIFM.init('你的subDomain')
  APIFM.setMerchantId(你的商户ID)
  APIFM.banners().then(res => {
    if (res.code == 0) console.log(res.data)
    else console.error(res.msg)
  })
</script>
```

常见问题：出现 `APIFM is not defined` 说明 script 路径不对或代码写在了引入之前；请勿用 `file://` 直接打开页面；跨域报错请在后台确认域名访问设置。

</details>

<details>
<summary><b>微信小程序 / Flutter 示例</b></summary>

```javascript
// 微信小程序 app.js
const WXAPI = require('apifm-wxapi')
WXAPI.init('你的subDomain')
WXAPI.setMerchantId(你的商户ID)

const res = await WXAPI.banners()
if (res.code == 0) {
  this.setData({ banners: res.data })
}
```

```dart
// Flutter
import 'package:apifm/apifm.dart' as WXAPI;

WXAPI.init('你的subDomain');
WXAPI.setMerchantId(你的商户ID);
final res = await WXAPI.banners();
```

</details>

---

## 🤖 AI 一键开发（MCP）

在 AI 开发工具中添加以下 MCP 配置，AI 会自动检索 SDK 方法并生成调用代码。你只需要说出需求，例如「开发一个 3 级商品分类页面」。支持 Cursor、Claude、Trae、Qoder、Windsurf、Codex、Kiro、Copilot。

```json
{
  "mcpServers": {
    "api工厂": {
      "type": "http",
      "url": "https://common.apifm.com/你的subDomain/mcp/endpoint",
      "autoRecall": true
    }
  }
}
```

---

## 📦 开源项目大全

以下项目后端全部由 [api工厂](https://www.it120.cc/) 驱动，**无需自建服务器，克隆代码即可运行**。完整清单见 [开源项目大全](https://www.it120.cc/help/uq920k.html)。

### 🧭 快速选型

| 你的需求 | 推荐项目 |
| --- | --- |
| 照片浏览 / 交易（AI 人脸识别找照片） | 光影集市 |
| 盲盒交友社交小程序 | 盲盒交友（uni-app） |
| 生成 SEO 友好的纯静态官网 | 静筑 Apistatic（CLI 工具） |
| 微信小程序商城 | wechat-app-mall、天使童装、fire-shop-lite |
| 餐饮扫码点餐 | bee、面馆风格点餐 |
| 跨端商城（一套代码多端发布） | 天使童装 uni-app 版、简约商城 |
| Flutter 原生 App | apifm-flutter-demo、仿瑞幸咖啡、FireShop |
| H5 商城 | vueMinishop、v-shop |
| 企业官网 / 个人展示 | qiyeweizan、WX、moments |
| 行业场景（健身 / 棋牌室 / 酒店 / 烘焙 / 回收 / 饭卡） | 见下方行业场景 |

### 🔥 最新重点项目

| 项目 | 简介 | 地址 |
| --- | --- | --- |
| **光影集市** | 摄影师上传作品，用户通过浏览或 **AI 人脸识别**找到自己的照片，加入购物车后用余额支付，购买后下载原图 | [GitHub](https://github.com/gooking/photo-trading) · [码云](https://gitee.com/javazj/photo-trading) · [GitCode](https://gitcode.com/gooking2/photo-trading) |
| **盲盒交友**（uni-app） | 盲盒玩法结合匿名社交，用户消耗解锁次数随机解锁，双向匿名交友 | [GitHub](https://github.com/gooking/blindBoxDating) · [码云](https://gitee.com/javazj/blindBoxDating) · [GitCode](https://gitcode.com/gooking2/blindBoxDating) |
| **静筑 Apistatic** | CLI 工具，对接开放 API 一键生成纯静态 HTML 站点，可部署到 GitHub Pages、OSS、CDN，天然 SEO 友好；支持全量/增量构建、自定义 Nunjucks 主题、文章图片本地化 | [GitHub](https://github.com/gooking/apistatic) · [码云](https://gitee.com/javazj/apistatic) · [GitCode](https://gitcode.com/gooking2/apistatic) |

### 💬 微信小程序

**商城类**

| 项目 | 地址 |
| --- | --- |
| wechat-app-mall（微信商城小程序） | [GitHub](https://github.com/EastWorld/wechat-app-mall) · [码云](https://gitee.com/javazj/wechat-app-mall) · [GitCode](https://gitcode.com/gooking2/wechat-app-mall) |
| TianguoguoXiaopu（天使童装商城） | [原版](https://github.com/walcer/TianguoguoXiaopu) · [升级改进版](https://github.com/gooking/TianguoguoXiaopu) |
| fire-shop-lite（轻量商城） | [GitHub](https://github.com/thundersword/fire-shop-lite) |
| orange-housekeeper-applet（橙子管家） | [码云](https://gitee.com/lanyanys/orange-housekeeper-applet) |

**餐饮点餐类**

| 项目 | 地址 |
| --- | --- |
| bee（扫码点餐） | [GitHub](https://github.com/woniudiancang/bee) · [码云](https://gitee.com/woniudiancang/bee) · [GitCode](https://gitcode.com/gooking2/bee) |
| 面馆风格点餐小程序 | [码云](https://gitee.com/javazj/noodle_shop_procedures) |
| 点餐 Demo 演示 | [GitHub](https://github.com/EastWorld/wechat-app-order) |

**名片分享**

| 项目 | 地址 |
| --- | --- |
| visitingCard（名片分享小程序） | [GitHub](https://github.com/gooking/visitingCard) · [码云](https://gitee.com/javazj/visitingCard) · [GitCode](https://gitcode.com/gooking2/visitingCard) |

**企业 / 个人展示**

| 项目 | 地址 |
| --- | --- |
| WX | [GitHub](https://github.com/wangwenzhiwwz/WX) |
| qiyeweizan（企业微站） | [GitHub](https://github.com/gooking/qiyeweizan) · [码云](https://gitee.com/javazj/qiyeweizan) |
| moments | [GitHub](https://github.com/gooking/moments) · [码云](https://gitee.com/javazj/moments) |

**行业场景**

| 项目 | 地址 |
| --- | --- |
| 健身房小程序（Fitness_wxApp） | [GitHub](https://github.com/Mocha-L/Fitness_wxApp) |
| 无人棋牌室 | [GitHub](https://github.com/gooking/wurenqipai) · [码云](https://gitee.com/javazj/wurenqipai) |
| 酒店客房服务小程序 | [GitHub](https://github.com/gooking/hotelRoomService) · [码云](https://gitee.com/javazj/hotelRoomService) |
| 面包店风格小程序 | [GitHub](https://github.com/gooking/bread) · [码云](https://gitee.com/javazj/bread) |

### 📱 uni-app 跨端项目

| 项目 | 地址 |
| --- | --- |
| 天使童装 uni-app 版（uni-app-mall） | [GitHub](https://github.com/gooking/uni-app-mall) · [码云](https://gitee.com/javazj/uni-app-mall) |
| 简约商城（uni-app--mini-mall） | [GitHub](https://github.com/gooking/uni-app--mini-mall) · [码云](https://gitee.com/javazj/uni-app--mini-mall) |
| 仿海底捞订座排队（dingzuopaidui） | [GitHub](https://github.com/gooking/dingzuopaidui) · [码云](https://gitee.com/javazj/dingzuopaidui) |
| 旧物回收 / 废品回收（recycle） | [GitHub](https://github.com/gooking/recycle) · [码云](https://gitee.com/javazj/recycle) |
| 会员卡（饭卡）储值消费系统（mealcard） | [GitHub](https://github.com/gooking/mealcard) · [码云](https://gitee.com/javazj/mealcard) · [GitCode](https://gitcode.com/gooking2/mealcard) |
| 盲盒交友 | 见上方「最新重点项目」 |

### 🌐 H5 项目

| 项目 | 地址 |
| --- | --- |
| vueMinishop（Vue H5 商城） | [GitHub](https://github.com/gooking/vueMinishop) · [码云](https://gitee.com/javazj/vueMinishop) |
| v-shop（Vue 商城） | [GitHub](https://github.com/JoeshuTT/v-shop) · [码云](https://gitee.com/joeshu/v-shop) |

### 🐦 Flutter App 项目

| 项目 | 地址 |
| --- | --- |
| apifm-flutter-demo（Flutter 示例） | [GitHub](https://github.com/gooking/apifm-flutter-demo) |
| 仿瑞幸咖啡 App（flutter_luckin_coffee） | [GitHub](https://github.com/meetqy/flutter_luckin_coffee) · [码云](https://gitee.com/meetqy/flutter_luckin_coffee) |
| FireShop（Flutter 商城） | [GitHub](https://github.com/z251257144/FireShop) |

### 🎵 其他平台小程序

| 项目 | 地址 |
| --- | --- |
| tt-app-mall（头条 / 抖音小程序商城） | [GitHub](https://github.com/EastWorld/tt-app-mall) |
| xhs-qiyeweizan（小红书小程序企业微站） | [GitHub](https://github.com/gooking/xhs-qiyeweizan) · [码云](https://gitee.com/javazj/xhs-qiyeweizan) |

> 📢 **投稿邀请**：如果你的开源前端项目接口使用 api工厂，欢迎联系我们，收录进清单。

---

## 💬 交流与支持

<div align="center">

<table>
  <tr>
    <td align="center">
      <img src="https://cdn.nlark.com/yuque/0/2021/png/572726/1638925657534-e0374638-ae10-42cd-b35c-4dba633728b1.png" width="220" alt="企业微信交流群"/><br/>
      <b>加入企业微信交流群</b>
    </td>
    <td align="center">
      <img src="https://cdn.nlark.com/yuque/0/2026/png/572726/1768359743269-63d05d92-d809-4b18-8465-6fa0dbc438f4.png" width="220" alt="添加微信好友"/><br/>
      <b>添加微信好友</b>
    </td>
  </tr>
</table>

</div>

---

## 🌐 前往官网

<div align="center">

### 现在就开始，用前端的方式交付完整应用

免费会员可直接体验，登录后台即可获得专属域名。

**👉 [https://www.it120.cc/](https://www.it120.cc/) 👈**

</div>

---

<div align="center">

[MIT](https://opensource.org/licenses/MIT) © [gooking](https://www.it120.cc/) · Powered by **api工厂**

</div>
