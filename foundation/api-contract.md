---
name: api-contract
description: API 服务层封装规范。定义 service 文件结构、请求函数写法、响应类型处理。所有生成的 service 文件必须遵守本规范。
---

# API 契约规范（Foundation Layer）

---

## 1. 响应结构约定

所有接口响应遵循统一格式（如与实际项目不符，需在生成时调整）：

```typescript
// src/types/common.ts — 通用响应类型
export interface ApiResponse<T = unknown> {
  code: number
  message: string
  data: T
}

export interface PageResult<T = unknown> {
  list: T[]
  total: number
  currentPage: number
  pageSize: number
}

// 列表接口响应
export type ListResponse<T> = ApiResponse<PageResult<T>>
// 详情/操作接口响应
export type DataResponse<T> = ApiResponse<T>
```

---

## 2. Service 文件规范

### 标准结构

```typescript
// src/services/user.ts
import request from '@/utils/request'
import type { 
  UserListItem, 
  UserListQuery, 
  UserFormData,
} from '@/types/user'
import type { ListResponse, DataResponse } from '@/types/common'

/**
 * 获取用户列表
 */
export function getUserList(params: UserListQuery & { currentPage: number; pageSize: number }) {
  return request.get<ListResponse<UserListItem>>('/api/user/list', { params })
}

/**
 * 获取用户详情
 */
export function getUserDetail(id: number) {
  return request.get<DataResponse<UserListItem>>(`/api/user/${id}`)
}

/**
 * 创建用户
 */
export function createUser(data: UserFormData) {
  return request.post<DataResponse<null>>('/api/user/create', data)
}

/**
 * 更新用户
 */
export function updateUser(id: number, data: UserFormData) {
  return request.put<DataResponse<null>>(`/api/user/${id}`, data)
}

/**
 * 删除用户
 */
export function deleteUser(id: number) {
  return request.delete<DataResponse<null>>(`/api/user/${id}`)
}
```

### 增量更新规则

- 同名接口函数：**跳过**（不覆盖，由用户手动处理差异）
- 新增接口函数：**追加**到文件末尾
- 文件不存在：**创建**新文件

---

## 3. Request 封装模板

### axios 封装（如项目无自定义封装，使用此模板）

```typescript
// src/utils/request.ts
import axios from 'axios'
import type { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios'

const instance: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || '',
  timeout: 15000,
  headers: { 'Content-Type': 'application/json' },
})

// 请求拦截
instance.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token')
    if (token) config.headers.Authorization = `Bearer ${token}`
    return config
  },
  (error) => Promise.reject(error)
)

// 响应拦截
instance.interceptors.response.use(
  (response: AxiosResponse) => {
    const { code, message, data } = response.data
    if (code === 200) return response.data
    // 业务错误统一处理
    return Promise.reject(new Error(message || '请求失败'))
  },
  (error) => {
    // HTTP 错误
    const status = error.response?.status
    const msgMap: Record<number, string> = {
      401: '登录已过期，请重新登录',
      403: '没有操作权限',
      404: '请求的资源不存在',
      500: '服务器内部错误',
    }
    console.error(msgMap[status] || error.message)
    return Promise.reject(error)
  }
)

export default instance
```

---

## 4. 生成规则

生成 service 文件时：

1. 从 PageSchema.meta 中读取所有 `*Api` 字段
2. 按照接口类型生成对应函数：`listApi` → `getXxxList`，`createApi` → `createXxx`，以此类推
3. 函数命名规则：`动词 + moduleNamePascal + [List/Detail]`
4. 每个函数上方必须有 JSDoc 注释（接口描述来自 swagger desc）
5. 所有参数和返回值必须有 TypeScript 类型
