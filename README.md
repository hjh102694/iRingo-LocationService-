# iRingo LocationService — 个人备份

这是从我 iPhone 的 Surge 里导出的 iRingo LocationService 模块（v1.0.1，2025-10-24）。原仓库 NSRingo/LocationService 已被作者删除（2026-11-25 实测返回 404），此仓库仅作个人备份，不作分发。

## 备份内容

- `iRingo.LocationService.sgmodule`：模块本体，从手机上导出，仅把三处 `script-path=` 由已删除的原仓库链接改成本仓库 raw 链接，其余原样（原版见 git 历史首次提交）。
- `response.bundle.js`、`request.bundle.js`：模块引用的两个脚本文件，v1.0.1 原版（见下）。
- 本 README。

## 脚本文件已找回（2026-11-25）

两个脚本文件已从第三方镜像仓库找回，是 v1.0.1 的原版发布件（非重建）：

- 来源：`https://github.com/BOBOLAOSHIV587/Rules`（`JS/iRingo/LocationService/JS/` 目录，该仓库镜像了 iRingo 各模块的文件）
- `response.bundle.js`：461,792 字节，SHA-256 `c3cbe06b7dc684d35c69018c732abd5ed67e4c63a31badeb7fa63fd81dd42284`
- `request.bundle.js`：459,760 字节，SHA-256 `7d5485f6420b8505e7636423a04bfd75bdded10e37b9f667cf958b6f5711658d`
- 核对：两个文件开头的 banner 均为 `Version: 1.0.1`、`Date: 2025/10/24 16:48:40`（与 v1.0.1 tag 提交 2025-10-24 16:47:52 吻合，为 CI 构建后 48 秒的发布件）；`node --check` 语法校验通过；内容含 GeoCountryCode、`gspe1-ssl.ls.apple.com/pep/gcc`、AutoNavi Dispatcher 的 GEOPD protobuf 编解码（`PlaceRequest`/`PlaceResponse`、`fromBinary`/`toBinary`、`ISO_3166`、`REVERSE_GEOCODING`），与 LocationService 的功能一致，不是 Siri/Maps 的同名 bundle。

**已改好，可直接重装**：模块本体里的三处 `script-path=`（两处 response、一处 request）已改成本仓库的 raw 链接（`https://raw.githubusercontent.com/hjh102694/iRingo-LocationService-/main/`），直接安装本仓库的模块即可，Surge 能下载到这两个脚本。

## 其他

- 模块作者：VirgilClyne（NSRingo）。原官网说明页 https://nsringo.github.io/guide/GeoServices/location-service.html 当时仍可访问，但安装链接已失效。
- 备份日期：2026-11-25。备份方式：Surge 6 MCP `get_module` 从手机导出。
- 本仓库为私有，仅作个人备份。
