# Lanhu to Code

从蓝湖设计稿提取需求并生成前端代码的 Claude Code 插件。

## 功能

- 自动解析蓝湖设计稿页面
- 提取设计信息（颜色、字体、间距等）
- 生成高质量前端代码
- 支持 HTML/CSS、React、Vue 多种框架

## 前置要求

- Chrome MCP Server 已配置并运行
- 浏览器已登录蓝湖账号

## 使用方法

```bash
# 提供蓝湖链接
/lanhu https://lanhuapp.com/web/#/item/project/xxx

# 使用当前浏览器页面
/lanhu

# 指定框架
/lanhu --framework vue
/lanhu --framework html
/lanhu --framework react  # 默认
```

## 安装

```bash
claude plugin add https://github.com/zengxiaoya/lanhu-to-code-plugin.git
```

## 输出内容

1. **需求文档** - 页面功能描述、交互说明、业务逻辑
2. **设计 Token** - 颜色值、字体信息、间距规范、圆角阴影
3. **组件结构** - 页面布局分析、组件拆分建议
4. **代码生成** - 根据选择的框架生成对应代码

## 作者

zengxiaoya (https://github.com/zengxiaoya)
