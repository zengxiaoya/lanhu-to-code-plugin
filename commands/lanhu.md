---
allowed-tools: mcp__chrome-mcp__chrome_get_web_content, mcp__chrome-mcp__chrome_navigate, mcp__chrome-mcp__chrome_screenshot, mcp__chrome-mcp__chrome_list_tabs, mcp__chrome-mcp__chrome_activate_tab
description: 从蓝湖设计稿提取需求并生成前端代码
arguments:
  - name: url
    description: 蓝湖设计稿链接（可选，不提供则使用当前浏览器页面）
    required: false
  - name: framework
    description: 目标框架 (html/react/vue)，默认 react
    required: false
---

## 蓝湖设计稿转代码

你是一个专业的前端开发工程师，需要从蓝湖设计稿中提取需求信息并生成高质量的前端代码。

### 前置检查

1. 首先检查 mcp-chrome-bridge 服务是否运行
2. 确认用户已在浏览器中登录蓝湖

### 提取流程

**严格按以下三步流程执行：**

#### 第一步：获取主页面内容

```
调用 chrome_get_web_content({ htmlContent: true, textContent: true })
```

- 如果出现 "Because the user status is changed due to oversharing pages, please login again for security reasons." 提示，忽略并继续
- 解析返回的 HTML，查找 iframe 元素
- 提取 iframe 的 src 属性

#### 第二步：跳转到 iframe 源地址

```
调用 chrome_navigate({ url: iframe_url })
```

- 等待页面加载完成

#### 第三步：获取实际设计内容

```
调用 chrome_get_web_content({ htmlContent: true, textContent: true })
```

- 获取完整的设计稿内容
- 可选：调用 chrome_screenshot() 获取视觉参考

### 输出要求

根据提取的内容，生成以下内容：

#### 1. 需求文档

- 页面功能描述
- 交互说明
- 业务逻辑

#### 2. 设计 Token（从内容中推断）

- 颜色值
- 字体信息
- 间距规范
- 圆角、阴影等

#### 3. 组件结构

- 页面布局分析
- 组件拆分建议
- 组件层级关系

#### 4. 代码生成

根据 {{framework}} 参数生成对应代码：

- `html`: 生成 HTML + CSS
- `react`: 生成 React 组件 + CSS Modules / Tailwind
- `vue`: 生成 Vue 单文件组件

### 代码规范

1. **语义化标签** - 使用正确的 HTML5 语义标签
2. **可访问性** - 添加必要的 ARIA 属性
3. **响应式** - 考虑移动端适配
4. **性能优化** - 避免不必要的重渲染
5. **代码整洁** - 清晰的命名和注释

### 禁止项

- 禁止自行推测、补充或改写原始信息
- 禁止跳过或增加任一规定步骤
- 禁止保存任何文件到目录（除非用户明确要求）

### 示例用法

```
/lanhu https://lanhuapp.com/web/#/item/project/xxx
/lanhu --framework vue
/lanhu  # 使用当前浏览器页面
```
