# 键盘失灵缓解方案

Xiaomi Book Pro 14 2026 在 Linux 下存在键盘失灵问题，具体表现为:

- 开机 / 休眠恢复后发生
- 仅 Fn 键有作用, Capslock 无作用，且灯不亮
- 其余按键均无作用

具体原因是: 键盘在 Linux 下被 `i8042` 驱动接管，然而 Linux 驱动仅通过 command byte 的 KBDDIS 位控制键盘启用，不会发送 0xAE（Enable Keyboard Interface）命令，然而小米 EC 固不响应 command byte 方式，需要显式 0xAE 命令。

## 修复方法

注意：Evernight Vista 44.0.1 及更高版本已修复此问题，无需再使用以下内核参数。

对于旧版本固件，通过内核参数让 `i8042` / `atkbd` 驱动跳过会让 EC 进入失灵状态的初始化命令序列：

| 参数 | 作用 |
|:--:|:--|
| `i8042.nopnp` | 不通过 ACPI PnP 探测 PS/2 控制器，直接使用传统的 `0x60` / `0x64` 端口 |
| `i8042.dumbkbd=1` | 将键盘视为“哑”设备，驱动只读取数据而不向键盘发送控制命令，避免键盘被置于 EC 无法恢复的禁用状态 |

编辑 `/etc/default/grub`，在 `GRUB_CMDLINE_LINUX` 中追加这两个参数：

```bash
GRUB_CMDLINE_LINUX="... i8042.nopnp i8042.dumbkbd=1"
```

对于使用 BLS 启动项的发行版（如 Fedora，`GRUB_ENABLE_BLSCFG=true`），还需用 `grubby` 将参数应用到已安装的内核：

```bash
sudo grubby --update-kernel=ALL --args="i8042.nopnp i8042.dumbkbd=1"
```

其他发行版则重新生成 GRUB 配置：

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

重启后参数生效，开机和休眠唤醒后键盘均可正常工作。

注意：`i8042.dumbkbd=1` 会让内核不再向键盘发送命令，因此 CapsLock 等键盘 LED 将不受内核控制。

## 替代方案: 手动端口写入

如果不便重启，或不想修改内核参数，也可以在键盘失灵后手动发送 0xAE 到端口 0x64 + 0xF4 到端口 0x60 激活内置键盘。

两个端口作用如下:

| 端口 | 用途 |
|:--:|:--:|
| `0x64` | PS/2 控制器命令端口 |
| `0x60` | PS/2 控制器数据端口 |

需要向两个端口发送命令，重新启用键盘：

1. **启用键盘接口**：向命令端口 `0x64` 写入 `0xAE`（Enable Keyboard Interface），使 PS/2 控制器重新开启键盘通道
2. **启用按键扫描**：向数据端口 `0x60` 写入 `0xF4`（Enable Scanning），通知键盘开始扫描按键输入

可以使用 Python 脚本实现：

```python
#!/usr/bin/env python3
import os, time

fd = os.open("/dev/port", os.O_RDWR)

# 0xAE: Enable Keyboard Interface
os.lseek(fd, 0x64, os.SEEK_SET)
os.write(fd, bytes([0xAE]))
time.sleep(0.1)

# 0xF4: Enable Scanning
os.lseek(fd, 0x60, os.SEEK_SET)
os.write(fd, bytes([0xF4]))
time.sleep(0.1)

os.close(fd)
print("Keyboard re-enabled.")
```

使用方式：

```bash
sudo python3 fix-keyboard.py
```

## 注意事项

- 以上方案均为临时缓解措施，只有通过小米更新 EC 固件或者 Linux 上游更新驱动代码才能彻底解决
- 手动端口写入方案需要 root 权限才能访问 `/dev/port`
- 如果内核未启用 `/dev/port`，需要确保内核配置中 `CONFIG_DEVPORT=y`
