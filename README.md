# 知途 (zhitu)

为大学生点亮职业方向的灯 —— 智能求职准备平台

## 功能模块

| 模块 | 描述 |
|------|------|
| 职业测评 | 通过科学测评发现你的职业方向和优势 |
| JD 解读 | 智能解析岗位要求，提取关键技能 |
| 匹配分析 | 对比能力差距，制定提升计划 |
| 简历优化 | AI 驱动的简历诊断与优化建议 |

## 技术栈

- **框架**: Next.js 14 (App Router)
- **语言**: TypeScript
- **样式**: Tailwind CSS
- **动画**: Framer Motion
- **图表**: Recharts
- **存储**: IndexedDB (客户端持久化)
- **AI**: 火山引擎 Doubao API

## 开始使用

```bash
# 安装依赖
npm install

# 开发模式
npm run dev

# 构建生产版本
npm run build

# 启动生产服务
npm run start
```

## 部署

支持 Zeabur 一键部署，配置见 `zeabur.json`。

环境变量：

- `ARK_API_KEY` - 火山引擎 API Key
- `NEXT_PUBLIC_SUPABASE_URL` - Supabase URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Supabase Anon Key

## 项目结构

```
src/
├── app/                    # Next.js App Router 页面
│   ├── page.tsx           # 首页/仪表盘
│   ├── assessment/         # 职业测评
│   ├── jd-decoder/         # JD 解读
│   ├── match/              # 匹配分析
│   ├── resume/             # 简历优化
│   └── profile/            # 个人中心
├── components/            # React 组件
│   ├── assessment/
│   ├── jd-decode/
│   ├── match/
│   └── profile/
├── lib/                    # 工具库
│   ├── journey/           # 用户旅程进度
│   ├── match-score/       # 匹配评分
│   ├── resume/            # 简历解析
│   └── storage/           # IndexedDB 封装
└── types/                 # TypeScript 类型
```

## License

MIT
