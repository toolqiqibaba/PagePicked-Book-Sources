# PagePicked Book Sources

PagePicked 已测试书源合集。仓库中的 `pagepicked-book-sources.json` 是可直接导入 PagePicked 的顶层 JSON 数组。

## 导入

在 PagePicked 的书源导入页面使用以下 URL：

```text
https://raw.githubusercontent.com/toolqiqibaba/PagePicked-Book-Sources/main/pagepicked-book-sources.json
```

也可以下载 `pagepicked-book-sources.json` 后通过文件导入。

## 说明

- 书源来自 PagePicked 主项目的 `test-sources/manual_sources/` 回归测试集合。
- 合并顺序按 `customOrder`、`bookSourceName` 固定排序。
- 提交前会验证 JSON 格式、必需字段、书源标识唯一性和 PagePicked 数组导入兼容性。
- 第三方站点的地址、接口和页面结构可能随时变化，因此不保证每个书源长期可用。
- 仓库仅提供解析规则，不托管、复制或分发任何书籍、漫画、图片或其他站点内容。
- 使用者应遵守所在地法律、目标站点服务条款及内容权利人的要求，不得用于绕过登录、付费、配额、验证码、DRM 或其他访问控制。
- 请勿提交账号、密码、Cookie、Token、验证码或其他登录状态。

如站点运营方或权利人认为某个规则不应公开，请提交 Issue 说明对应书源和理由，以便及时检查或移除。

## 兼容性

- PagePicked 批量导入格式
- 小说：`bookSourceType = 0`
- 漫画：`bookSourceType = 2`
- 当前合集要求 PagePicked 支持 `loginToken`、图片请求 metadata 和字体混淆恢复等扩展能力

本仓库只发布合并后的导入文件。书源的开发、测试和变更仍在 PagePicked 主项目中完成。
