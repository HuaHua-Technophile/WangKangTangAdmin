# 旺康堂后台管理端

![旺康堂后台项目封面，绿色台面上的索引卡、夹板与纸盒](docs/showcase/banner.jpg)

旺康堂微信小程序的管理前端。在后台可以维护商品分类、商品规格和门店资料，也可以整理小程序用到的公告与资质展示。本仓库用 Vue 3、TypeScript、Vite 和 Element Plus 编写。

[看项目介绍](https://huahua-technophile.github.io/WangKangTangAdmin/) · [看旺康堂小程序源码](https://github.com/HuaHua-Technophile/WangKangTang)

封面为生成插图，用来表现后台整理目录与库存的工作。

## 仓库里有些什么

- **商品目录和库存。** 商品页包含分类筛选、商品编辑和规格配置，可以按门店查看及调整库存。分类和规格各有独立配置页。
- **门店与小程序内容。** 管理端分别提供门店、公告、资质和广告配置页面。微信小程序源码在配套仓库中。
- **登录与菜单。** 登录后从接口加载动态路由；系统配置区有用户、角色和菜单页面。

订单列表、订单设置和退货相关页面目前是占位；独立的推荐商品和系统监控页面也仍是占位。这些页面可作为后续开发的入口。

## 在本机运行

建议使用 Node.js 22 和 pnpm 9。先准备有权使用的后端测试环境与测试账号，将本机的 `.env.development.local` 中的 `VITE_APP_API_BASE_URL` 指向测试接口，并把该文件留在本机。此仓库提供管理前端，登录、动态菜单和业务数据通过后端接口取得。

在仓库根目录安装依赖并启动 Vite：

```sh
pnpm install --frozen-lockfile
pnpm dev
```

本地访问地址以终端输出为准。有后端连通性时，可使用测试账号检查登录后的导航与业务页面。

`pnpm build` 会先运行 TypeScript 检查，再调用 Vite 生成产物。构建成功后可用 `pnpm preview` 本地查看。 已用 Node.js 22.23.2 和 pnpm 9.15.9 在隔离副本完成构建。

## 读源码从哪里开始

| 路径 | 内容 |
| --- | --- |
| [商品页面](src/views/layout/product/product/index.vue) | 商品资料、规格和门店库存 |
| [门店页面](src/views/layout/store/index.vue) | 门店资料界面 |
| [小程序配置](src/views/layout/wxapp/) | 公告、资质和相关页面 |
| [路由](src/router/router.ts) | 登录跳转、动态路由及业务模块加载 |
| [接口模块](src/api/) | 登录、商品、门店与小程序内容请求 |

