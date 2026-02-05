# 项目结构规范

## 目录结构概述

### 强制行为

- 项目必须采用模块化的目录结构组织代码
- 代码必须按照功能、类型或领域进行分类存放
- 核心业务逻辑与辅助工具必须分离存放
- 所有源代码必须放置在 `src` 目录下

### 禁止行为

- 严禁不按功能或类型组织代码
- 严禁将不同职责的文件混合存放在同一目录
- 严禁创建过深的目录层级（一般不超过 4-5 层）
- 严禁使用非描述性的目录名称

## 根目录文件规范

### 强制行为

- 项目根目录必须包含 README.md 文件，提供项目介绍和使用说明
- 必须包含 package.json 文件，定义项目依赖和脚本
- 必须包含 tsconfig.json 文件，配置 TypeScript 编译选项
- 必须包含 .gitignore 文件，指定需要忽略的文件和目录
- 必须包含 .trae 目录，存放项目规则和配置文件

### 禁止行为

- 严禁不遵循命名规范的文件命名
- 严禁使用非 ASCII 字符命名文件
- 严禁使用空格或特殊字符（除了 `-` 和 `_`）命名文件
- 严禁使用过长或过于复杂的文件名

## 源代码目录结构

### 强制行为

- 源代码必须放置在 `src` 目录下
- `src` 目录下必须包含 `components`、`services`、`utils` 等核心目录
- 功能模块必须组织在独立的子目录中
- 每个目录必须有明确的职责划分

```
src/
  components/        # React 组件
  services/          # API 服务和业务逻辑
  utils/             # 工具函数
  hooks/             # 自定义 React Hooks
  context/           # React Context
  types/             # TypeScript 类型定义
  assets/            # 静态资源
  pages/             # 页面组件
  App.tsx            # 应用入口组件
  main.tsx           # 程序入口文件
```

### 禁止行为

- 严禁在项目中创建无意义的空目录
- 严禁不遵循项目已有的结构约定
- 严禁不进行代码组织的重构和优化
- 严禁不随项目发展调整目录结构

## 组件文件组织

### 强制行为

- 每个组件必须拥有自己的文件夹，命名为组件的大驼峰名称
- 组件的主文件必须与组件同名（如 Button.tsx）
- 组件相关的样式文件必须使用与组件相同的名称，后缀为 .module.css 或 .scss
- 组件的类型定义可以放在独立的 types.ts 文件中
- 复杂组件可以将子组件放在其目录下的 components 子目录中

```
components/
  Button/
    Button.tsx            # 组件主文件
    Button.module.css     # 组件样式
    Button.test.tsx       # 组件测试
    Button.types.ts       # 组件类型定义
    components/           # 子组件
      ButtonIcon.tsx
      ButtonLabel.tsx
  UserProfile/
    UserProfile.tsx
    UserProfile.module.css
    UserProfile.test.tsx
```

### 禁止行为

- 严禁将多个组件放在同一个文件中
- 严禁不使用组件文件夹组织相关文件
- 严禁将组件的样式和逻辑混合在同一文件中
- 严禁不遵循组件命名约定

## 服务文件组织

### 强制行为

- API 服务必须组织在 `services/api` 目录下
- 每个 API 端点集合必须有对应的服务文件
- 数据处理服务必须组织在 `services/data` 目录下
- 服务文件必须按照功能模块进行分组
- 服务文件必须导出明确的函数接口

```
services/
  api/
    userApi.ts            # 用户相关 API
    productApi.ts         # 产品相关 API
    orderApi.ts           # 订单相关 API
  data/
    userDataProcessor.ts  # 用户数据处理
    productDataProcessor.ts # 产品数据处理
  authService.ts          # 认证服务
  httpService.ts          # HTTP 通用服务
```

### 禁止行为

- 严禁将 API 调用逻辑散落在组件中
- 严禁不按功能模块分组服务文件
- 严禁在服务文件中包含 UI 相关逻辑
- 严禁不遵循服务命名约定

## 工具函数组织

### 强制行为

- 通用工具函数必须组织在 `utils` 目录下
- 工具函数必须按照功能类型进行分组
- 每个工具文件必须导出单一职责的函数
- 工具函数必须提供类型定义
- 工具函数必须包含清晰的注释

```
utils/
  validationUtils.ts      # 验证工具
  dateUtils.ts            # 日期工具
  stringUtils.ts          # 字符串工具
  numberUtils.ts          # 数字工具
  arrayUtils.ts           # 数组工具
  objectUtils.ts          # 对象工具
  fileUtils.ts            # 文件处理工具
```

### 禁止行为

- 严禁创建功能重复的工具函数
- 严禁将业务逻辑放在工具函数中
- 严禁创建过大的工具文件
- 严禁不遵循工具函数命名约定

## 类型定义组织

### 强制行为

- 共享的 TypeScript 类型定义必须放在 `types` 目录下
- 类型定义必须按照模块或功能进行分组
- 每个类型定义文件必须导出相关的接口和类型
- 类型定义必须具有描述性的名称
- 组件的 Props 类型可以定义在组件文件内或单独的类型文件中

```
types/
  userTypes.ts            # 用户相关类型
  productTypes.ts         # 产品相关类型
  orderTypes.ts           # 订单相关类型
  apiTypes.ts             # API 响应类型
  commonTypes.ts          # 通用类型
```

### 禁止行为

- 严禁创建过多冗余的类型定义
- 严禁在多个地方重复定义相同的类型
- 严禁不遵循类型命名约定
- 严禁不提供必要的类型文档

## 静态资源组织

### 强制行为

- 静态资源（图片、图标、字体等）必须放在 `assets` 目录下
- 资源必须按照类型进行分类存放
- 图片资源必须使用适当的格式（jpg、png、svg 等）
- 资源文件必须有描述性的名称
- 大型静态资源应考虑使用 CDN 或按需加载

```
assets/
  images/
    logo.png
    background.jpg
    user-placeholder.svg
  icons/
    search.svg
    menu.svg
    notification.svg
  fonts/
    roboto/
    inter/
  styles/
    variables.scss
    reset.css
```

### 禁止行为

- 严禁将静态资源直接放在源代码目录下
- 严禁不按类型分类存放静态资源
- 严禁使用过大的静态资源文件
- 严禁不优化静态资源

## 页面和路由组织

### 强制行为

- 页面组件必须放在 `pages` 目录下
- 每个页面必须有自己的文件夹，与路由路径对应
- 页面组件必须包含相关的业务逻辑
- 路由配置必须放在专门的路由文件中
- 路由必须与页面组件对应

```
pages/
  HomePage/
    HomePage.tsx
    HomePage.module.css
  LoginPage/
    LoginPage.tsx
    LoginPage.module.css
  ProductPage/
    ProductPage.tsx
    ProductPage.module.css
    components/
      ProductGallery.tsx
      ProductDetails.tsx
  UserPage/
    UserPage.tsx
    UserPage.module.css
```

### 禁止行为

- 严禁不按页面功能组织页面组件
- 严禁在页面组件中包含与页面不直接相关的逻辑
- 严禁创建过多嵌套的页面组件
- 严禁不遵循路由配置规范

## 测试文件组织

### 强制行为

- 测试文件必须与被测试文件放在同一目录下
- 测试文件必须使用 `.test.ts`、`.spec.ts` 或 `.test.tsx`、`.spec.tsx` 后缀
- 测试必须按照测试类型（单元测试、集成测试、E2E 测试）进行组织
- 测试文件必须包含足够的测试用例
- 测试文件名必须与被测试文件一致

```
// 测试文件示例
components/
  Button/
    Button.tsx
    Button.test.tsx

services/
  api/
    userApi.ts
    userApi.test.ts

utils/
  validationUtils.ts
  validationUtils.test.ts
```

### 禁止行为

- 严禁不编写测试文件
- 严禁将测试逻辑与业务逻辑混合
- 严禁测试文件与被测试文件分离存放
- 严禁不遵循测试命名约定

---

所有团队成员必须严格遵守本规则中的强制行为要求，并避免使用所有被禁止的实践。项目结构必须在整个项目生命周期中保持规范，以提高代码的可读性、可维护性和可扩展性。
