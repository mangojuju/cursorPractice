<script setup>
import { ref, shallowRef, onMounted, onBeforeUnmount } from 'vue'
import { createJSONEditor, Mode } from 'vanilla-jsoneditor'
import 'vanilla-jsoneditor/themes/jse-theme-dark.css'
import * as XLSX from 'xlsx'

const META_KEY = '__full_json__'

const defaultJson = [
  { id: 1, symbol: 'BTC/USDT', price: 65000.12, side: 'buy' },
  { id: 2, symbol: 'ETH/USDT', price: 3200.5, side: 'sell' },
]

const editorHost = ref(null)
const fileInput = ref(null)
const hint = ref('')
const editorContent = shallowRef({ json: defaultJson })

/** @type {ReturnType<typeof createJSONEditor> | null} */
let editor = null

function parseEditorValue(content) {
  if (content && typeof content === 'object' && 'json' in content && content.json !== undefined) {
    return content.json
  }
  if (content && typeof content === 'object' && 'text' in content && content.text) {
    return JSON.parse(content.text)
  }
  throw new Error('无法从编辑器读取有效 JSON')
}

function isPlainObject(v) {
  return v !== null && typeof v === 'object' && !Array.isArray(v)
}

function isArrayOfRecords(value) {
  if (!Array.isArray(value) || value.length === 0) return false
  return value.every((row) => isPlainObject(row) && !Array.isArray(row))
}

function downloadBlob(filename, blob) {
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = filename
  a.click()
  URL.revokeObjectURL(url)
}

function exportExcel() {
  hint.value = ''
  let value
  try {
    value = parseEditorValue(editorContent.value)
  } catch (e) {
    hint.value = `导出失败：${e.message}`
    return
  }

  const wb = XLSX.utils.book_new()

  if (isArrayOfRecords(value)) {
    const ws = XLSX.utils.json_to_sheet(value)
    XLSX.utils.book_append_sheet(wb, ws, 'data')
  } else {
    const text = JSON.stringify(value, null, 2)
    if (text.length > 32000) {
      hint.value =
        '当前 JSON 非「对象数组」且体积较大，已写入 Excel 单格可能超出单元格字符上限；可先在树里改成根数组再导出表格，或改用仅下载 JSON。'
    }
    const ws = XLSX.utils.json_to_sheet([{ [META_KEY]: text }])
    XLSX.utils.book_append_sheet(wb, ws, 'data')
  }

  const out = XLSX.write(wb, { bookType: 'xlsx', type: 'array' })
  downloadBlob(`data-${Date.now()}.xlsx`, new Blob([out], { type: 'application/octet-stream' }))
  hint.value = '已生成 xlsx 下载。根为对象数组时可与表格双向编辑；否则使用「整包 JSON」列往返。'
}

function downloadJsonFile() {
  hint.value = ''
  try {
    const value = parseEditorValue(editorContent.value)
    const blob = new Blob([JSON.stringify(value, null, 2)], { type: 'application/json;charset=utf-8' })
    downloadBlob(`data-${Date.now()}.json`, blob)
    hint.value = '已下载 .json 文件。'
  } catch (e) {
    hint.value = `下载失败：${e.message}`
  }
}

function importExcelBuffer(buf) {
  const wb = XLSX.read(buf, { type: 'array' })
  const name = wb.SheetNames[0]
  if (!name) {
    hint.value = 'Excel 中没有工作表。'
    return
  }
  const sheet = wb.Sheets[name]
  const rows = XLSX.utils.sheet_to_json(sheet, { defval: '' })

  let next
  if (
    Array.isArray(rows) &&
    rows.length === 1 &&
    rows[0] &&
    typeof rows[0] === 'object' &&
    META_KEY in rows[0]
  ) {
    try {
      next = JSON.parse(String(rows[0][META_KEY]))
    } catch (e) {
      hint.value = `解析 ${META_KEY} 列失败：${e.message}`
      return
    }
  } else {
    next = rows
  }

  editorContent.value = { json: next }
  editor?.updateProps({ content: { json: next } })
  hint.value = `已从「${name}」导入。共 ${Array.isArray(next) ? next.length : 1} 条根数据。`
}

function onPickFile(ev) {
  const file = ev.target?.files?.[0]
  ev.target.value = ''
  if (!file) return
  const reader = new FileReader()
  reader.onload = () => {
    const buf = reader.result
    if (!(buf instanceof ArrayBuffer)) {
      hint.value = '读取文件失败。'
      return
    }
    try {
      importExcelBuffer(buf)
    } catch (e) {
      hint.value = `解析 Excel 失败：${e.message}`
    }
  }
  reader.readAsArrayBuffer(file)
}

function triggerUpload() {
  fileInput.value?.click()
}

onMounted(() => {
  if (!editorHost.value) return
  editor = createJSONEditor({
    target: editorHost.value,
    props: {
      content: editorContent.value,
      mode: Mode.tree,
      mainMenuBar: true,
      navigationBar: true,
      onChange: (updated) => {
        editorContent.value = updated
      },
    },
  })
})

onBeforeUnmount(() => {
  void editor?.destroy()
  editor = null
})
</script>

<template>
  <div class="page">
    <header class="header">
      <div class="title">
        <h1>JSON 可视化 & Excel</h1>
        <p class="sub">
          树形/表格模式编辑 JSON；根为「对象数组」时与 Excel 列一致；其他结构通过
          <code>{{ META_KEY }}</code>
          整包往返。
        </p>
      </div>
      <div class="actions">
        <button type="button" class="btn primary" @click="exportExcel">导出 Excel</button>
        <button type="button" class="btn" @click="triggerUpload">上传 Excel</button>
        <button type="button" class="btn" @click="downloadJsonFile">下载 JSON</button>
        <input
          ref="fileInput"
          type="file"
          accept=".xlsx,.xls"
          class="hidden"
          @change="onPickFile"
        />
      </div>
    </header>

    <p v-if="hint" class="hint">{{ hint }}</p>

    <div ref="editorHost" class="editor-host" />
  </div>
</template>

<style scoped>
.page {
  display: flex;
  flex-direction: column;
  height: 100%;
  min-height: 0;
  gap: 12px;
}

.header {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
}

.title h1 {
  margin: 0 0 6px;
  font-size: 1.35rem;
  font-weight: 600;
}

.sub {
  margin: 0;
  font-size: 0.875rem;
  color: var(--muted);
  max-width: 52rem;
  line-height: 1.5;
}

.sub code {
  font-size: 0.8em;
  padding: 1px 6px;
  border-radius: 4px;
  background: var(--code-bg);
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.btn {
  cursor: pointer;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  padding: 8px 14px;
  border-radius: 8px;
  font-size: 0.875rem;
}

.btn:hover {
  border-color: var(--accent);
  color: var(--accent);
}

.btn.primary {
  background: var(--accent);
  border-color: var(--accent);
  color: #fff;
}

.btn.primary:hover {
  filter: brightness(1.05);
}

.hidden {
  position: absolute;
  width: 0;
  height: 0;
  opacity: 0;
  pointer-events: none;
}

.hint {
  margin: 0;
  padding: 10px 12px;
  border-radius: 8px;
  background: var(--hint-bg);
  border: 1px solid var(--border);
  font-size: 0.875rem;
  color: var(--text);
}

.editor-host {
  flex: 1;
  min-height: 420px;
  border: 1px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  background: var(--surface);
}
</style>
