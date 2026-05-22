# JSON 可视化编辑 + Excel 互转（Vue 3）

## 功能

- 使用 [vanilla-jsoneditor](https://github.com/josdejong/svelte-jsoneditor) **树 / 文本 / 表格**模式可视化编辑 JSON（默认树模式）。
- **导出 Excel**：根数据为「对象数组」`[{...},{...}]` 时，按列导出；否则导出单行，列名为 `__full_json__`，内容为整份 JSON 字符串。
- **上传 Excel**：同上规则反向导入；普通多列表格会导入为对象数组。
- **下载 JSON**：导出当前编辑器内容为 `.json` 文件（任意结构）。

## 运行

```bash
cd json-admin
npm install
npm run dev
```

浏览器打开终端提示的本地地址即可。

## 说明

- Excel 单格有字符长度上限；超大 JSON 若走 `__full_json__` 列可能截断，可优先保持根为对象数组做表格交换，或使用「下载 JSON」。
- 依赖 `xlsx`（SheetJS）解析与生成 xlsx，仅用于管理端示例，生产环境请自行评估许可证与审计要求。
