<!-- ==================== VERSION-MANIFEST ====================
仓库内版本清单一行一个：包名=版本
qinpei=1.12.2
qinpei-profile=1.4.1
qinpei-wechat-trust=2.6.1
qinpei-community-ops-trust=3.5.1
qinpei-salon-ops-trust=2.3.1
qinpei-storytelling=2.3.1
qinpei-ip-diagnosis=5.0.2
qinpei-business-check=3.1.1
qinpei-video-trust=1.0.2
qinpei-1v1-sales=1.2.1
qinpei-sixstep-check=1.0.4
==================== VERSION-MANIFEST END ==================== -->

# QP 技能清单

> 学员安装和线上版本以 SkillHub 为准；GitHub 是公开源码与同名 zip 镜像。每次发布必须同时核对源码、zip 和本表。

| 技能名 | QP 展示名 | 版本 | 分发 |
|:---|:---|:---:|:---|
| qinpei | QP展业管家 | 1.12.2 | SkillHub |
| qinpei-profile | QP画像银行 | 1.4.1 | SkillHub |
| qinpei-wechat-trust | QP朋友圈信任经营 | 2.6.1 | SkillHub |
| qinpei-community-ops-trust | QP社群运营提效 | 3.5.1 | SkillHub |
| qinpei-salon-ops-trust | QP线下沙龙信任经营 | 2.3.1 | SkillHub |
| qinpei-storytelling | QP故事力提效 | 2.3.1 | SkillHub |
| qinpei-ip-diagnosis | QP差异化业务定位 | 5.0.2 | SkillHub |
| qinpei-video-trust | QP口播视频AI搭子 | 1.0.2 | SkillHub |
| qinpei-1v1-sales | QP一对一顾问成交 | 1.2.1 | SkillHub |
| qinpei-sixstep-check | QP新展业链路诊断 | 1.0.4 | SkillHub |
| qinpei-business-check | 历史展业诊断 | 3.1.1 | 仅历史 zip |

## 2026-12-14 安全修复口径

- 学员资料统一写入 `~/.workbuddy/qinpei-data/`，不再写入技能安装目录。
- 旧位置只读兼容；迁移须授权，先备份、再复制、回读，原文件保留。
- 覆盖升级使用 `--force` 前必须完成资料门禁；严禁删除目录。
- 学员主通路为「搜索 QP展业 → 安装 QP展业管家 → 输入 qp」。
- 10 个 SkillHub 包补齐 `slug` 与 `displayName`，内部 slug 和 zip 文件名不变。
- 历史展业诊断未上架 SkillHub，不得写成 SkillHub 指令。
- 发行包不含真实学员数据；新版朋友圈包不再混入未纳入源码的旧安装指南 PDF。
