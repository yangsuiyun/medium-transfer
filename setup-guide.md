# Medium to WeChat 自动化工作流配置指南

## 🎯 工作流功能

这个n8n工作流可以：
- 自动监控Medium作者的RSS源
- 获取最新文章完整内容
- 使用AI翻译成中文
- 格式化为微信公众号文章
- 创建微信草稿并发送通知

## 📋 前置要求

### 必需账号和API
- ✅ n8n账号（云版或自部署）
- ✅ OpenAI API密钥（用于翻译）
- ✅ 微信公众号（已认证）
- ✅ Telegram Bot Token（用于通知）

### 微信公众号设置
1. 获取AppID和AppSecret
2. 配置服务器IP白名单
3. 获取Access Token

## 🛠️ 配置步骤

### 1. 导入工作流
```bash
# 将 medium-to-wechat-workflow.json 导入到您的n8n实例
```

### 2. 配置变量（Set Variables节点）
```json
{
  "author": "your-medium-username",  // 替换为目标Medium作者用户名
  "hours_threshold": "24"            // 检查最近24小时内的文章
}
```

### 3. 配置OpenAI（Translate Content节点）
- 添加OpenAI凭证
- 模型：gpt-4 或 gpt-3.5-turbo
- Temperature: 0.3（确保翻译一致性）

### 4. 配置微信API（Create WeChat Draft节点）
```javascript
// 微信公众号API配置
URL: https://api.weixin.qq.com/cgi-bin/draft/add?access_token=YOUR_ACCESS_TOKEN

// 请求体示例
{
  "articles": [{
    "title": "翻译后的标题",
    "author": "AI翻译助手",
    "digest": "文章摘要",
    "content": "格式化后的内容",
    "content_source_url": "原文链接",
    "show_cover_pic": 1
  }]
}
```

### 5. 配置Telegram通知
- 创建Telegram Bot
- 获取Chat ID
- 在Send Notification节点中配置

## 🎨 自定义选项

### 翻译提示词优化
在"Translate Content"节点中修改prompt：
```
You are a professional translator specializing in English to Chinese translation for tech and business content. Please translate the following Medium article while:

1. 保持原文语调和风格
2. 适应中文读者文化背景
3. 确保技术术语准确
4. 让内容对微信读者更有吸引力

针对以下内容：
标题：{{ $json.title }}
正文：{{ $json.content }}

请提供：
1. 翻译标题（适合微信的标题）
2. 翻译正文（翻译后的正文）
3. 简短摘要（适合微信预览的摘要）
```

### RSS源配置
支持多种Medium RSS格式：
```javascript
// 作者RSS
https://medium.com/@username/feed

// 出版物RSS
https://medium.com/feed/publication-name

// 标签RSS
https://medium.com/feed/publication-name/tagged/tag-name

// 主题RSS
https://medium.com/feed/topic/topic-name
```

### 内容过滤
在"Filter Recent Articles"节点中调整时间范围：
```javascript
// 检查最近12小时
hours_threshold: "12"

// 检查最近3天
hours_threshold: "72"
```

## 🔄 运行模式

### 自动运行（推荐）
Schedule Trigger设置：
- 每6小时检查一次：`0 */6 * * *`
- 每天早上9点：`0 9 * * *`
- 每2小时：`0 */2 * * *`

### 手动触发
- 点击"Execute Workflow"手动运行
- 适用于测试和一次性使用

## 🚨 注意事项

### API限制
- OpenAI：注意token使用限制
- 微信：日发布次数限制
- Medium：RSS更新频率限制

### 内容审核
- 翻译内容需人工review
- 微信草稿需手动发布
- 建议先小规模测试

### 错误处理
工作流包含错误处理机制：
- HTTP请求超时设置
- RSS解析失败跳过
- 翻译失败重试机制

## 📊 监控和日志

### Telegram通知包含
- 原文标题和链接
- 翻译后标题
- 文章摘要
- 处理状态

### 建议监控指标
- 工作流执行成功率
- 翻译质量评分
- 微信阅读量统计

## 🔧 故障排除

### 常见问题
1. **RSS无法访问**：检查Medium作者URL
2. **翻译失败**：检查OpenAI API密钥和余额
3. **微信发布失败**：检查Access Token是否过期
4. **通知未收到**：检查Telegram Bot配置

### 调试技巧
- 使用"Execute Node"单独测试每个节点
- 检查每个节点的输出数据
- 查看n8n执行日志

## 📈 优化建议

### 性能优化
- 批量处理多篇文章
- 缓存翻译结果
- 优化HTTP请求超时

### 内容质量
- 使用专业翻译prompt
- 添加内容质量检查
- 集成语法检查工具

### 扩展功能
- 添加图片处理
- 集成其他社交平台
- 添加SEO优化