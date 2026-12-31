# Blog (Hexo)

博客源码位于 `hexo/`，构建后的静态页面输出到 `../blog/`（对应路径 `/blog/`）。

## 常用命令

在本目录（`hexo/`）下执行：

```bash
# 安装依赖（首次）
npm install

# 新建文章
npm run new -- "文章标题"

# 本地预览（默认 http://localhost:4000/blog/）
npm run server

# 构建到 ../blog/
npm run build
```

发布时运行 `npm run build`，然后将 `hexo/source/` 和生成的 `blog/` 一起提交推送即可。
