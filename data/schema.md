# 城市政策数据字段说明

本项目的数据以 `data/cities.json` 为主表，`data/sources.json` 为来源表。页面通过 `sourceIds` 将城市记录和来源记录关联。

## cities.json

| 字段 | 含义 | 要求 |
| --- | --- | --- |
| `id` | 城市唯一标识 | 必填，英文小写加下划线 |
| `province` | 省级行政区 | 必填 |
| `name` | 城市或地区名称 | 必填 |
| `jurisdiction` | 归属地区 | 必填 |
| `region` | 区域分类 | 必填，东部/中部/西部/东北/北部 |
| `batch` | 试点批次 | 必填，原有试点/新增试点 |
| `mode` | 给付模式 | 必填，服务给付/混合给付/现金补贴/省域实践/标准政策卡 |
| `status` | 页面样式状态 | 必填，仅用于视觉标签 |
| `profileType` | 画像类型 | 必填，详细画像/简明画像/基础画像 |
| `modeExplain` | 给付模式解释 | 必填 |
| `serviceObject` | 服务对象 | 必填 |
| `attribute` | 制度属性 | 必填 |
| `scenarios` | 使用场景 | 必填，数组 |
| `benefit` | 待遇给付 | 详细画像必填 |
| `levels` | 护理等级/评估标准 | 详细画像建议必填 |
| `catalog` | 服务目录/服务项目 | 详细画像建议必填 |
| `institutions` | 定点机构/经办方式 | 可为空，空值表示待补 |
| `highlights` | 城市亮点标签 | 必填，数组 |
| `dataUpdatedAt` | 数据更新时间 | 必填，格式 `YYYY-MM-DD` |
| `sourceIds` | 来源 ID 列表 | 必填，对应 `sources.json` |
| `sourceStatus` | 来源状态说明 | 必填 |
| `needsOfficialReview` | 是否需要官方链接复核 | 必填，布尔值 |

## sources.json

| 字段 | 含义 |
| --- | --- |
| `id` | 来源唯一标识 |
| `title` | 来源名称 |
| `org` | 发布或整理机构 |
| `docNo` | 文号，没有可留空 |
| `url` | 来源链接，没有可留空 |
| `usage` | 在系统中的用途 |
| `status` | 来源核验状态 |
| `checkedAt` | 最近检查日期 |

## 补数据原则

- 能找到医保局、政府官网、财政局等官方文件时，优先使用官方链接。
- 找不到定点机构、目录或经办方式时，保留空值，并在页面显示“待补官方来源”。
- 不生成城市级百度搜索热度、成熟度指数、未核验支付比例。
- 每次补数据后更新 `dataUpdatedAt` 和 `sourceStatus`。
