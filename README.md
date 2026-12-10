# mikrotik-routeros-chr-efi

把 MikroTik RouterOS CHR 原始镜像改造成可 EFI 启动、并且一次构建同时产出**纯 GPT** 与**混合 GPT/MBR** 两种布局的镜像。

成品在 [Releases](https://github.com/Myer921/mikrotik-routeros-chr-efi/releases/latest) 下载。

## 原理

RouterOS chr-7.x 自带 EFI 引导文件，但出厂分区表的第一分区类型是 `ext2` 的文件系统布局，固件认不出来。
把第一分区重新格式化为 `fat` 并原样同步文件后，EFI 就能从它启动。

在这之上做分区表整形，得到两种变体：

| 变体 | 分区表 | 启动方式 | 适用 |
| --- | --- | --- | --- |
| `gpt` | 纯 GPT，p1 类型 `EF00` (EFI System)，p2 保持原类型 | UEFI 专用 | OVMF / 纯 UEFI 的虚拟化平台 |
| `hybrid` | GPT + Hybrid MBR，p1 额外带 `legacy BIOS bootable` 属性，p1/p2 写进 MBR（p1 = `0x83` 且可启动） | UEFI + Legacy BIOS | 老固件、开了 CSM 的环境、物理机 |

两个变体都由同一次流水线构建，产物一起上传到同一个 Release，不用再分两个页面找。

## 下载

每个 Release 包含 **12 个包 + 2 个校验清单**：

```
chr-<版本>-gpt-qcow2.zip      chr-<版本>-hybrid-qcow2.zip
chr-<版本>-gpt-vmdk.zip       chr-<版本>-hybrid-vmdk.zip
chr-<版本>-gpt-vhd.zip        chr-<版本>-hybrid-vhd.zip
chr-<版本>-gpt-vhdx.zip       chr-<版本>-hybrid-vhdx.zip
chr-<版本>-gpt-vdi.zip        chr-<版本>-hybrid-vdi.zip
chr-<版本>-gpt-img.zip        chr-<版本>-hybrid-img.zip
SHA256SUMS-gpt.txt            SHA256SUMS-hybrid.txt
```

格式对应平台：`qcow2` → KVM / Proxmox / Incus，`vmdk` → VMware，`vhd`/`vhdx` → Hyper-V，`vdi` → VirtualBox，`img` → 裸磁盘。

解压后校验（以 gpt 的 qcow2 为例）：

```bash
sha256sum -c SHA256SUMS-gpt.txt --ignore-missing
```

## 构建

推送即部署。往 `master` 推一次，流水线就会：

1. 下载官方 `chr-<版本>.img.zip`，转成 qcow2；
2. 先按变体整形分区表（`gpt` 纯 GPT / `hybrid` GPT + Hybrid MBR）并断言分区表正确（GPT 存在、MBR 形态符合预期、p1 是 `EF00`、hybrid 带 legacy BIOS bootable 属性）。**分区表手术必须排在格式化之前**：GPT 元数据和第一分区头部落在同一个 qcow2 簇里，两个写流交叉会把第一分区头写回成旧的 ext2；
3. 再把第一分区格式化为 FAT、同步原文件；
4. 转出 6 种格式、打包、生成 sha256 清单；
5. 从成品 qcow2 回读一遍再断言一次：第一分区是 FAT、不再带 ext2 超级块、EFI 引导文件在，且 MBR 形态对得上。任何一条不过就直接失败，不会发半成品；
6. 两个变体都成功后，`publish` job 一次性把 12 个包上传到 tag = 版本号的 Release，并标记为 latest。

### 换版本

改 `.github/workflows/build.yml` 里的这一行，推送即可：

```yaml
env:
  ROUTEROS_VERSION: 7.23.8
```

不想改文件也能发版：手动触发 `build` workflow，在 `version` 输入框填版本号（留空则用上面的默认值）。

### 手动触发

```bash
gh workflow run build.yml -f version=7.23.8
gh run watch
```

### 说明

- 只改 `*.md` 的推送不会触发构建（`paths-ignore`）。
- 同一个 tag 重复发布会先清空旧资产再上传，用 `allowUpdates` + `removeArtifacts` 保证幂等；`concurrency` 保证两次推送不会互相踩。
- 历史 tag（`7.22.2_GPT`、`7.18.2_GPT`、`7.15.3` 等）保持原样，旧下载链接继续有效。

## 参考

上游：[alecthw/mikrotik-routeros-chr-efi](https://github.com/alecthw/mikrotik-routeros-chr-efi)

手工做 Hybrid MBR 的 gdisk 交互序列：

```bash
(
echo 2 # use GPT
echo t # change partition code
echo 1 # select first partition
echo 8300 # change code to Linux filesystem 8300
echo r # Recovery/transformation
echo h # Hybrid MBR
echo 1 2 # partitions added to the hybrid MBR
echo n # Place EFI GPT (0xEE) partition first in MBR (good for GRUB)? (Y/N)
echo   # Enter an MBR hex code (default 83)
echo y # Set the bootable flag? (Y/N)
echo   # Enter an MBR hex code (default 83)
echo n # Set the bootable flag? (Y/N)
echo n # Unused partition space(s) found. Use one to protect more partitions? (Y/N)
echo w # write changes to disk
echo y # confirm
) | sudo -E gdisk /dev/nbd1
```
