# LuoshuiOS 洛水 · manifest

基于 [RisingOS-Revived/android](https://github.com/RisingOS-Revived/android) 的 `seventeen-qpr2` 分支（RisingOS 9.1 CinnamonBun · Android 17 QPR2）fork。
仅适配 Redmi Turbo 4 / POCO X7 Pro（`rodin`），个人自用。

## 用法

```bash
repo init -u https://github.com/luozhu403-ui/luoshuios -b seventeen-qpr2 --git-lfs
repo sync -c --no-clone-bundle --optimized-fetch --prune --force-sync -j$(nproc)
```

## 相对 RisingOS-Revived/android 的改动

- 新增 `snippets/luoshui-rodin.xml`：rodin 的 7 个设备仓库（全部指向 `github.com/luozhu403-ui` 下的 fork）
- `default.xml`：末尾追加 `<include name="snippets/luoshui-rodin.xml" />`
- 其余内容与 RisingOS-Revived/android @ seventeen-qpr2 相同

## 已 fork 的仓库

| 路径 | 仓库 | 分支 |
|---|---|---|
| device/xiaomi/rodin | luozhu403-ui/android_device_xiaomi_rodin | 17.0 |
| device/xiaomi/rodin-kernel | luozhu403-ui/android_kernel_xiaomi_rodin | 17.0 |
| vendor/xiaomi/rodin | luozhu403-ui/vendor_xiaomi_rodin | lineage-24.0 |
| hardware/mediatek | luozhu403-ui/android_hardware_mediatek | lineage-24.0 |
| hardware/xiaomi | luozhu403-ui/android_hardware_xiaomi | lineage-24.0 |
| vendor/mediatek/ims | luozhu403-ui/android_vendor_mediatek_ims | lineage-24.0 |
| device/mediatek/sepolicy_vndr | luozhu403-ui/device_mediatek_sepolicy_vndr | lineage-24.0 |

## 构建

```bash
source build/envsetup.sh
lunch luoshui_rodin-user
m bacon
```

（把 `luoshui_rodin.mk` 放进 `device/xiaomi/rodin/`，并在 `AndroidProducts.mk` 里加一行）
