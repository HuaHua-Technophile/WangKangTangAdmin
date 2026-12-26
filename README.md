<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTangAdmin@main/docs/showcase/banner.jpg" width="960" alt="旺康堂后台管理端封面，桌面放着门店资料索引卡和夹板">
</p>

<h1 align="center"><a name="旺康堂后台管理端"></a><a name="-旺康堂后台管理端"></a><a name="-旺康堂管理端"></a>🏬 旺康堂管理端</h1>

<div align="center">
  <a href="#guide-4"><img alt="Vue 3" src="https://img.shields.io/badge/Vue%203-6252ac?style=flat-square"></a>
  <a href="#guide-5"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-087c90?style=flat-square"></a>
  <a href="#guide-1"><img alt="门店库存" src="https://img.shields.io/badge/%E9%97%A8%E5%BA%97%E5%BA%93%E5%AD%98-7250bd?style=flat-square"></a>
</div>

<div align="center">

**选定门店，再核对同一件商品的各个规格。** 旺康堂的管理前端覆盖商品、门店及小程序的公告和资质配置，使用 Vue 3、TypeScript、Vite 和 Element Plus。

</div>

<div align="center">

[📦 查库存](#走一遍门店库存) · [🧪 对照门店](#用两家测试门店核对库存)<br>[项目页](https://huahua-technophile.github.io/WangKangTangAdmin/) · [🧰 运行](#在本机运行) · [小程序](https://github.com/HuaHua-Technophile/WangKangTang)

</div>

<div align="center">

*封面为生成插图。*

</div>

<a name="走一遍门店库存"></a>

<a name="guide-1"></a>

## 📦 走一遍门店库存

<div align="center">

[![旺康堂管理端门店库存检查图，从商品打开库存，选择目标门店并核对 SKU，保存后重新查询两家门店](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTangAdmin@main/docs/showcase/inventory-flow.jpg)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTangAdmin@main/docs/showcase/inventory-flow.jpg)

</div>

<div align="center">

*按现有实现绘制的库存检查图，点开可看大图。*

</div>

1. 登录测试后台，在商品列表找到测试商品，点击所在行的「库存」。
2. 在右侧抽屉选择门店。页面按 SKU 读取该店的库存，表格同时显示规格、价格与件数。
3. 用测试数据核对选中门店和每个规格的数量后，再点「确认修改」。保存成功后，页面会重新请求该店库存。

切换门店时，如果接口没有返回某个 SKU，页面会保留这一行原先显示的值。如果结果与测试数据对不上，先核对目标门店的库存响应，再决定是否保存。

对应源码：[商品列表与库存抽屉](src/views/layout/product/product/index.vue) · [查询和更新库存](src/api/product/SKUStock.ts)。

<a name="用两家测试门店核对库存"></a>

## 🧪 用两家测试门店核对库存

<div align="center">

[![两家虚构门店的库存核对示意。门店 B 只返回小规格的 5 件，大规格会暂留门店 A 的 8 件。](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTangAdmin@main/docs/showcase/inventory-check.png)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTangAdmin@main/docs/showcase/inventory-check.png)

</div>

<div align="center">

*上图用虚构库存复现缺行时遇到的问题。门店 A 的两个规格是 12 和 8 件，门店 B 只返回 5 件。切换后仍显示的 8 件不能用来判断门店 B 的库存。*

</div>

准备门店 A、B 和同一款测试商品的两个规格。先在 A 核对这两个规格的数量，再切到 B，比较接口返回的 SKU 标识和库存列。只有两个规格都属于 B 时才做保存测试。改动一个规格后重新打开弹窗，分别核对两家门店的库存，确认另一家没有被改动。

| 观察到什么 | 去哪里核对 |
| --- | --- |
| 切到 B 仍看到 A 的某个数字 | [库存弹窗](src/views/layout/product/product/index.vue)只更新接口返回的行，先查 B 的响应有没有少一个 SKU |
| 保存成功后列表没变 | 重新进入库存弹窗，核对[库存查询和更新接口](src/api/product/SKUStock.ts)返回的门店与规格 |
| 页面根本没有库存入口 | 核对测试账号权限和登录时返回的菜单，再查当前商品是否有规格 |

<a name="仓库里有些什么"></a>

## 🗂️ 仓库里有些什么

- **商品目录和库存。** 商品页包含分类筛选、商品编辑和规格配置，可以按门店查看及调整库存。分类和规格各有独立配置页。
- **门店与小程序内容。** 管理端分别提供门店、公告、资质和广告配置页面。微信小程序源码在配套仓库中。
- **登录与菜单。** 登录后从接口加载动态路由；系统配置区有用户、角色和菜单页面。

订单列表、订单设置和退货相关页面目前是占位；独立的推荐商品和系统监控页面也仍是占位。这些页面可作为后续开发的入口。

<a name="在本机运行"></a>

<a name="guide-4"></a>

## 🧰 在本机运行

建议使用 Node.js 22 和 pnpm 9。在启动 Vite 之前，将本机 `.env.development.local` 里的 `VITE_APP_API_BASE_URL` 指向有权限的测试后端，准备测试账号。配置文件留在本机。登录、菜单和业务数据都由后端接口提供。

在仓库根目录安装依赖并启动 Vite：

```sh
pnpm install --frozen-lockfile
pnpm dev
```

在新的无痕窗口打开终端给出的地址，再用测试账号登录。应用会把登录状态保存在浏览器本地存储中，切换接口环境时请重新启动 Vite，并用新的会话，避免沿用之前的登录状态。

**登录后菜单为空怎么办？** 在浏览器的「网络」面板确认请求发往测试后端，再检查测试账号有没有对应菜单权限，以及接口是否返回了路由。可以先对照 [路由代码](src/router/router.ts)，再排查业务页。

`pnpm build` 会先运行 TypeScript 检查，再用 Vite 生成产物。已用 Node.js 22.23.2 和 pnpm 9.15.9 在隔离副本完成构建。需要打开构建产物时，请先核对构建所用的接口配置。默认构建使用生产模式，不会读取 `.env.development.local`，`pnpm preview` 也不会重新应用开发配置。

<a name="读源码从哪里开始"></a>

<a name="guide-5"></a>

## 🧩 读源码从哪里开始

| 路径 | 内容 |
| --- | --- |
| [商品页面](src/views/layout/product/product/index.vue) | 商品资料、规格和门店库存 |
| [门店页面](src/views/layout/store/index.vue) | 门店资料界面 |
| [小程序配置](src/views/layout/wxapp/) | 公告、资质和相关页面 |
| [路由](src/router/router.ts) | 登录跳转、动态路由及业务模块加载 |
| [接口模块](src/api/) | 登录、商品、门店与小程序内容请求 |
