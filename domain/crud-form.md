---
name: crud-form
description: 基于 PageSchema 生成新增/编辑表单页（弹窗或整页）。支持新增、编辑共用一个组件，由 mode 区分。
---

# CRUD 表单页模式（Domain Layer）

> 输入：PageSchema  
> 输出：表单组件（默认为弹窗，可切换为整页）

---

## 表单组件模式

| 模式 | 场景 | 文件名 |
|------|------|-------|
| `dialog`（默认） | 新增/编辑在弹窗中完成 | `{moduleName}-form.vue` |
| `page` | 新增/编辑跳转独立页面 | `{moduleName}-form.vue` |

弹窗模式（dialog）是默认模式，在 workflow 中用户可指定。

---

## 生成的文件清单

```
src/
├── views/{moduleName}-page/
│   └── {moduleName}-form.vue      # 表单组件（弹窗 or 整页）
└── composables/
    └── use-{moduleName}-form.ts   # 表单业务逻辑
```

---

## 表单渲染规则

### 字段布局

- 默认一行 **2** 列（label-width: auto）
- textarea、upload 类型独占一行
- dateRange 占一行
- 表单项顺序与 `PageSchema.formFields` 顺序一致

### 各 FormItemType 的渲染占位（adapter 填充具体组件）

```
'input'         → [INPUT_COMPONENT]
'textarea'      → [TEXTAREA_COMPONENT]（rows=4，独占一行）
'inputNumber'   → [INPUT_NUMBER_COMPONENT]
'select'        → [SELECT_COMPONENT]（options 来自 field.options）
'multiSelect'   → [MULTI_SELECT_COMPONENT]
'radio'         → [RADIO_COMPONENT]
'checkbox'      → [CHECKBOX_COMPONENT]
'datePicker'    → [DATE_PICKER_COMPONENT]
'dateTimePicker'→ [DATETIME_PICKER_COMPONENT]
'dateRange'     → [DATE_RANGE_COMPONENT]（整个范围组件，提交时拆分）
'switch'        → [SWITCH_COMPONENT]
'upload'        → [UPLOAD_COMPONENT]（独占一行）
```

### 表单验证规则生成

基于 `field.validation` 自动生成：

```typescript
// 以 username 字段为例
// validation: { trigger: 'blur', min: 2, max: 20 }
rules: {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 2, max: 20, message: '长度在 2 到 20 个字符', trigger: 'blur' },
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' },
  ],
  roleId: [
    { required: true, message: '请选择角色', trigger: 'change' },
  ],
}
```

**特殊 pattern 映射：**
| pattern | 生成的验证规则 |
|---------|-------------|
| `'email'` | `{ type: 'email' }` |
| `'phone'` | `{ pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号' }` |
| `'url'` | `{ type: 'url' }` |
| `'integer'` | `{ type: 'integer', message: '请输入整数' }` |

---

## 新增/编辑共用逻辑

```typescript
// Props 设计：通过 id 判断是新增还是编辑
// id 为 null/undefined → 新增模式
// id 有值 → 编辑模式（自动拉取详情回填）

const props = defineProps<{
  id?: number | null
  visible: boolean
}>()

// 编辑时自动回填表单
watch(() => props.id, async (id) => {
  if (id) {
    const res = await get{ModuleNamePascal}Detail(id)
    Object.assign(formData, res.data)
  } else {
    resetForm()
  }
}, { immediate: true })
```

---

## 完整骨架

### `{moduleName}-form.vue`

```vue
<template>
  <!-- [DIALOG_OR_PAGE_WRAPPER] — adapter 根据 mode 决定是弹窗还是页面容器 -->
  
    <!-- [FORM_COMPONENT] — adapter 填充表单容器 -->
    
      <!-- 遍历 formFields 渲染表单项 -->
      <!-- [FORM_ITEM_username] — input -->
      <!-- [FORM_ITEM_email] — input -->
      <!-- [FORM_ITEM_roleId] — select -->
      <!-- ... -->
    
    <!-- 底部按钮 -->
    <!-- [SUBMIT_BUTTON] — 提交按钮 -->
    <!-- [CANCEL_BUTTON] — 取消按钮 -->
    
  <!-- [/DIALOG_OR_PAGE_WRAPPER] -->
</template>

<script setup lang="ts">
import { use{ModuleNamePascal}Form } from '@/composables/use-{moduleName}-form'

const props = defineProps<{
  id?: number | null
  visible: boolean
}>()

const emit = defineEmits<{
  (e: 'success'): void
  (e: 'update:visible', val: boolean): void
}>()

const {
  formRef,
  formData,
  loading,
  submitLoading,
  handleSubmit,
  handleCancel,
} = use{ModuleNamePascal}Form(props, emit)
</script>
```

### `use-{moduleName}-form.ts`

```typescript
import { ref, reactive, watch } from 'vue'
import { 
  get{ModuleNamePascal}Detail,
  create{ModuleNamePascal},
  update{ModuleNamePascal}
} from '@/services/{moduleName}'
import type { {ModuleNamePascal}FormData } from '@/types/{moduleName}'

export function use{ModuleNamePascal}Form(props: any, emit: any) {
  const formRef = ref()
  const loading = ref(false)
  const submitLoading = ref(false)
  
  // [FORM_DATA_INIT] — formFields 对应的字段和初始值
  const formData = reactive<{ModuleNamePascal}FormData>({
    // 由 PageSchema.formFields 生成初始值
    // string → ''
    // number/integer → null
    // boolean → false
    // array → []
  })
  
  const resetForm = () => {
    formRef.value?.resetFields()
    // 重置为初始值
  }
  
  // 编辑模式：回填数据
  watch(() => props.id, async (id) => {
    if (!props.visible) return
    if (id) {
      loading.value = true
      try {
        const res = await get{ModuleNamePascal}Detail(id)
        Object.assign(formData, res.data)
      } finally {
        loading.value = false
      }
    } else {
      resetForm()
    }
  }, { immediate: true })
  
  // 监听弹窗关闭时重置
  watch(() => props.visible, (val) => {
    if (!val) resetForm()
  })
  
  const handleSubmit = async () => {
    await formRef.value?.validate()
    submitLoading.value = true
    try {
      if (props.id) {
        await update{ModuleNamePascal}(props.id, formData)
      } else {
        await create{ModuleNamePascal}(formData)
      }
      // [SUCCESS_MESSAGE] — adapter 填充
      emit('success')
    } catch (e) {
      console.error(e)
    } finally {
      submitLoading.value = false
    }
  }
  
  const handleCancel = () => {
    emit('update:visible', false)
  }
  
  return {
    formRef,
    formData,
    loading,
    submitLoading,
    handleSubmit,
    handleCancel,
  }
}
```

---

## 联动逻辑处理

若表单中字段存在联动（一个字段变化影响另一个字段的选项），在确认摘要阶段告知用户：

```
⚠️ 发现可能的联动字段：provinceId → cityId
这种联动逻辑无法从 Swagger 自动推断，将生成联动占位注释，需您手动实现。
```

生成占位注释：
```typescript
// TODO: 联动处理 - provinceId 变化时，清空并重新加载 cityId 的选项
// watch(() => formData.provinceId, (val) => {
//   formData.cityId = null
//   if (val) loadCityOptions(val)
// })
```
