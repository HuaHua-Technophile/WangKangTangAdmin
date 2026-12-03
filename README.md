# 旺康堂药店小程序后台 · WangKangTangAdmin

旺康堂药店微信小程序的后台管理前端。项目使用 Vue 3、TypeScript 和 Vite，包含登录、管理布局，以及商品、订单、门店和小程序配置等业务界面。

相关项目：[旺康堂小程序源码](https://github.com/HuaHua-Technophile/WangKangTang)。

## 本地开发

准备 Node.js 和 pnpm，在仓库根目录运行：

```sh
pnpm install
pnpm dev
```

开发地址以 Vite 在终端中的输出为准。业务页面依赖对应的后端服务，开发时使用有权访问的测试环境与测试账号。

```sh
pnpm build
pnpm preview
```

`pnpm build` 先进行 TypeScript 检查，再输出前端构建产物。`pnpm preview` 用于本地查看该构建结果。

## 源码导航

| 路径 | 内容 |
| --- | --- |
| [`src/views`](src/views/) | 登录页面、管理布局和业务界面 |
| [`src/router`](src/router/) | 前端路由 |
| [`src/api`](src/api/) | 接口调用 |
| [`src/components`](src/components/) | 共用组件 |
