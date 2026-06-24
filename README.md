# 🎬 Persona Ratings Demo / 人格评分演示

> A data-driven demo showcasing how personality-based segmentation (MBTI/Zodiac) can unlock deeper audience insights beyond traditional average ratings.  
> 一个数据驱动的演示项目，展示如何通过人格画像（MBTI/星座）细分，挖掘超越传统平均分的深度用户洞察。

---

## ✨ Key Features / 核心功能

- **Multi‑Dimensional Statistics** / **多维统计**  
  Mean, Median, Mode, Standard Deviation, Histogram – all in one view.  
  同时展示平均分、中位数、众数、标准差和评分分布直方图。

- **Persona Filters** / **人格筛选**  
  Filter ratings by MBTI type or Zodiac sign with one click.  
  一键按 MBTI 或星座筛选评分，查看特定人群的偏好。

- **Visual Comparisons** / **可视化对比**  
  Side‑by‑side boxplot/histogram comparisons between different user groups.  
  并排对比不同群体的评分分布（箱线图/直方图），直观呈现分歧。

- **Controversy Detection** / **争议探测**  
  Highlight movies where mean and median diverge significantly, indicating polarized opinions.  
  自动标记平均分与中位数差异较大的作品，帮助识别“两极分化”争议片。

---

## 🎯 Business Value / 商业价值

| Challenge / 挑战 | Solution / 解决方案 |
| :--- | :--- |
| **Generic recommendations** / 推荐算法同质化 | Show "Top rated by INTJ" personalized lists to boost CTR. / 向不同人格用户展示“INTJ高分榜”等个性化榜单，提升点击率。 |
| **Wasted marketing spend** / 营销费用浪费 | Identify core audience personas for targeted campaigns, reducing acquisition cost. / 精准定位作品的核心受众画像，节省 30% 以上投放成本。 |
| **Rating credibility** / 评分公信力下降 | Use median alongside mean to resist review bombing and restore trust. / 引入中位数评分，有效抵抗恶意刷分，维护平台公信力。 |

---

## 🛠 Tech Stack / 技术栈

- **Frontend** / 前端：Vue 3 + Vite  
- **Visualization** / 可视化：ECharts  
- **Data** / 数据：Static mock data (no backend required for demo) / 静态模拟数据（演示无需后端）  
- **Deployment** / 部署：GitHub Pages / Vercel

---

## 🚀 Quick Start / 快速启动

```bash
# Clone / 克隆仓库
git clone https://github.com/your-username/persona-ratings-demo.git
cd persona-ratings-demo

# Install dependencies / 安装依赖
npm install

# Run dev server / 启动开发服务
npm run dev

## Directory Structure / 目录结构
persona-ratings-demo/          # 这就是你的唯一仓库
├── backend/                   # Spring Boot (IDEA 打开这个子目录)
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
├── frontend/                  # React + Vite (VS Code 打开这个子目录)
│   ├── src/
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.ts
├── k8s/                       # 你的运维主场
│   ├── backend-deployment.yaml
│   ├── frontend-deployment.yaml
│   └── ingress.yaml
├── docker-compose.yml         # 本地一键启动
└── README.md                  # 双语版项目说明
