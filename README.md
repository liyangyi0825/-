# 毕业论文智能总结

上传 PDF 论文，AI 自动生成结构化摘要。

## 功能

- 上传 PDF 文件，自动提取文本
- 调用智谱 AI 生成六大维度总结：论文题目与作者、研究背景与问题、研究方法、核心论点与主要发现、结论与贡献、关键词
- 一键复制分析结果
- API Key 保存在服务端环境变量，前端不可见

## 部署到 Vercel

### 方法一：通过 GitHub 一键部署

1. 将本项目推送到 GitHub 仓库
2. 登录 [Vercel](https://vercel.com)，点击 **Add New Project**
3. 选择 **Import Git Repository**，选中你的仓库
4. 点击 **Deploy** 完成部署

### 方法二：Vercel CLI 部署

```bash
npm i -g vercel
cd my-thesis-summary
vercel
```

## 配置环境变量

部署后，在 Vercel 后台设置 API Key：

1. 进入项目 → **Settings** → **Environment Variables**
2. 添加变量：
   - Name: `ZHIPU_API_KEY`
   - Value: 你的智谱 AI API Key（在 [open.bigmodel.cn](https://open.bigmodel.cn) 获取）
3. 选择所有环境（Production / Preview / Development）
4. 点击 **Save**
5. 回到 **Deployments**，点击最新部署旁的 **...** → **Redeploy** 使环境变量生效

## 本地开发

```bash
npm i -g vercel
vercel dev
```

访问 `http://localhost:3000`，同样需要先在 Vercel 后台设置好 `ZHIPU_API_KEY`，或在项目根目录创建 `.env.local`：

```
ZHIPU_API_KEY=你的key
```

## 项目结构

```
my-thesis-summary/
├── api/
│   └── summarize.js   # Vercel Serverless Function，调用智谱 API
├── index.html          # 前端页面
├── vercel.json         # 路由配置
└── README.md
```
