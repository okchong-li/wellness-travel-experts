# 康养旅居专家市场（wellness-travel-experts）

一个 WorkBuddy 专家**市场源**仓库，收录专家「康养旅居规划师」。把它添加到 WorkBuddy 后，可在「专家」市场里搜索到该专家并一键安装，后续更新仓库即可同步。

## 收录内容

**康养旅居规划师**（`wellness-travel-planner`）：按气候耐受、健康状况、居住时长、预算与医疗交通需求，客观匹配全国暖冬避寒与夏季避暑旅居城镇。四个协作技能：

1. `travel-demand-intake` — 旅居客户提问采集（分轮问清需求）
2. `warm-winter-stay` — 暖冬目的地匹配（36 城镇）
3. `summer-getaway` — 夏季避暑目的地匹配（29 城镇）
4. `travel-lead-handoff` — 线索承接与留资（A/B/C 分级 + 交接摘要）

## 使用者如何安装

### 方式一：添加市场源（推荐，可随更新同步）

1. 在 WorkBuddy 中打开对话，依次输入下面三条命令（完整仓库地址：https://github.com/okchong-li/wellness-travel-experts ）：

```
/plugin marketplace add okchong-li/wellness-travel-experts
/plugin install wellness-travel-planner@wellness-travel-experts
/reload-plugins
```

也支持 Git 主机 URL、远程 `marketplace.json` 的 HTTP(S) 地址、本地路径。市场名来自 `.codebuddy-plugin/marketplace.json` 的 `name`（`wellness-travel-experts`），不是仓库名。

2. 打开左侧「专家」面板，在市场中搜索「康养旅居规划师」；若已用上面的命令安装，可跳过这一步。
3. 点击安装或 `/reload-plugins` 后，新开会话即可使用。

### 方式二：下载专家包手动安装

下载 `plugins/wellness-travel-planner` 目录，打包成 zip 后按普通专家包安装：解压到 `~/.workbuddy/plugins/marketplaces/my-experts/plugins/`，重启 WorkBuddy。

## 仓库维护者：如何更新专家

1. 修改 `plugins/wellness-travel-planner/` 下的内容（plugin.json、Agent MD、skills 等）。
2. 若新增/删除专家，同步更新 `.codebuddy-plugin/marketplace.json` 的 `plugins` 列表，并递增版本号；`owner` 已填为仓库所有者 okchong-li，无需再改。
3. 提交推送。使用者在该市场源上刷新即可看到更新。

## 目录结构

```
.
├── .codebuddy-plugin/
│   └── marketplace.json        # 市场清单，声明收录哪些专家
├── plugins/
│   └── wellness-travel-planner/
│       ├── .codebuddy-plugin/plugin.json
│       ├── agents/wellness-travel-planner.md
│       ├── avatars/expert.png
│       ├── README.md
│       └── skills/            # 四个协作技能
└── README.md
```

## 注意事项

- 专家数据（城镇表）采集于 2026-12，价格标注「仅供参考」，会随时间变化。
- 第三方专家：使用前请阅读定义文件确认职责边界，输出仅供辅助决策，重要事项请人工复核。
- 专家不做买房投资建议、不承诺医疗效果、不替代医生意见。
