# TypeScript 规范

## 严格模式配置

### 强制行为

- 必须遵循 <mcfile name="code-quality.md" path="../others/code-quality.md"></mcfile> 中定义的 TypeScript 严格模式配置
- 必须将 `noUnusedLocals` 配置设为 `true`
- 必须将 `noUnusedParameters` 配置设为 `true`

### 禁止行为

- 严禁关闭必要的 TypeScript 检查选项

## 类型注解

### 强制行为

- 必须为所有函数参数添加类型注解
- 必须为所有函数返回值添加类型注解
- 必须为所有重要变量添加类型注解
- 必须使用 `unknown` 代替 `any` 作为未知类型

```typescript
// 类型注解示例（必须遵循）
function calculateSum(a: number, b: number): number {
  const result: number = a + b;
  return result;
}

const processData = (data: unknown): void => {
  if (typeof data === "string") {
    // 正确使用类型保护
    console.log(data.toUpperCase());
  }
};
```

### 禁止行为

- 严禁不添加函数参数类型注解
- 严禁不添加函数返回值类型注解
- 严禁使用 `any` 类型代替具体类型
- 严禁过度使用类型断言 (`as` 操作符)

```typescript
// 不规范的类型注解示例（严禁使用）
function add(a, b) {
  // 缺少参数和返回值类型注解
  return a + b;
}

const processData = (data: any) => {
  // 过度使用 any 类型
  return data.someProperty;
};

const value = {} as ComplexType;
// 过度使用类型断言
```

## 接口和类型定义

### 强制行为

- 必须优先使用 `interface` 定义对象类型
- 必须使用 `type` 定义联合类型、交叉类型或映射类型
- 必须将共享类型放在 `src/types/` 目录下
- 必须为接口和类型使用清晰、描述性的名称

```typescript
// 接口和类型定义示例（必须遵循）
interface User {
  id: number;
  name: string;
  email: string;
  role: "admin" | "user" | "guest";
}

type ApiResponse<T> = {
  success: boolean;
  data: T;
  error?: string;
};

const fetchUser = (): Promise<ApiResponse<User>> => {
  // 实现代码
};
```

### 禁止行为

- 严禁混用 `interface` 和 `type` 定义相同类型的对象
- 严禁创建过大、过于复杂的接口
- 严禁在组件文件中定义大量共享类型
- 严禁使用不具描述性的类型名称

## 类型保护

### 强制行为

- 必须使用 `typeof` 进行基本类型检查
- 必须使用 `instanceof` 进行对象类型检查
- 必须使用类型谓词函数进行自定义类型检查
- 必须使用判别式联合类型进行复杂类型区分

```typescript
// 类型保护示例（必须遵循）
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function processValue(value: string | number | boolean) {
  if (typeof value === "string") {
    // value 被缩小为 string 类型
    return value.toUpperCase();
  }
  if (typeof value === "number") {
    // value 被缩小为 number 类型
    return value.toFixed(2);
  }
  // value 被缩小为 boolean 类型
  return value ? "Yes" : "No";
}
```

### 禁止行为

- 严禁不使用类型保护直接访问联合类型的属性
- 严禁忽略 TypeScript 编译器的类型错误
- 严禁使用 `@ts-ignore` 注释绕过类型检查
- 严禁使用 `!` 非空断言操作符处理可能为空的值

```typescript
// 不安全的类型处理示例（严禁使用）
function processValue(value: string | number) {
  // 未使用类型保护
  return value.toUpperCase(); // 编译错误
}

// @ts-ignore
const user = fetchUser(); // 忽略类型检查

const element = document.getElementById("some-element")!;
// 过度使用非空断言
```

## 可选链和空值合并操作符

### 强制行为

- 必须使用可选链操作符 (`?.`) 安全访问可能为 `null` 或 `undefined` 的属性
- 必须使用空值合并操作符 (`??`) 提供默认值
- 必须避免使用多个嵌套的条件检查
- 必须结合使用可选链和空值合并操作符

```typescript
// 可选链和空值合并操作符示例（必须遵循）
const user = {
  address: {
    street: "123 Main St",
    city: "New York",
  },
};

// 正确使用可选链
const street = user.address?.street ?? "Unknown Street";
const zipCode = user.address?.zipCode ?? "10001";

// 避免使用多层嵌套的条件判断
if (user && user.address && user.address.street) {
  // 这种写法应该避免
}
```

### 禁止行为

- 严禁不使用可选链操作符处理可能为 `null` 或 `undefined` 的值
- 严禁使用 `||` 操作符代替 `??` 操作符提供默认值
- 严禁编写多层嵌套的条件检查
- 严禁在访问对象属性前不进行空值检查

```typescript
// 不使用可选链示例（严禁使用）
const street = user && user.address && user.address.street;
// 应该使用：user.address?.street

const count = input || 0;
// 对于数字类型，应该使用：input ?? 0
```

## 类型工具

### 强制行为

- 必须使用 TypeScript 内置的类型工具（如 `Partial`, `Required`, `Readonly`, `Pick`, `Omit`）
- 必须创建可重用的自定义类型工具
- 必须在复杂类型操作中使用条件类型
- 必须使用映射类型进行批量类型转换

```typescript
// 类型工具示例（必须遵循）
interface Product {
  id: number;
  name: string;
  price: number;
  description: string;
}

// 使用内置类型工具
type ProductUpdate = Partial<Product>;
type RequiredProduct = Required<Product>;

type ProductSummary = Pick<Product, "id" | "name" | "price">;

type ProductWithoutDescription = Omit<Product, "description">;

// 创建自定义类型工具
type Nullable<T> = T | null;
type Maybe<T> = T | undefined;
type Dictionary<T> = Record<string, T>;
```

### 禁止行为

- 严禁不使用 TypeScript 提供的高级类型功能

## 类型导入和导出

### 强制行为

- 必须使用 `import type` 语法导入仅用于类型标注的模块
- 必须使用具名导出而不是默认导出类型
- 必须将相关类型组织在同一文件中
- 必须为共享类型创建专用的类型文件

```typescript
// 类型导入和导出示例（必须遵循）
import type { User, Product } from "../types";
import { fetchData } from "../api";

// 具名导出类型
export interface ApiConfig {
  baseUrl: string;
  timeout: number;
  headers: Record<string, string>;
}

export type RequestMethod = "GET" | "POST" | "PUT" | "DELETE";
```

### 禁止行为

- 严禁不使用 `import type` 导入类型
- 严禁使用默认导出导出类型
- 严禁在多个文件中重复定义相同的类型
- 严禁将类型定义与业务逻辑混合在同一文件中

## 类型文档

### 强制行为

- 必须为公共 API 添加 JSDoc 注释
- 必须为复杂类型添加描述性注释
- 必须使用 `@param` 和 `@returns` 标签记录函数参数和返回值
- 必须使用 `@deprecated` 标签标记弃用的类型或函数

```typescript
// 类型文档示例（必须遵循）
/**
 * 计算两个数字的和
 * @param a 第一个数字
 * @param b 第二个数字
 * @returns 两个数字的和
 */
function add(a: number, b: number): number {
  return a + b;
}

/**
 * 用户信息接口
 * @deprecated 使用 UserProfile 代替
 */
interface User {
  id: number;
  name: string;
}

/**
 * 新的用户资料接口
 */
interface UserProfile {
  id: number;
  fullName: string;
  email: string;
}
```

### 禁止行为

- 严禁不为公共 API 添加 JSDoc 注释
- 严禁使用不清晰或误导性的注释
- 严禁不更新过时的类型文档
- 严禁不标记弃用的类型和函数

## React + TypeScript 规范

### 强制行为

- 必须遵循 <mcfile name="components.md" path="../framework/components.md"></mcfile> 中定义的 React 组件规范
- 必须使用 `React.FC` 或函数声明为 React 组件添加类型
- 必须为组件 props 创建专门的接口
- 必须使用 `React.ReactNode` 表示任意 React 节点
- 必须为事件处理器使用 React 提供的事件类型

### 禁止行为

- 严禁不为 React 组件 props 添加类型
- 严禁不使用 React 提供的事件类型
- 严禁使用 `any` 类型作为组件 props 类型
- 严禁忽略 React Hooks 的类型安全
```

## 状态管理类型

### 强制行为

- 必须为 state 提供明确的类型
- 必须使用联合类型表示状态的不同阶段
- 必须为复杂状态创建专门的类型
- 必须使用 `useReducer` 处理复杂状态逻辑

```typescript
// 状态管理类型示例（必须遵循）
import { useState, useReducer } from "react";

// 使用类型定义状态
const [count, setCount] = useState<number>(0);
const [user, setUser] = useState<User | null>(null);

// 使用联合类型表示状态
interface LoadingState {
  status: "loading";
}
interface SuccessState {
  status: "success";
  data: User[];
}
interface ErrorState {
  status: "error";
  message: string;
}

type AppState = LoadingState | SuccessState | ErrorState;

const [state, dispatch] = useReducer((state: AppState, action: any) => {
  // 状态更新逻辑
});
```

### 禁止行为

- 严禁不为 state 提供类型
- 严禁使用 `any` 类型表示复杂状态
- 严禁不使用联合类型表示状态的不同阶段
- 严禁在状态更新时忽略类型安全

---

所有团队成员必须严格遵守本规则中的强制行为要求，并避免使用所有被禁止的实践。TypeScript 代码必须在整个项目生命周期中保持规范，以提高代码质量和可维护性。
