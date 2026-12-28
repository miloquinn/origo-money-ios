# 记元 · iOS

> **本仓库已搬到 [origo-money](https://github.com/miloquinn/origo-money)。** 服务端、网页和手机客户端现在都在那里维护，这里只读保留。
> 源码在 [ios-native](https://github.com/miloquinn/origo-money/tree/main/ios-native)，点星和提问题也请到新仓库。

用 iPhone 记一笔，回到电脑上对账。SwiftUI 原生客户端，支持 iOS 26 及以上，可连接官方服务或自己部署的记元服务器。

[部署服务端和网页](https://github.com/miloquinn/origo-money/blob/main/SelfHost.md) · [使用教程](https://github.com/miloquinn/origo-money/blob/main/docs/guide.md) · [Android 版](https://github.com/miloquinn/origo-money-android)

| 看本月结余 | 对话拆分草稿 | 待收款 |
| --- | --- | --- |
| ![iPhone 月度总览](docs/images/overview.png) | ![买新相机和卖旧机拆成两笔草稿](docs/images/chat.png) | ![保存后总览出现旧机待收款，收入保持不变](docs/images/due.png) |

以上是模拟器中的演示账本。买新相机后，支出增加 3,800 元。卖旧机的 1,500 元还没收到，先留在「待收款」，到账那天点开原笔确认。

## 第一次使用

1. **选择站点。** 官方服务用元知账号登录。已有自建站的话，登录页底部点「更换 → 自建」，填 HTTPS 根地址，例如 `https://money.example.org`，点「使用这个服务器」，用本地账号登录。
2. **记账。** 点「＋」手动填写，或去「对话」说一句「昨天午饭 28 元」。检查分类、金额和日期，再保存。个人和公司账本可以在总览切换。
3. **用快捷指令。** 打开「设置 → 快捷指令」。快捷指令只写入个人账本。自建站使用本实例提供的地址、专用码和本机编号。按[配置步骤](https://github.com/miloquinn/origo-money/blob/main/docs/account.md)创建指令后，可在付款成功页轻点背面触发。
4. **对账。** 从「设置 → 导入账单」选择 CSV 或单工作表 XLSX，先看预览。回到[明细](docs/images/ledger.png)搜索某笔流水，在[年账单](docs/images/year.png)看逐月趋势。

切换站点前保存草稿，到「设置」退出登录。账号、设备标识和模型配置按站点隔离，换站不会搬走流水。请勿将元知密码或官方快捷指令专用码填入自建站。

## 识图、AI 与 MCP

点「对话」顶部的模型名。手机识图使用 Vision 提取文字，再将问题、识别文字和近期对话发给当前记元服务。官方站的元知账号初次使用时默认选中元知 AI，已有的模型选择会保留。自建站要使用模型时，请选「自定义」，填兼容的 HTTPS API 根地址、模型名和自己的 Key。凭据保存在钥匙串，手机直连模型，发送内容可能包括所选图片。

换模型前先清空对话并移除待发图片。[查看模型设置与数据去向](https://github.com/miloquinn/origo-money/blob/main/docs/connect.md)。要让智能体查询流水，在「设置 → MCP 接入」按账本和月份创建[只读授权](https://github.com/miloquinn/origo-money/blob/main/AgentAPI.md)。

## 从源码运行

使用支持 iOS 26 SDK 的 Xcode。先按[本机开发指南](https://github.com/miloquinn/origo-money/blob/main/docs/development.md)启动临时演示服务，在网页建立测试账号。打开 `Money.xcodeproj`，选择 Money 和 iPhone 模拟器，运行 Debug。也可以先在仓库根目录检查编译。

```sh
xcodebuild -project Money.xcodeproj -scheme Money -configuration Debug -destination 'generic/platform=iOS Simulator' build
```

Debug 默认连接 `http://127.0.0.1:4297/api`。如需接开发机上的隔离 Docker 实例，可在 Scheme 的 Run 启动参数中指定 `-moneyAPI http://127.0.0.1:4296/api`。仅使用测试账号和合成数据。

Release 默认连接官方站。自行签名需设置自己的团队和 Bundle ID。仓库不含已签名的官方付款模板，缺少模板时按应用内步骤手动创建指令。

## 维护入口

[API.swift](Sources/API.swift) 处理会话与安装标识，[Store.swift](Sources/Store.swift) 管理切站状态，[Integration.swift](Sources/Integration.swift) 负责识图与模型请求，[AutomationView.swift](Sources/AutomationView.swift) 管理快捷指令和 MCP。工程文件已入库，调整结构时先改 [project.yml](project.yml)，再运行 `xcodegen generate`。

截图使用合成数据。代码和品牌素材的分发授权待确认。
