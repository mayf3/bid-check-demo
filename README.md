# 标书一致性检查演示

[打开演示](https://mayf3.github.io/bid-check-demo/) 查看检查步骤和示例报告。这个静态页面不接收标书，页面上的按钮会前往外部服务。

页面只在 [blog 的源目录](https://github.com/mayf3/blog/tree/master/static/bid-check-demo/) 维护，[问题反馈](https://github.com/mayf3/blog/issues)也集中在那里。本仓保留原网址，从 `main` 根目录发布。当前副本对应 [blog 提交 `e6ad698`](https://github.com/mayf3/blog/blob/e6ad6988aae48ae92c784452dc97bf427f8a38a1/static/bid-check-demo/index.html)。

## 同步与撤回

将两个仓库干净检出到同一父目录。在 `blog` 中选定已合入 `master` 且验证通过的提交，从其根目录用 Python 3.10 或更新版本核对副本。

```sh
git rev-parse HEAD
cp static/bid-check-demo/index.html ../bid-check-demo/index.html
python3 -IB tools/check_demos.py --mirror bid-check-demo ../bid-check-demo
```

看到“bid-check-demo 通过”后，在本仓更新上方的完整提交链接，保留 `.nojekyll`，提交同步变更。发布后核对本仓的 Pages 构建记录和原网址。

同步失败时保留上次可用版本。需要撤回时，回退本仓对应的同步变更，用上个已验证的博客提交重跑校验，再核对发布结果。
