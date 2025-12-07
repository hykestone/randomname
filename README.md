# 随机点名系统

一个基于Web的3D随机点名系统，使用Three.js实现3D球体展示姓名，支持Excel导入和不重复随机选择功能。

## 功能特点

- 🎯 **3D球体展示**：姓名显示在3D球体表面，可旋转查看
- 📊 **Excel导入**：支持从Excel文件导入姓名列表
- 🎲 **智能随机选择**：确保每个人都被抽到一次后，才能让之前被抽到的再抽到
- 📝 **抽取记录**：记录每次抽取的结果，可随时查看
- 🎨 **科技风格UI**：现代化的界面设计，流畅的动画效果
- 📱 **响应式设计**：适配不同屏幕尺寸

## 快速开始

### 在线体验

直接打开 `index.html` 文件即可在浏览器中运行。

### 本地开发

1. 克隆仓库：
    ```bash
    git clone https://github.com/your-username/random-name-picker.git
    ```

2. 进入项目目录：
    ```bash
    cd random-name-picker
    ```

3. 使用任何静态文件服务器启动：
    ```bash
    # 使用Python
    python -m http.server 8000
    
    # 或使用Node.js (需要安装http-server)
    npx http-server
    ```

4. 在浏览器中访问 `http://localhost:8000`

## 使用说明

1. 点击"导入Excel"按钮上传包含姓名的Excel文件
2. 确保Excel文件中包含名为"姓名"的列
3. 点击"开始点名"按钮进行随机点名
4. 鼠标可拖动旋转3D球体，滚轮可缩放视图
5. 点击"抽取记录"按钮查看历史抽取结果

## 技术栈

- HTML5
- CSS3 (Tailwind CSS)
- JavaScript
- Three.js - 3D渲染
- SheetJS - Excel文件处理

## 项目结构

```
random-name-picker/
├── index.html          # 主页面文件
└── README.md           # 项目说明文档
```

## 浏览器兼容性

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 许可证

MIT License