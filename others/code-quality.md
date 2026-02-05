# 代码质量规范

本文件定义了项目的代码质量保障规则，采用强制和禁止二分法，明确规定项目中必须遵循和严禁使用的代码质量实践。

## 代码质量保障体系

### 强制行为

- **静态分析**：必须使用 ESLint 进行静态代码分析
- **类型检查**：必须使用 TypeScript 编译器进行类型检查
- **格式化**：必须使用 Prettier 进行代码格式化
- **自动化测试**：必须使用 Jest 进行自动化测试

### 禁止行为

- 严禁忽略 ESLint 错误（使用 `// eslint-disable-next-line`）
- 严禁忽略 TypeScript 编译错误（使用 `// @ts-ignore` 或 `// @ts-expect-error`）
- 严禁跳过或禁用 CI/CD 流程中的代码质量检查
- 严禁提交未通过代码质量检查的代码

## 核心规范引用

### 强制行为

- **命名规范**：必须遵循 <mcfile name="naming-conventions.md" path="../common/naming-conventions.md"></mcfile> 中定义的命名规范
- **React 组件**：必须遵循 <mcfile name="components.md" path="../framework/components.md"></mcfile> 中定义的组件规范
- **TypeScript**：必须遵循 <mcfile name="typescript.md" path="../language/typescript.md"></mcfile> 中定义的 TypeScript 规范
- **样式**：必须遵循 <mcfile name="styles.md" path="../framework/styles.md"></mcfile> 中定义的样式规范

### 禁止行为

- 严禁不遵循项目已定义的核心规范

## ESLint 配置与规则

### 强制行为

- **配置文件**：必须使用项目根目录下的 `.eslintrc.js` 配置文件
- **规则优先级**：项目特定 ESLint 规则必须覆盖基础规则
- **自动修复**：必须定期运行 `eslint --fix` 命令修复可自动修复的问题
- **IDE 集成**：所有开发人员的 IDE 必须集成 ESLint 插件
- **单引号**：必须使用单引号而非双引号
- **箭头函数**：必须使用箭头函数代替 function 表达式
- **变量声明**：必须使用 `const` 优先于 `let`
- **类型检查**：必须使用 `@typescript-eslint/parser` 进行 TypeScript 代码检查
- **禁止 `any` 类型**：必须避免使用 `any` 类型
- **分号**：必须省略分号
- **空行**：必须在代码块之间添加适当的空行
- **导入顺序**：必须按照特定顺序组织导入语句（外部库、内部模块、样式）

```typescript
// ESLint 配置示例（必须遵循）
module.exports = {
  root: true,
  parser: "@typescript-eslint/parser",
  plugins: ["@typescript-eslint", "react", "prettier"],
  extends: [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:prettier/recommended",
  ],
  rules: {
    // 强制使用单引号
    quotes: ["error", "single"],
    // 强制使用 const
    "prefer-const": "error",
    // 强制使用箭头函数
    "prefer-arrow-callback": "error",
    // 禁止使用 any 类型
    "@typescript-eslint/no-explicit-any": "error",
    // 省略分号
    semi: ["error", "never"],
  },
};
```

### 禁止行为

- 严禁不使用 ESLint 进行代码检查
- 严禁自定义 ESLint 规则绕过项目规范
- 严禁不修复 ESLint 检测到的错误

## Prettier 格式化规范

### 强制行为

- **配置文件**：必须使用项目根目录下的 `.prettierrc` 配置文件
- **与 ESLint 集成**：必须使用 `eslint-config-prettier` 和 `eslint-plugin-prettier` 集成 Prettier 与 ESLint
- **自动格式化**：必须启用 IDE 的保存时自动格式化功能
- **提交前格式化**：必须使用 husky 和 lint-staged 在提交前运行 Prettier
- **缩进**：必须使用 2 个空格进行缩进
- **行宽**：必须限制单行代码宽度为 100 个字符
- **引号**：必须使用单引号
- **分号**：必须省略分号
- **尾随逗号**：必须使用尾随逗号
- **括号间距**：必须在括号内侧添加空格
- **箭头函数括号**：单个参数的箭头函数必须省略括号

```json
// Prettier 配置示例（必须遵循）
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "trailingComma": "es5",
  "arrowParens": "avoid",
  "bracketSpacing": true,
  "endOfLine": "lf"
}
```

### 禁止行为

- 严禁使用制表符进行缩进
- 严禁使用双引号（除非字符串中包含单引号）
- 严禁在行尾添加分号
- 严禁在代码块之间不添加空行
- 严禁超过指定的行宽限制

## TypeScript 编译器配置

### 强制行为

- **配置文件**：必须使用项目根目录下的 `tsconfig.json` 配置文件
- **严格模式**：必须启用 TypeScript 严格模式
- **类型检查**：必须确保所有 TypeScript 编译错误得到解决
- **编译选项**：必须遵循项目定义的编译选项
- **严格模式**：必须设置 `strict: true`
- **无隐式 any**：必须设置 `noImplicitAny: true`
- **严格的 null 检查**：必须设置 `strictNullChecks: true`
- **严格的函数类型**：必须设置 `strictFunctionTypes: true`
- **严格的绑定调用**：必须设置 `strictBindCallApply: true`
- **严格的属性初始化**：必须设置 `strictPropertyInitialization: true`
- **无隐式返回**：必须设置 `noImplicitReturns: true`
- **无隐式 this**：必须设置 `noImplicitThis: true`

```json
// TypeScript 配置示例（必须遵循）
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitReturns": true,
    "noImplicitThis": true,
    "alwaysStrict": true
  }
}
```

### 禁止行为

- 严禁将 `strict` 配置设为 `false`
- 严禁将 `noImplicitAny` 配置设为 `false`
- 严禁将 `strictNullChecks` 配置设为 `false`
- 严禁在项目中关闭必要的 TypeScript 检查选项
- 严禁使用 `any` 类型（除非有充分理由）
- 严禁使用 `as any` 类型断言绕过类型检查
- 严禁使用 `!` 非空断言（除非确定值不为 null 或 undefined）
- 严禁忽略 TypeScript 的严格空检查
- 严禁使用隐式的类型转换

## 测试规范

### 强制行为

- **测试框架**：必须使用 Jest 作为测试框架
- **组件测试**：必须使用 React Testing Library 进行组件测试
- **测试覆盖率**：核心业务逻辑的测试覆盖率必须达到 80% 以上
- **测试文件位置**：测试文件必须与源代码文件放在同一目录下，以 `.test.ts` 或 `.test.tsx` 结尾
- **测试命名**：测试函数名称必须清晰描述测试的内容
- **测试独立性**：每个测试必须相互独立，不能依赖于其他测试的状态

```typescript
// 测试示例（必须遵循）
import { render, screen, fireEvent } from "@testing-library/react";
import Button from "./Button";

describe("Button Component", () => {
  test("renders with children", () => {
    render(<Button onClick={() => {}}>Click me</Button>);
    expect(screen.getByText("Click me")).toBeInTheDocument();
  });

  test("calls onClick when clicked", () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    fireEvent.click(screen.getByText("Click me"));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### 禁止行为

- 严禁提交没有测试覆盖的新功能
- 严禁提交降低测试覆盖率的代码更改
- 严禁编写只通过但没有实际测试效果的测试
- 严禁在测试中使用 `skip` 或 `only` 标记
- 严禁在测试中硬编码预期值（必须使用常量或配置）
- 严禁编写没有测试覆盖的组件
- 严禁提交未完成或有已知缺陷的组件代码

## 代码审查流程

### 强制行为

- **审查标准**：代码审查必须遵循本规范中定义的所有规则
- **审查流程**：所有代码变更必须经过至少一名团队成员的审查
- **审查工具**：必须使用 GitLab 或 GitHub 的代码审查功能
- **审查时间**：审查必须在代码提交后的 24 小时内完成
- **审查反馈**：审查反馈必须具体、清晰且有建设性
- **问题修复**：代码中的所有审查问题必须在代码合并前得到修复

### 禁止行为

- 严禁提交未经代码审查的代码
- 严禁忽视代码审查中的反馈和建议
- 严禁在代码审查中进行无意义的讨论
- 严禁在代码审查中拖延时间
- 严禁在代码审查中使用不专业的语言或态度

## 持续集成和持续部署

### 强制行为

- **CI/CD 流程**：必须使用 GitLab CI/CD 或 GitHub Actions 实现持续集成和持续部署
- **自动检查**：CI 流程必须自动运行 ESLint、TypeScript 和测试
- **构建验证**：CI 流程必须验证代码是否能够成功构建
- **部署策略**：CD 流程必须采用渐进式部署策略

### 禁止行为

- 严禁跳过或禁用 CI/CD 流程中的代码质量检查

## 代码注释规范

### 强制行为

- **注释格式**：必须使用 JSDoc 格式为函数、类和接口添加文档注释
- **复杂逻辑**：复杂逻辑必须有清晰的注释说明
- **关键决策**：代码中的关键决策必须有注释说明决策理由
- **TODO 注释**：未完成的功能必须使用 TODO 注释标记
- **废弃代码**：废弃的代码必须使用 DEPRECATED 注释标记

```typescript
/**
 * 计算两个数字的和
 * @param a 第一个数字
 * @param b 第二个数字
 * @returns 两个数字的和
 */
function add(a: number, b: number): number {
  return a + b;
}

// TODO: 添加错误处理
// DEPRECATED: 该函数将在下个版本中移除，请使用新的 addNumbers 函数
```

### 禁止行为

- 严禁不为公共 API 添加 JSDoc 注释
- 严禁使用不清晰或误导性的注释
- 严禁不更新过时的类型文档
- 严禁不标记弃用的类型和函数

## 文档生成

### 强制行为

- **文档工具**：必须使用 TypeDoc 或类似工具生成 API 文档
- **文档内容**：API 文档必须包含函数签名、参数说明、返回值说明和示例代码
- **文档更新**：文档必须与代码同步更新
- **文档发布**：文档必须定期发布到可访问的位置

### 禁止行为

- 严禁不生成或不更新项目文档

---

**执行要求**：所有团队成员必须严格遵守本规则中的强制要求，并避免使用所有被禁止的代码质量实践。代码必须通过所有代码质量工具的检查，确保代码质量和一致性。
