# Firefly III Data Importer — 简体中文（zh_CN）fork

> **非官方（Unofficial）**：这是个人维护的第三方 fork，与 Firefly III 官方团队无关，也未获官方认可或支持。
> 上游维护者已明确表示 Data Importer 只提供英文界面（见 Discussion [#13400](https://github.com/orgs/firefly-iii/discussions/13400)）。请勿就本 fork 的汉化改动向官方提 issue。

这是 [firefly-iii/data-importer](https://github.com/firefly-iii/data-importer) 的个人 fork，提供 Data Importer 的简体中文界面。

## 分支

维护分支只有一个：`zh_CN`，基于上游 `develop`，包含三部分改动：

1. **文案抽取**：把 `resources/views/v2/` 中 51 个 Blade 模板里硬编码的英文文案替换为 `__('ui.xxx')` 调用，新增 `resources/lang/en/ui.php`（258 个键）。英文界面输出保持不变。
2. **中文语言包**：新增 `resources/lang/zh_CN/`（`ui.php` 及其他 7 个语言文件），键与英文包一一对应。
3. **locale 开关**：`config/app.php` 的 `locale` 改为 `env('APP_LOCALE', 'en')`，默认仍是 `en`；设置 `APP_LOCALE=zh_CN` 后启用中文。

## 启用方式

- 环境变量：`APP_LOCALE=zh_CN`（若使用源码构建的镜像）。
- 本仓库不含 Dockerfile（官方镜像由 Firefly III 的独立构建仓库产出），因此实际部署的常见做法是：官方镜像 + 把 `resources/views/v2/`、`resources/lang/zh_CN/` 与 locale 配置覆盖进容器或镜像。

## 与上游同步

```bash
git remote add upstream https://github.com/firefly-iii/data-importer.git   # 只需一次
git fetch upstream
git checkout zh_CN
git rebase upstream/develop
```

冲突通常集中在 `resources/views/v2/` 下的 Blade 模板和 `resources/lang/en/ui.php`。

## 许可

AGPL-3.0，与上游一致。
