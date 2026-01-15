## ⚙️ 环境配置（Git + Python）
### 1. Git 环境配置
确保本地安装Git并完成基础配置（首次使用必做）：
```bash
# 安装Git后，配置用户名和邮箱（与GitHub账号一致）
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub绑定邮箱"
# 验证配置是否生效
git config --list
```

### 2. Python 环境配置
确保本地安装Python（3.8+ 版本），并验证环境：
```bash
# Windows 检查Python版本
python --version
# Mac/Linux 检查Python版本
python3 --version
# 无需额外安装依赖（脚本仅使用Python内置库）
```

### 3. 关键配置检查
1. 项目根目录的 `auto_update_and_push.py` 中，确认分支为 `main`：
   ```python
   ["git", "push", "origin", "main"]  # 若分支为master，改为master
   ```
2. `push.bat` 无需额外配置，放在项目根目录即可运行。

## ❓ 常见问题
### Q1：运行脚本/bat提示「Git拉取冲突」？
- 原因：本地版本与GitHub远程版本不一致；
- 解决：手动执行 `git pull origin main` 拉取远程代码，解决冲突后再运行脚本/bat。

### Q2：logo.svg 显示空白/GitHub提示「Invalid image source」？
- 原因：SVG文件包含重复根标签 `<svg>` 或Git冲突标记；
- 解决：删除SVG文件中重复的代码块/冲突标记（仅保留一个 `<svg>` 根标签），保存后重新推送。

### Q3：Python脚本提示「找不到generate-icon-list.py」？
- 原因：脚本路径配置错误；
- 解决：修改 `auto_update_and_push.py` 中 `JSON_UPDATE_SCRIPT_PATH` 为正确路径（如 `./generate-icon-list.py`）。

### Q4：推送失败提示「网络错误」？
- 检查网络是否能访问GitHub；
- 确认Git已配置正确的账号信息（用户名/邮箱）；
- Windows用户可尝试以管理员身份运行bat/终端。

### Q5：终端提示「cd: 没有那个文件或目录」（Mac）/「系统找不到指定路径」（Windows）？
- 原因：输入的仓库路径错误（如拼写错误、文件夹位置变动）；
- 解决：通过访达/文件管理器确认仓库准确路径，重新执行cd命令，或使用「直接开终端」的方式。