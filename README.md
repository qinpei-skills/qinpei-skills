# QP 展业技能集（qinpei-skills）

大健康分享经济（直销）的开源方法论技能集。技能是方法，不替代课程、带教、陪跑和批作业。

## 当前内容

**10 个 SkillHub 技能＋1 个历史 zip 包。** 内部 slug 保持不变，前台统一使用 QP 展示名。

| 技能 | 版本 | 作用 |
| --- | --- | --- |
| `qinpei` | 1.12.4 | QP展业管家：需求判断、安装检查与任务路由 |
| `qinpei-profile` | 1.4.1 | QP画像银行：授权保存、外置存储、导入导出 |
| `qinpei-wechat-trust` | 2.6.1 | QP朋友圈信任经营 |
| `qinpei-community-ops-trust` | 3.7.0 | QP社群运营提效：五种主群＋兴趣扩展、一级微课设计、办微课与个人事业说明；听课与未听课双入口 |
| `qinpei-salon-ops-trust` | 2.3.1 | QP线下沙龙信任经营 |
| `qinpei-storytelling` | 2.3.1 | QP故事力提效 |
| `qinpei-ip-diagnosis` | 5.0.2 | QP差异化业务定位 |
| `qinpei-video-trust` | 1.0.2 | QP口播视频AI搭子 |
| `qinpei-1v1-sales` | 1.2.1 | QP一对一顾问成交 |
| `qinpei-sixstep-check` | 1.0.4 | QP新展业链路诊断 |
| `qinpei-business-check` | 3.1.1 | 历史展业诊断 zip，未上架 SkillHub |

## 学员安装（唯一主通路）

1. 打开 https://www.workbuddy.cn/ 下载并登录 WorkBuddy。
2. 进入「专家·技能·连接器」→「技能」→「技能市场」。
3. 搜索 **QP展业**，安装 **QP展业管家**。
4. 新建对话输入 **qp**。

搜索异常时，在 WorkBuddy 对话发送：

> 请根据 https://skillhub.cn/install/skillhub.md 安装 @indiv-qinpei/qinpei

不要让学员下载 zip，不要使用第三方代理，不要逐个搜「社群运营」「个人定位」等公共词。单包直装见 `install-one.md`。

## 安全升级与学员数据

升级流程见 `upgrade.md`。核心规则：

- 只升级已经安装的包，同时识别命名空间和旧目录。
- 新资料统一保存到 `~/.workbuddy/qinpei-data/`。
- 旧技能目录里的画像、档案和故事只读兼容；迁移必须经学员同意，先备份、再复制、回读，原文件保留。
- 未完成资料门禁，不执行 `--force`，不引导直接覆盖更新。
- 严禁删除、递归清空技能目录来升级。

## 仓库内容

- `skills/`：11 个技能的公开源码。
- `skillhub-zips/`：同名发行包；10 个用于 SkillHub，1 个为历史展业诊断。
- `skills-catalog.md`：版本清单。
- `install.md` / `install-one.md`：SkillHub 安装说明。
- `upgrade.md`：兼容旧升级口令的安全流程。

## 开源、隐私与合规

- MIT 协议开源。
- 公开源码与发行包不得包含真实学员画像、学员档案、学员故事、访问令牌或私有凭证。
- 公开技能不读取创作者私有知识库、个人记忆或其他学员资料。
- 案例不得构成效果或收益承诺；大健康内容遵守医疗边界，平台规则以发布时最新规则为准。
