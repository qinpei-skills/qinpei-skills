# QP 技能安全升级说明

> 本文件兼容旧学员曾经保存的「读 upgrade.md 升级」口令。现在的版本真源是 SkillHub，不再使用旧安装站、第三方代理、远程 zip 解压或用户级记忆口令块。

## 先守住资料（优先级最高）

1. 只升级已经安装的 QP 技能，不趁机安装新包。
2. 同时识别 `~/.workbuddy/skills/@indiv-qinpei/<包名>/` 与 `~/.workbuddy/skills/<包名>/`，不得只查一边。
3. 新资料根目录为 `~/.workbuddy/qinpei-data/`：
   - 画像：`profile/我的画像.md`
   - 六步记录：`sixstep/六步诊断记录.md`
   - 故事：`stories/`
   - 社群：`community/`
   - 沙龙：`salon/`
   - 历史展业诊断：`business/`
4. 检查旧技能目录中的 `我的画像.md`、`学员档案/`、`学员故事/` 和诊断记录。发现后先问：「我先把旧版里的资料备份到独立的 QP 资料库，原文件保留，确认能读后再升级，可以吗？」
5. 学员同意后，先备份到 `~/.workbuddy/qinpei-data/backups/<日期时间>/`，再复制到对应外置位置并回读核对。原文件保留；已有外置资料只增量合并，冲突项让学员选择。学员不同意或回读失败 → 停止升级，旧版继续可用。
6. 严禁删除、递归清空或移动旧技能目录；严禁把「分发 zip 不含资料」当成升级安全保证。

## 查询与升级

先用 SkillHub 查询实际线上版本，不凭记忆：

```bash
skillhub search qinpei --search-limit 50 --json
```

逐包读取本机两处 `SKILL.md` 的 `version:`。本机比线上新时不降级；线上没有的包不装不删。

只有完成上述资料门禁，或确认该学员从未保存资料后，才对需要升级的已安装包执行：

```bash
skillhub install <包名> --namespace indiv-qinpei --dir ~/.workbuddy/skills/ --force
```

`--force` 不能脱离资料门禁单独发给学员。逐包执行，任一失败就停止并如实报告；不得删除目录后重试。

## 升级后验收

```bash
grep -m1 '^version:' "$HOME/.workbuddy/skills/@indiv-qinpei/<包名>/SKILL.md"
```

- 版本与 SkillHub 当前线上版本一致。
- 再读 `~/.workbuddy/qinpei-data/` 中本次相关画像/记录，确认仍在。
- 两处安装目录并存时，以命名空间为运行版本；旧目录只提醒、不删除。
- 任一未核验，不得汇报「升级成功」或「资料都在」。

## 手机端或无命令行

先让 AI 把画像、记录或故事导出为可复制文本，由学员保存到备忘录/腾讯文档。旧资料仍只在技能目录且尚未完成外置备份时，不引导直接点覆盖更新；先回到具备文件备份能力的电脑端处理。

## 历史展业诊断

`qinpei-business-check` 是历史 zip 包，不走上述 SkillHub 命令。按该包 `SKILL.md` 的历史 zip 安全升级规则处理，不使用第三方代理。
