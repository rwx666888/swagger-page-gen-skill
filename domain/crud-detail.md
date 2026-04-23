---
name: crud-detail
description: 基于 PageSchema 生成详情页。渲染为描述列表（只读）形式，支持 1列/2列布局。
---

# CRUD 详情页模式（Domain Layer）

> 输入：PageSchema.detailFields  
> 输出：详情页 .vue（只读展示，无编辑功能）

---

## 详情页结构

```
详情页 = [返回按钮] + [描述列表] + [底部操作区（可选）]
```

---

## 渲染规则

- 遍历 `PageSchema.detailFields`，按 `span` 决定占 1 格还是 2 格
- 默认 2 列布局（每行两个字段）
- `span: 2` 的字段独占一行
- enum 类型显示 label 而非 value
- date/datetime 类型格式化显示
- 空值显示 `—`

---

## 完整骨架

```vue
<template>
  <!-- [DETAIL_CONTAINER] — adapter 填充（el-card 或 a-card）-->
  
    <!-- 标题区 -->
    <div class="detail-header">
      <h3>{moduleNameCn}详情</h3>
      <!-- [BACK_BUTTON] — 返回按钮 -->
      <!-- [EDIT_BUTTON] — 编辑按钮（如有 updateApi）-->
    </div>
    
    <!-- 描述列表 -->
    <!-- [DESCRIPTIONS_COMPONENT] — adapter 填充 -->
    <!--   遍历 detailFields 生成每个描述项 -->
    
  <!-- [/DETAIL_CONTAINER] -->
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { get{ModuleNamePascal}Detail } from '@/services/{moduleName}'
import type { {ModuleNamePascal}ListItem } from '@/types/{moduleName}'

const route = useRoute()
const router = useRouter()
const loading = ref(false)
const detail = ref<{ModuleNamePascal}ListItem | null>(null)

const fetchDetail = async () => {
  const id = Number(route.params.id)
  if (!id) return
  loading.value = true
  try {
    const res = await get{ModuleNamePascal}Detail(id)
    detail.value = res.data
  } finally {
    loading.value = false
  }
}

onMounted(fetchDetail)
</script>
```

---

## Adapter 填充说明

### Element Plus

```vue
<!-- [DESCRIPTIONS_COMPONENT] -->
<el-descriptions :column="2" border>
  <el-descriptions-item
    v-for="field in detailFields"
    :key="field.name"
    :label="field.label"
    :span="field.span ?? 1"
  >
    {{ formatDetailValue(field, detail?.[field.name]) }}
  </el-descriptions-item>
</el-descriptions>
```

### Ant Design Vue

```vue
<!-- [DESCRIPTIONS_COMPONENT] -->
<a-descriptions :column="2" bordered>
  <a-descriptions-item
    v-for="field in detailFields"
    :key="field.name"
    :label="field.label"
    :span="field.span ?? 1"
  >
    {{ formatDetailValue(field, detail?.[field.name]) }}
  </a-descriptions-item>
</a-descriptions>
```

### 值格式化函数（两个 adapter 共用）

```typescript
const formatDetailValue = (field: DetailFieldDef, value: unknown): string => {
  if (value === null || value === undefined || value === '') return '—'
  if (field.isEnum && field.options) {
    return field.options.find(o => o.value === value)?.label ?? String(value)
  }
  if (field.dataType === 'date') return dayjs(value as string).format('YYYY-MM-DD')
  if (field.dataType === 'datetime') return dayjs(value as string).format('YYYY-MM-DD HH:mm:ss')
  return String(value)
}
```
