# Windows 11 2026 年更新故障排查手册

持续追踪 Windows 11 重大更新引发的故障及解决方案。

---

## 当前活跃问题（2026 年 3-5 月）

### 1. 文件资源管理器崩溃（KB5079473 / KB5086672）

**影响版本：** Windows 11 25H2 (Build 26200.8117+)

**症状：**
- 点击图片、文档、OneDrive 文件夹无反应
- 右键菜单无法弹出
- 开始菜单搜索结果为空
- Feedback Hub 打不开

**根本原因：** 微软确认是 2026 年 3 月累积更新引入的 bug，影响文件资源管理器的 Shell 扩展。

**解决方案（按推荐顺序）：**

1. **卸载问题更新（最彻底）**
   - 设置 → Windows 更新 → 更新历史 → 卸载更新
   - 找到 KB5079473 或 KB5086672 → 卸载
   - 重启后暂停更新 7-14 天等微软修复

2. **重启文件资源管理器（临时缓解）**
   - Ctrl+Shift+Esc 打开任务管理器
   - 找到 Windows 资源管理器 → 右键 → 重新启动

3. **Clean Boot 排查 Shell 扩展冲突**
   - Win+R → `msconfig` → 服务 → 隐藏 Microsoft 服务 → 全部禁用
   - 重启。如果问题消失，逐个启用第三方服务排查

4. **SFC/DISM 修复**
   ```cmd
   sfc /scannow
   DISM /Online /Cleanup-Image /RestoreHealth
   ```

---

### 2. 联网认证失败 "需要互联网连接"（KB5079473 附带问题）

**症状：**
- 已联网但系统提示"您需要互联网连接才能执行此操作"
- Teams、OneDrive、Edge、Office、Copilot 全部无法登录
- 仅浏览器可访问网页

**解决方案：**

1. **安装紧急补丁 KB5085516（推荐）**
   - 微软 2026 年 3 月 21 日发布，专门修复此问题
   - 设置 → Windows 更新 → 检查更新

2. **重置网络栈（如果补丁解决不了）**
   ```cmd
   netsh winsock reset
   netsh int ip reset
   ipconfig /release
   ipconfig /renew
   ```

3. **检查日期和时间**
   - TLS 证书验证依赖系统时间
   - 设置 → 时间和语言 → 确认自动时间同步已开启

---

### 3. KB5074109 黑屏+Outlook 崩溃（2026 年 1 月）

**症状：**
- 桌面间歇性黑屏 1-2 秒
- Outlook Classic 崩溃后无法重启
- 睡眠模式下电源未真正关闭
- 远程桌面认证错误 0x80080005

**解决方案：**

1. **黑屏修复（NVIDIA 用户）**
   - 更新显卡驱动到最新版（NVIDIA 555.85+ / AMD 24.3.1+）
   - 或在设置 → 系统 → 屏幕 → 图形中关闭"硬件加速 GPU 调度"

2. **Outlook 修复（仅 POP 账户受影响）**
   - 添加 `DisableTurboMode` 注册表键值（微软建议）
   - 或切换到 IMAP/Exchange 协议

3. **远程桌面修复**
   - Win+R → `secpol.msc` → 本地策略 → 安全选项
   - 找到"网络访问: 不允许存储网络身份验证的密码和凭据" → 设为"已禁用"

4. **微软官方回退建议**
   - 如果影响严重，微软建议卸载 KB5074109 并暂停更新

---

### 4. 远程桌面多显示器问题（KB5083769 / KB5082052）

**症状：**
- 多台显示器缩放比例不同时，RDP 警告窗口文字重叠
- 按钮被隐藏，无法点击

**解决方案：**
- 将所有显示器设为相同缩放比例（临时方案）
- 或使用 Tab 键在 RDP 对话框中切换焦点
- 等待微软后续更新修复

---

### 5. Windows 聚焦锁屏不更新图片

**症状：**
- 锁屏壁纸固定在某一帧，不再更新

**解决方案：**
- 设置 → 个性化 → 锁屏 → 将背景改为"图片" → 应用 → 再切回"Windows 聚焦"
- 或使用 Microsoft Store 中的 Dynamic Theme 应用替代

---

## 通用排查工具包

| 工具 | 命令 | 用途 |
|------|------|------|
| SFC 扫描 | `sfc /scannow` | 修复系统文件损坏 |
| DISM 修复 | `DISM /Online /Cleanup-Image /RestoreHealth` | 修复系统映像 |
| 网络重置 | `netsh winsock reset` | 重置网络堆栈 |
| 磁盘检查 | `chkdsk C: /f` | 扫描磁盘错误 |
| 更新重置 | 设置 → 系统 → 恢复 → 修复 Windows 更新问题 | 自动诊断更新故障 |

---

## 预防措施

1. **延迟功能更新 60 天** — 设置 → Windows 更新 → 高级选项 → 选择"非安全更新延迟 60 天"
2. **创建系统还原点** — 每次安装更新前手动创建
3. **关注微软已知问题列表** — https://learn.microsoft.com/en-us/windows/release-health/

---

## 相关资源

- [Windows 11 隐私深度解析](https://github.com/3612hdu/windows-privacy-guide) — 了解你的数据流向
- [微软 Windows 版本健康状况](https://learn.microsoft.com/en-us/windows/release-health/) — 官方已知问题

---

## 协议

CC0 — 可任意转载、修改。
