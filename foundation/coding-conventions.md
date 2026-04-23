---
name: coding-conventions
description: Vue3 + TypeScript 编码规范基础层。所有页面生成任务必须先读取本文件，确保生成代码符合规范。
---

# 编码规范（Foundation Layer）

> 本层规则是全局约束，所有生成代码必须遵守，无论 UI 库是哪个。

---

## 1. 文件组织规范

### 目录结构（以 user 模块为例）

```
src/
├── views/
│   └── user-page/
│       ├── user-list.vue          # 列表页
│       ├── user-form.vue          # 新增/编辑表单（对话框组件）
│       └── user-detail.vue        # 详情页
├── services/
│   └── user.ts                    # API 服务层
├── composables/
│   └── useUserList.ts             # 列表页业务逻辑
│   └── useUserForm.ts             # 表单业务逻辑
└── types/
    └── user.ts                    # 类型定义
```

### 命名规则

- 文件名：`kebab-case`，例：`user-list.vue`、`use-user-list.ts`
- 组件名（export default name）：`PascalCase`，例：`UserList`
- composable：`use` 前缀 + 模块名 + 功能，例：`useUserList`
- 类型：`PascalCase`，例：`UserListItem`、`UserFormData`

---

## 2. Vue3 SFC 规范

### 基础模板结构

```vue
<template>
  <!-- 模板内容 -->
</template>

<script setup lang="ts">
// 1. 框架/第三方 imports
import { ref, reactive, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'

// 2. 内部 imports（services、composables、types）
import { getUserList, deleteUser } from '@/services/user'
import { useUserList } from '@/composables/useUserList'
import type { UserListItem, UserListQuery } from '@/types/user'

// 3. Props / Emits 定义
const props = defineProps<{
  mode?: 'dialog' | 'page'
}>()

const emit = defineEmits<{
  (e: 'success'): void
  (e: 'cancel'): void
}>()

// 4. composable 调用（业务逻辑在 composable 中）
const {
  loading,
  tableData,
  pagination,
  queryForm,
  handleSearch,
  handleReset,
  handlePageChange,
  handleDelete,
} = useUserList()

// 5. 仅限于视图层的局部状态（不含业务逻辑）
const formVisible = ref(false)
const currentId = ref<number | null>(null)
</script>

<style scoped lang="scss">
/* 仅写本组件特有样式，通用样式走全局 */
</style>
```

### 强制规则

- **必须**使用 `<script setup lang="ts">`，禁止 Options API
- **禁止**在 `<script setup>` 中直接写 API 调用，必须通过 composable 或 service
- 页面组件代码超过 **200 行**时，必须将业务逻辑提取到 composable
- 模板中禁止写复杂逻辑，用 `computed` 替代

---

## 3. Composable 规范

### 标准 composable 结构

```typescript
// src/composables/useUserList.ts
import { ref, reactive } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'  // 根据实际UI库调整
import { getUserList, deleteUser } from '@/services/user'
import type { UserListItem, UserListQuery, PaginationState } from '@/types/user'

export function useUserList() {
  // --- 状态定义 ---
  const loading = ref(false)
  const tableData = ref<UserListItem[]>([])
  
  const pagination = reactive<PaginationState>({
    currentPage: 1,
    pageSize: 20,
    total: 0,
  })
  
  const queryForm = reactive<UserListQuery>({
    // 查询字段由 swagger-analyzer 解析后填充
  })

  // --- 核心方法 ---
  const fetchList = async () => {
    loading.value = true
    try {
      const { data } = await getUserList({
        ...queryForm,
        currentPage: pagination.currentPage,
        pageSize: pagination.pageSize,
      })
      tableData.value = data.list ?? []
      pagination.total = data.total ?? 0
    } catch (error) {
      console.error('获取列表失败', error)
    } finally {
      loading.value = false
    }
  }

  const handleSearch = () => {
    pagination.currentPage = 1
    fetchList()
  }

  const handleReset = (formRef: any) => {
    formRef?.resetFields()
    handleSearch()
  }

  const handlePageChange = (page: number) => {
    pagination.currentPage = page
    fetchList()
  }

  const handleDelete = async (id: number) => {
    await ElMessageBox.confirm('确认删除该条数据？', '提示', { type: 'warning' })
    await deleteUser(id)
    ElMessage.success('删除成功')
    fetchList()
  }

  // --- 初始化 ---
  onMounted(fetchList)

  return {
    loading,
    tableData,
    pagination,
    queryForm,
    handleSearch,
    handleReset,
    handlePageChange,
    handleDelete,
  }
}
```

---

## 4. TypeScript 规范

### 类型文件结构

```typescript
// src/types/user.ts

// 列表项类型（对应接口返回的单条数据）
export interface UserListItem {
  id: number
  username: string
  email: string
  status: number
  createdAt: string
}

// 列表查询参数
export interface UserListQuery {
  username?: string
  status?: number | null
  startDate?: string
  endDate?: string
}

// 表单数据（新增/编辑）
export interface UserFormData {
  id?: number
  username: string
  email: string
  roleId: number
}

// 分页状态（通用）
export interface PaginationState {
  currentPage: number
  pageSize: number
  total: number
}

// 枚举（字典数据）
export enum UserStatus {
  Active = 1,
  Disabled = 0,
}

export const USER_STATUS_OPTIONS = [
  { label: '启用', value: UserStatus.Active },
  { label: '禁用', value: UserStatus.Disabled },
]
```

### 强制规则

- 所有 API 入参、出参**必须**定义 interface
- **禁止**使用 `any`，用 `unknown` + 类型守卫代替
- 枚举值同时导出对应的 `OPTIONS` 数组，供下拉框使用
- API 响应用泛型包装：`Promise<ApiResponse<T>>`

---

## 5. 文件超过阈值的拆分规则

| 场景 | 阈值 | 拆分方式 |
|------|------|---------|
| 页面组件 script | 200行 | 提取到 composable |
| 单个 composable | 150行 | 按功能拆分多个 composable |
| 类型文件 | 100行 | 按模块拆分 |
| service 文件 | 按接口分组，同 tag 放一个文件 | — |

---

## 6. 禁止事项（生成代码红线）

- ❌ 禁止在 `<template>` 中写业务逻辑（如直接调用 API）
- ❌ 禁止硬编码接口地址，必须走 service 层
- ❌ 禁止 `var`，只用 `const` / `let`
- ❌ 禁止省略 TypeScript 类型声明
- ❌ 禁止使用 `Options API`（data/methods/computed 写法）
- ❌ 禁止在 composable 中直接操作 DOM
- ❌ 禁止 `console.log` 进入生产代码（可留 `console.error`）
