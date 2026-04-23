---
name: crud-list
description: 基于 PageSchema 生成列表页的抽象结构和逻辑。与 UI 库无关，输出完整的列表页代码框架，由 adapter 层填充具体组件。
---

# CRUD 列表页模式（Domain Layer）

> 输入：PageSchema（来自 swagger-analyzer 输出）  
> 输出：完整的列表页 .vue 文件 + composable + service + types  
> UI 组件：读取对应的 adapter skill 获取具体组件写法

---

## 列表页标准结构

```
列表页 = [查询区] + [工具栏] + [数据表格] + [分页]
```

### 完整文件清单

生成列表页时，输出以下文件：

```
src/
├── views/{moduleName}-page/
│   └── {moduleName}-list.vue          # 列表页主文件（调用composable）
├── composables/
│   └── use-{moduleName}-list.ts       # 列表业务逻辑
├── services/
│   └── {moduleName}.ts                # API 函数（增量）
└── types/
    └── {moduleName}.ts                # 类型定义（增量）
```

---

## 生成规则

### 1. 查询区（Search Form）

**渲染规则：**
- 遍历 `PageSchema.searchFields`，按顺序渲染
- 每行最多 **4** 个查询条件（超出自动折叠）
- 最后一个位置放【查询】【重置】按钮
- dateRange 类型的字段：渲染为一个组件，宽度占 **2** 格

**字段映射（由 adapter 处理的部分）：**
```
formItemType: 'input'       → 参考 adapter 中 input 的写法
formItemType: 'select'      → 参考 adapter 中 select 的写法
formItemType: 'dateRange'   → 参考 adapter 中 dateRange 的写法
（其他类型同理）
```

**查询表单 reactive 对象命名**：`queryForm`  
所有 searchFields 的 `name` 作为 key，初始值：
- string/enum → `''` 或 `null`（select类型用null）
- integer/number → `null`
- dateRange → `[null, null]`（内部处理后拆分为 startXxx/endXxx）

### 2. 工具栏（Toolbar）

**标准按钮：**
- 若 `meta.createApi` 存在：显示【新增】按钮（primary 类型）
- 可扩展：批量删除、导出（不默认生成，注释占位）

**位置**：查询区下方，表格上方，右对齐

### 3. 数据表格（Table）

**列渲染规则：**

遍历 `PageSchema.tableColumns`，对每列：

| 列特征 | 处理方式 |
|-------|---------|
| `isShow: false` | 跳过，不渲染 |
| `isEnum: true` | 渲染为枚举标签（tag/badge），用 options 转换显示 |
| `isDate: true` | 格式化显示，格式来自 `dateFormat` |
| `showTooltip: true` | 开启溢出气泡 |
| `dataType: integer/number` | align 为 center |

**固定列：**
- 第一列：序号列（#，宽度 60px，展示 (currentPage-1)*pageSize + index + 1）
- 最后一列：操作列（固定右侧，宽度根据按钮数量自适应）

**操作列按钮逻辑：**
```
deleteApi 存在 → 显示【删除】按钮（danger/红色）
detailApi 存在 OR 有详情页 → 显示【详情】按钮
createApi + updateApi 存在 → 显示【编辑】按钮（打开 form 弹窗）
```

### 4. 分页（Pagination）

固定配置：
```
layout: 'total, sizes, prev, pager, next, jumper'
pageSizes: [10, 20, 50, 100]
默认 pageSize: 20
```

---

## 生成的代码结构

### `{moduleName}-list.vue` 骨架

```vue
<template>
  <!-- 页面容器 -->
  <div class="{moduleName}-list">
    
    <!-- 查询区 -->
    <!-- [SEARCH_FORM] — 由 adapter 填充具体组件 -->
    
    <!-- 工具栏 -->
    <!-- [TOOLBAR] -->
    
    <!-- 数据表格 -->
    <!-- [DATA_TABLE] — 由 adapter 填充具体组件 -->
    
    <!-- 分页 -->
    <!-- [PAGINATION] — 由 adapter 填充具体组件 -->
    
    <!-- 表单弹窗（如果有增删改接口）-->
    <!-- [FORM_DIALOG] — 引用 {moduleName}-form.vue -->
    
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { use{ModuleNamePascal}List } from '@/composables/use-{moduleName}-list'
import {ModuleNamePascal}Form from './{moduleName}-form.vue'

const {
  loading,
  tableData,
  pagination,
  queryForm,
  queryFormRef,
  handleSearch,
  handleReset,
  handlePageChange,
  handleSizeChange,
  handleDelete,
} = use{ModuleNamePascal}List()

// 表单弹窗控制
const formVisible = ref(false)
const currentEditId = ref<number | null>(null)

const handleCreate = () => {
  currentEditId.value = null
  formVisible.value = true
}

const handleEdit = (row: {ModuleNamePascal}ListItem) => {
  currentEditId.value = row.id
  formVisible.value = true
}

const handleFormSuccess = () => {
  formVisible.value = false
  handleSearch()
}
</script>
```

### `use-{moduleName}-list.ts` 骨架

```typescript
import { ref, reactive, onMounted } from 'vue'
// [IMPORT_MESSAGE] — 由 adapter 填充消息组件导入
// [IMPORT_CONFIRM] — 由 adapter 填充确认弹窗导入
import { 
  get{ModuleNamePascal}List, 
  delete{ModuleNamePascal} 
} from '@/services/{moduleName}'
import type { {ModuleNamePascal}ListItem, {ModuleNamePascal}Query } from '@/types/{moduleName}'

export function use{ModuleNamePascal}List() {
  const loading = ref(false)
  const tableData = ref<{ModuleNamePascal}ListItem[]>([])
  const queryFormRef = ref()
  
  const pagination = reactive({
    currentPage: 1,
    pageSize: 20,
    total: 0,
  })
  
  // [QUERY_FORM_INIT] — 由 swagger-analyzer 生成查询字段初始值
  const queryForm = reactive<{ModuleNamePascal}Query>({
    // searchFields 对应的字段和初始值
  })
  
  const fetchList = async () => {
    loading.value = true
    try {
      const res = await get{ModuleNamePascal}List({
        ...queryForm,
        currentPage: pagination.currentPage,
        pageSize: pagination.pageSize,
      })
      tableData.value = res.data.list ?? []
      pagination.total = res.data.total ?? 0
    } catch (e) {
      console.error(e)
    } finally {
      loading.value = false
    }
  }
  
  const handleSearch = () => {
    pagination.currentPage = 1
    fetchList()
  }
  
  const handleReset = () => {
    queryFormRef.value?.resetFields()
    handleSearch()
  }
  
  const handlePageChange = (page: number) => {
    pagination.currentPage = page
    fetchList()
  }
  
  const handleSizeChange = (size: number) => {
    pagination.pageSize = size
    pagination.currentPage = 1
    fetchList()
  }
  
  const handleDelete = async (id: number) => {
    // [CONFIRM_DELETE] — 由 adapter 填充确认对话框
    await delete{ModuleNamePascal}(id)
    // [SUCCESS_MESSAGE] — 由 adapter 填充消息提示
    fetchList()
  }
  
  onMounted(fetchList)
  
  return {
    loading,
    tableData,
    pagination,
    queryForm,
    queryFormRef,
    handleSearch,
    handleReset,
    handlePageChange,
    handleSizeChange,
    handleDelete,
  }
}
```

---

## 注意事项

- 所有 `// [PLACEHOLDER]` 标记的位置由 **adapter** 填充具体实现
- 生成后的 `.vue` 文件中**不应出现任何 UI 组件名**（如 el-table、a-table），这些全部由 adapter 填充
- dateRange 字段在提交前需自动拆分为两个独立参数（在 handleSearch 内处理）
- 删除操作必须有确认步骤，不能直接调用删除接口
