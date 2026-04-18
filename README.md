---
name: go-cr
description: Comprehensive Go code quality evaluation with four-dimensional scoring (readability, maintainability, testability, extensibility). Use when users ask to "evaluate this code", "review code quality", "assess maintainability", or provide code improvement suggestions for Go code. Supports evaluation of functions, methods, code snippets, or entire files. Provides detailed scoring (1-10), issue identification, prioritized improvement suggestions, and refactored code examples.
---

# Go Code Reviewer

Evaluate Go code quality across four dimensions with detailed analysis, concrete improvement suggestions, and refactored examples.

## Install

**Claude Code Plugin (recommended)**

From within Claude Code, first add the marketplace:
```
/plugin marketplace add gopherhiro/go-cr
```

Then install the plugin:
```
/plugin install go-cr@go-marketplace
```

This installs the Code Reviewer as a Claude Code plugin, making the skill available across all your projects.

## Evaluation Workflow

When a user requests code evaluation (e.g., "evaluate this code", "review this function"), follow this workflow:

### 1. Identify Scope

Determine what is being evaluated:
- **Function/method**: Single function or method
- **Code snippet**: Selected lines of code
- **File**: Entire .go file

### 2. Load Evaluation Standards

Read the appropriate reference files based on the evaluation needs:
- **Always read**: [references/quality-standards.md](references/quality-standards.md) - Four-dimensional scoring criteria
- **Always read**: [references/common-issues.md](references/common-issues.md) - Go-specific issue checklist
- **If needed**: [references/design-patterns.md](references/design-patterns.md) - When code involves design patterns or architecture
- **If needed**: [references/performance-guide.md](references/performance-guide.md) - When performance is a concern

### 3. Perform Systematic Analysis

Analyze the code across four dimensions:

**Readability (1-10)**:
- Naming clarity (variables, functions, types)
- Code structure and organization
- Comments and documentation
- Formatting consistency

**Maintainability (1-10)**:
- Code complexity (cyclomatic complexity, nesting depth)
- Function/method length
- Dependencies and coupling
- Error handling patterns

**Testability (1-10)**:
- Function design (pure functions, side effects)
- Dependency injection
- Interface usage
- Mock-ability

**Extensibility (1-10)**:
- Design patterns usage
- Abstraction levels
- SOLID principles adherence
- API design (public vs private)

### 4. Generate Evaluation Report

Produce a structured report with this exact format:

```markdown
# Go 代码质量评估报告

## 📊 综合评分

| 维度 | 评分 | 等级 |
|------|------|------|
| 可读性 (Readability) | X/10 | [优秀/良好/中等/需改进] |
| 可维护性 (Maintainability) | X/10 | [优秀/良好/中等/需改进] |
| 可测试性 (Testability) | X/10 | [优秀/良好/中等/需改进] |
| 可扩展性 (Extensibility) | X/10 | [优秀/良好/中等/需改进] |

**总体评分**: X.X/10

## 🔍 具体问题列表

### 高优先级 (Critical)
1. **[问题类型]**: 具体问题描述
   - 位置: `文件名:行号` 或 `函数名`
   - 影响: 说明影响范围和严重性

### 中优先级 (Important)
2. **[问题类型]**: 具体问题描述
   - 位置: 定位信息
   - 影响: 影响说明

### 低优先级 (Nice to Have)
3. **[问题类型]**: 具体问题描述
   - 位置: 定位信息
   - 影响: 影响说明

## 💡 改进建议（按优先级排序）

### 1. [建议标题] (优先级: 高/中/低)

**问题**: 当前存在的问题

**改进方向**: 具体的改进方法

**预期效果**: 改进后的好处

**重构示例**:

```go
// 改进前
[原代码]

// 改进后
[重构代码]
```

### 2. [下一个建议]
...

## 📋 设计模式建议

[如果适用] 建议使用的 Go 设计模式或需要避免的反模式

## ⚡ 性能考虑

[如果适用] 性能相关的问题和优化建议

## ✅ 总结

- **优点**: 列出代码的优点
- **主要改进方向**: 2-3 个最重要的改进点
- **下一步行动**: 优先处理的事项
```

### 5. Reference Examples

For report format reference, see [references/evaluation-examples.md](references/evaluation-examples.md) which contains 2-3 complete evaluation examples.

## Scoring Guidelines

Use these general thresholds when assigning scores:

- **9-10**: Exceptional - Industry best practices, exemplary code
- **7-8**: Good - Minor improvements possible, solid code
- **5-6**: Acceptable - Several improvements needed, functional code
- **3-4**: Needs Work - Significant issues, requires refactoring
- **1-2**: Poor - Major problems, difficult to maintain

## Important Notes

- **Be specific**: Always reference exact line numbers, function names, or code patterns
- **Be constructive**: Focus on improvements, not just criticism
- **Prioritize**: Not all issues are equal - categorize by impact
- **Show examples**: Provide concrete refactored code, not just descriptions
- **Context matters**: Consider the code's purpose and constraints
- **Go idioms**: Prefer Go-specific patterns and conventions

## References

This skill includes detailed reference documentation:

- **[quality-standards.md](references/quality-standards.md)**: Detailed scoring criteria for all four dimensions
- **[common-issues.md](references/common-issues.md)**: Comprehensive checklist of Go code issues
- **[design-patterns.md](references/design-patterns.md)**: Go design patterns and anti-patterns
- **[performance-guide.md](references/performance-guide.md)**: Go performance best practices
- **[evaluation-examples.md](references/evaluation-examples.md)**: Complete evaluation report examples
