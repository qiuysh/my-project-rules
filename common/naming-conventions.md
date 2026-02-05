# 命名规范

## 变量命名

### 强制行为

- 所有变量（包括 `let`、`const`）必须使用小驼峰命名法（lowerCamelCase）
- 变量名必须清晰表达其用途和内容
- 除非在循环或非常简短的函数中，必须避免使用单字母变量名
- 布尔类型变量必须以 `is`、`has`、`can`、`should` 等前缀开头

```typescript
// 变量命名示例（必须遵循）
const userName = "John Doe";
const itemCount = 10;
const isLoading = false;
const hasAccess = true;
const canSubmit = true;
```

### 禁止行为

- 严禁混用不同的命名风格（如小驼峰和大驼峰）
- 严禁使用不具描述性的单字母变量名（除非在循环中）
- 严禁使用拼音或拼音首字母缩写作为变量名
- 严禁使用不相关或误导性的名称

```typescript
// 不规范的命名示例（严禁使用）
const x = 10; // 单字母变量名
const getUserInfo = (yonghuzhanghao) => {
  // 使用拼音
  // 实现代码
};
const name = "John"; // 不具描述性的名称
```

## 函数命名

### 强制行为

- 所有函数必须使用小驼峰命名法（lowerCamelCase）
- 函数名必须是动词或动词短语，清晰表达其功能
- 异步函数可以使用 `async` 前缀或 `Async` 后缀标识
- 回调函数可以使用 `on` 前缀或 `Handler` 后缀标识

```typescript
// 函数命名示例（必须遵循）
function calculateTotal(items) {
  // 实现代码
}

async function fetchUserData(userId) {
  // 异步实现代码
}

function handleSubmit(event) {
  // 事件处理代码
}

function validateEmail(email) {
  // 验证逻辑
}
```

### 禁止行为

- 严禁使用名词作为函数名
- 严禁使用不清晰的动词（如 `do`, `process`, `handle` 等）
- 严禁在函数名中使用特殊字符或数字
- 严禁使用大小写不规范的函数名

## 类和组件命名

### 强制行为

- 所有类和 React 组件必须使用大驼峰命名法（PascalCase）
- 类名必须是名词或名词短语，清晰表达其职责
- 组件名必须与文件同名
- 基础组件可以使用 `Base` 前缀

```typescript
// 类和组件命名示例（必须遵循）
class UserService {
  // 类实现
}

class ShoppingCart {
  // 类实现
}

const Button = (props) => {
  // 组件实现
};

const UserProfile = ({ user }) => {
  // 组件实现
};
```

### 禁止行为

- 严禁使用小驼峰命名法命名类和组件
- 严禁使用动词作为类和组件名
- 严禁使用不相关或通用的名称（如 `Manager`, `Service` 等）
- 严禁使用非 ASCII 字符命名类和组件

## 类型和接口命名

### 强制行为

- 所有类型和接口必须使用大驼峰命名法（PascalCase）
- 接口名可以使用 `I` 前缀（可选）
- 类型别名可以使用清晰的名词或名词短语
- 联合类型可以使用 `Or` 连接不同类型

```typescript
// 类型和接口命名示例（必须遵循）
interface User {
  id: number;
  name: string;
  email: string;
}

// 或带 I 前缀
interface IProduct {
  id: string;
  price: number;
  category: string;
}

type Status = "idle" | "loading" | "success" | "error";
type Nullable<T> = T | null;
type StringOrNumber = string | number;
```

### 禁止行为

- 严禁使用小驼峰命名法命名类型和接口
- 严禁使用不具描述性的名称
- 严禁在类型名中使用特殊字符
- 严禁创建与已有类型冲突的名称

## 常量命名

### 强制行为

- 全局常量必须使用全大写字母，单词之间用下划线分隔（UPPER_SNAKE_CASE）
- 模块内常量可以使用小驼峰命名法
- 枚举常量必须使用全大写字母，单词之间用下划线分隔
- 常量名必须清晰表达其值的含义

```typescript
// 常量命名示例（必须遵循）
// 全局常量
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = "https://api.example.com";
const DEFAULT_TIMEOUT = 30000;

// 模块内常量
const defaultSettings = {
  theme: "light",
  language: "en",
};

// 枚举
enum HTTP_STATUS_CODE {
  OK = 200,
  BAD_REQUEST = 400,
  UNAUTHORIZED = 401,
  NOT_FOUND = 404,
  INTERNAL_SERVER_ERROR = 500,
}
```

### 禁止行为

- 严禁使用小驼峰命名法命名全局常量
- 严禁使用非全大写字母命名枚举值
- 严禁使用不具描述性的常量名
- 严禁在常量名中使用特殊字符

## 文件名和目录名

### 强制行为

- 组件文件必须使用大驼峰命名法（PascalCase）
- 非组件文件必须使用小驼峰命名法（lowerCamelCase）
- 目录名必须使用小驼峰命名法或连字符分隔（kebab-case）
- 功能模块目录必须使用描述性名称

```
// 文件名示例（必须遵循）
// 组件文件
Button.tsx
UserProfile.tsx

// 非组件文件
authService.ts
dataUtils.ts

// 目录名示例
components/
  button/
    Button.tsx
    buttonStyles.ts
  userProfile/
    UserProfile.tsx

services/
  api/
    userApi.ts
    productApi.ts
  utils/
    validationUtils.ts
```

### 禁止行为

- 严禁使用全大写字母命名文件
- 严禁混用不同的文件命名风格
- 严禁使用不具描述性的目录名
- 严禁在文件名中使用特殊字符（除了 `-` 和 `_`）

## 参数和返回值命名

### 强制行为

- 函数参数必须使用小驼峰命名法
- 参数名必须清晰表达其用途
- 返回值如果是对象，属性必须使用小驼峰命名法
- 回调函数参数可以使用 `callback` 或更具描述性的名称

```typescript
// 参数和返回值命名示例（必须遵循）
function createUser(userData, options = {}) {
  // 实现代码
  return {
    userId: generatedId,
    createdTime: new Date(),
  };
}

function processOrder(orderDetails, callback) {
  // 处理逻辑
  callback({ success: true, orderId: "ORD-123" });
}
```

### 禁止行为

- 严禁使用不具描述性的参数名
- 严禁使用与函数内部变量冲突的参数名
- 严禁返回值的属性命名不规范
- 严禁使用 `data`, `result` 等不具描述性的返回值变量名

```typescript
// 不规范的参数和返回值命名示例（严禁使用）
function processData(x, y) {
  // 参数名不具描述性
  const data = { z: x + y }; // 返回值变量名不具描述性
  return data;
}
```

## 私有成员命名

### 强制行为

- 类的私有成员变量可以使用下划线前缀（`_`）标识
- 私有方法必须使用小驼峰命名法
- 私有属性和方法必须在类的定义中明确标识
- 私有成员的命名必须清晰表达其用途

```typescript
// 私有成员命名示例（必须遵循）
class UserManager {
  private _currentUser;
  private _isAuthenticated;

  constructor() {
    this._currentUser = null;
    this._isAuthenticated = false;
  }

  private _validateCredentials(username, password) {
    // 验证逻辑
  }

  public login(username, password) {
    if (this._validateCredentials(username, password)) {
      // 登录逻辑
    }
  }
}
```

### 禁止行为

- 严禁使用不以下划线开头的私有成员命名
- 严禁将公共成员命名为下划线开头
- 严禁私有成员命名不具描述性
- 严禁在非私有成员中使用下划线前缀

## 数据库和 API 命名

### 强制行为

- 数据库表名必须使用小写字母，单词之间用下划线分隔（snake_case）
- 数据库字段名必须使用小写字母，单词之间用下划线分隔
- API 端点必须使用小写字母，单词之间用连字符分隔（kebab-case）
- API 查询参数必须使用小驼峰命名法

```
// 数据库和API命名示例（必须遵循）
// 数据库表名
users
products
order_items

// 数据库字段名
user_id
first_name
last_login

// API端点
/api/users
/api/products/search
/api/orders/{orderId}

// API查询参数
/api/products?categoryId=123&sortBy=price&ascending=true
```

### 禁止行为

- 严禁使用大驼峰命名法命名数据库表和字段
- 严禁使用下划线分隔命名 API 端点
- 严禁使用不具描述性的数据库表名和字段名
- 严禁 API 端点命名与 HTTP 方法不一致

## 状态管理命名

### 强制行为

- Redux store 中的状态切片名称必须使用小驼峰命名法
- Action 类型必须使用全大写字母，单词之间用下划线分隔
- Action 创建函数必须使用小驼峰命名法
- Selector 函数必须使用小驼峰命名法

```typescript
// 状态管理命名示例（必须遵循）
// Redux slice
const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
  },
});

// Action 类型
const USER_LOGIN = "user/LOGIN";
const USER_LOGOUT = "user/LOGOUT";

// Action 创建函数
export const loginUser = (userData) => ({ type: USER_LOGIN, payload: userData });

export const selectCurrentUser = (state) => state.user.currentUser;
```

### 禁止行为

- 严禁使用保留字作为变量名
- 严禁使用与内置函数或对象同名的变量名
- 严禁使用不同的命名规范表示相同的概念
- 严禁在项目中不遵循一致的命名约定

---

所有团队成员必须严格遵守本规则中的强制行为要求，并避免使用所有被禁止的实践。命名必须在整个项目生命周期中保持规范，以提高代码的可读性和可维护性。
