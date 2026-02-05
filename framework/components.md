# 组件规范

本文件定义了项目的组件开发规范，明确规定项目中必须使用和严禁使用的组件开发方式。

## 组件结构

### 强制行为
- 必须优先使用函数组件和 Hooks
- 组件必须职责单一
- 组件必须有明确的 props 和 state 管理
- 组件文件必须包含组件定义、Props 接口定义和必要的样式导入

```tsx
// 组件结构示例（必须遵循）
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const fetchUser = async () => {
      setIsLoading(true);
      try {
        const data = await fetchUserData(userId);
        setUser(data);
      } catch (error) {
        console.error("Failed to fetch user:", error);
      } finally {
        setIsLoading(false);
      }
    };

    fetchUser();
  }, [userId]);

  if (isLoading) return <LoadingSpinner />;
  if (!user) return <ErrorMessage message="User not found" />;

  return (
    <div className="user-profile">
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

### 禁止行为
- 严禁使用类组件
- 严禁使用生命周期方法
- 严禁使用无状态组件（Stateless Functional Components）的旧写法
- 严禁使用 createClass 创建组件
- 严禁创建过于复杂的组件（职责过多）

## 组件文件组织

### 强制行为
- 对于包含多个相关组件的功能模块，必须使用目录组织
- 组件文件名称必须使用小驼峰命名法
- 组件文件名称不能以数字开头，不能超过 30 个字符
- 组件文件命名必须与组件名称保持一致

```
// 组件目录结构示例（必须遵循）
components/
├── button/
│   ├── index.tsx          # 主组件
│   ├── style.scss         # 组件样式
│   └── types.ts           # 类型定义
└── card/
    ├── index.tsx          # 主组件
    ├── style.scss         # 组件样式
    └── types.ts           # 类型定义
```

### 禁止行为
- 严禁使用无意义的组件名称
- 严禁使用不符合小驼峰命名法的组件名称
- 严禁使用与 HTML 标签冲突的组件名称

## Hooks 使用规范

### 强制行为
- 必须只在函数组件或自定义 Hook 的顶层调用 Hook
- 必须遵循 Hooks 的依赖数组规则（明确指定依赖，避免无限循环）
- 自定义 Hook 必须以 `use` 开头
- 必须为 state 提供明确的类型
- 对于复杂的 state 对象，必须考虑拆分或使用专门的状态管理工具
- 必须清理副作用
- 多个独立的副作用必须使用多个 useEffect

```typescript
// useState 推荐做法（必须遵循）
const [user, setUser] = useState<User | null>(null);
const [count, setCount] = useState<number>(0);

// 不推荐（必须避免）
// const [complexState, setComplexState] = useState({
//   user: null,
//   data: [],
//   loading: false
// });
```

### 禁止行为
- 严禁在条件语句、循环或嵌套函数中调用 Hooks
- 严禁使用错误的依赖数组
- 严禁在自定义 Hook 中使用与 React 内置 Hook 冲突的命名
- 严禁创建没有明确用途的自定义 Hook
- 严禁在渲染函数中直接更新 state

## Props 规范

### 强制行为
- 必须为所有 props 定义明确的 TypeScript 类型
- 可选 props 必须提供默认值
- 必须使用解构赋值获取 props
- props 命名必须语义化，使用小驼峰命名法

### 禁止行为
- 严禁使用无类型的 props
- 严禁使用 any 类型定义 props
- 严禁忽略 props 的默认值
- 严禁在组件内部修改 props

## 状态管理

### 强制行为
- 简单状态必须由组件自身管理
- 复杂或共享状态必须使用 Redux Toolkit 或 React Context API
- 共享状态必须提升到最近的公共祖先组件
- 必须保持状态的不可变性（使用不可变的状态对象和正确的状态更新方式）

### 禁止行为
- 严禁在组件之间直接共享状态
- 严禁过度使用全局状态

## 组件测试

### 强制行为
- 必须遵循 <mcfile name="code-quality.md" path="../others/code-quality.md"></mcfile> 中定义的测试规范
- 必须测试组件的渲染、交互和状态变化
- 必须为组件测试提供适当的 mock 数据

### 禁止行为
- 严禁编写没有测试覆盖的组件

## 性能优化

### 强制行为
- 对于频繁重渲染的组件，必须使用 React.memo 进行优化
- 必须使用 useCallback 优化回调函数
- 必须使用 useMemo 优化计算开销大的值
- 大型组件必须使用 React.lazy 和 Suspense 进行懒加载

### 禁止行为
- 严禁在渲染函数中创建新的函数实例
- 严禁在渲染函数中进行复杂计算
- 严禁忽略 React.memo、useCallback 和 useMemo 的性能优化机会
- 严禁在不必要的情况下使用懒加载

## 可访问性规范

### 强制行为
- 必须优先使用语义化的 HTML 标签
- 必须正确使用 ARIA 属性
- 必须确保组件可聚焦且焦点顺序合理
- 必须确保组件的颜色对比度符合可访问性标准

### 禁止行为
- 严禁使用魔法数字或字符串
- 严禁在组件中混合使用不同的状态管理方式

## 错误处理

### 强制行为
- 必须使用错误边界（Error Boundary）处理组件树中的 JavaScript 错误
- 必须处理网络请求可能出现的错误
- 错误发生时必须向用户提供清晰的反馈
- 错误信息必须记录到控制台或错误跟踪系统

### 禁止行为
- 严禁使用 eval() 或 Function 构造函数
- 严禁直接操作 DOM（必须使用 React 的声明式 API）
- 严禁使用可能导致 XSS 攻击的代码

## 文档和注释

### 强制行为
- 公共组件必须提供清晰的文档说明其用途、props 和用法
- 复杂逻辑必须有清晰的注释说明
- TypeScript 接口和类型定义必须有文档注释
- 组件的重大变更必须记录版本信息

### 禁止行为
- 严禁忽略 ESLint 警告和错误
- 严禁忽略 TypeScript 类型检查错误

## 兼容性规范

### 强制行为
- 必须使用项目技术栈中批准的第三方库
- 必须使用兼容当前 React 版本的代码

### 禁止行为
- 严禁使用已被 React 废弃的 API
- 严禁使用实验性的 React 特性
- 严禁使用未在项目技术栈中批准的第三方库

---

**执行要求**：所有团队成员必须严格遵守本规则中的强制要求，并避免使用所有被禁止的组件实践。组件代码必须通过 ESLint 检查和 TypeScript 类型检查，确保代码质量和一致性。
