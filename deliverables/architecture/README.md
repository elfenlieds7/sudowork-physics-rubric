# 通用架构：一份内容源，多个生成视图

唯一内容源是 `local-training.data.json`：两道隐私边界、部署路线、对照实测口径、模块、公开技术依据、职责、权限要求、接口归属与输入输出、图的边及实施顺序。接口在 `interfaces` 中只定义一次；`owner` 指定负责模块，`related` 只建立引用，不复制契约。

`local-training.template.html` 仅维护页面样式与交互，不另写模块／接口事实。`local-training.html` 和 `local-training.mmd` 都由生成器输出，不直接手改。

在仓库根目录运行：

```text
python scripts/build_local_training_page.py --mermaid-js <mermaid.min.js 的本地路径>
```

若使用系统 Chrome，可增加 `--browser <Chrome 可执行文件路径>`；否则使用 Playwright 管理的 Chromium。依赖及 Mermaid 支持文件见 `docs/windows-handoff-20261109.md`。生成器检查模块、组件、API 和实施阶段之间的引用完整性。

当前页面含 11 个模块（含用户控制的密钥服务与私有推理）、6 份接口契约。图内点击、模块索引、详情选择器和实施阶段中的模块引用，都会定位到同一份模块定义；接口引用定位到其 `owner` 模块。模块图只标职责和数据处理。接口用中文说明，设计口径与本地参考实现核对。具体训练工具只在有运行记录的案例里出现。打印时展开全部模块详情。客户页区分个人独占设备和托管环境，并将交付验收条件与普通本地实例的运行记录分开陈述。

发布前核对图中文字、组件实际使用依据、点选／键盘操作、移动端和公开数据检查；按 ShareOne skill 更新原分享的固定提交绑定，不另建链接或改成 main 自动跟随。
