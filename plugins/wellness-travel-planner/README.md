# 康养旅居规划师（Wellness Travel Planner）

按气候、健康、预算与医疗需求，客观匹配全国暖冬与避暑旅居城镇的康养顾问。

## 类型

Agent 型（单个 AI 专家）

## 功能

- **双季节覆盖**：内置两个 Skill——`warm-winter-stay`（暖冬避寒，36 城镇）与 `summer-getaway`（夏季避暑，18 城镇），按需求自动路由。
- **五维匹配**：同行人（老人/慢病）、居住时长、气候偏好、预算、医疗交通，一轮问完再按硬门槛→气候主诉→生活偏好→预算四层筛选。
- **客观避雷**：横向对比全国候选，如实说明潮湿、高反、紫外线、暑期涨价、配套弱等缺点；冲突需求明说取舍，不推销楼盘。
- **数据驱动**：气温、湿度、海拔、医院、租金均来自各 Skill 的 `references/cities.md`（2026-12 采集），价格标注采集时间与「仅供参考」。

## 使用示例

- 我爸妈冬天想去南方住几个月，怕潮湿，有风湿，要离三甲医院近，预算中等，帮我推荐合适的地方。
- 夏天想找个凉快地方住两个月，预算有限，又怕高原反应，有哪些低海拔又凉爽的城镇？
- 对比几个暖冬旅居城市，把各自的缺点也如实告诉我，不要只说好的。

## 头像

头像已自动生成在 `avatars/expert.png`（温和专业顾问风格）。如需替换为自定义头像，要求：
- 格式：PNG（推荐）或 JPG
- 尺寸：512×512 px
- 大小：单张不超过 500KB

## 安装

将专家包目录放到专家目录下：

```
C:\Users\Administrator\.workbuddy\plugins\marketplaces\my-experts\plugins/wellness-travel-planner/
```

然后运行注册命令使其可见：

```bash
python3 scripts/register_expert.py <expert-dir>
```

## 打包分享

```bash
python3 scripts/package_expert.py <expert-dir>
```
