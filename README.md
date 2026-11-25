# iRingo LocationService — 个人备份

这是从我 iPhone 的 Surge 里导出的 iRingo LocationService 模块（v1.0.1，2025-10-24）。原仓库 NSRingo/LocationService 已被作者删除（2026-11-25 实测返回 404），此仓库仅作个人备份，不作分发。

## 备份内容

- `iRingo.LocationService.sgmodule`：模块本体，从手机上原样导出，未改动。
- 本 README。

## 注意：两个脚本文件不在此备份里

模块的 `[Script]` 段引用的两个脚本文件不在本仓库中：

- `response.bundle.js`
- `request.bundle.js`

它们原先托管在已删除仓库的 Release v1.0.1 附件里（`github.com/NSRingo/LocationService/releases/download/v1.0.1/*.bundle.js`），现均已 404；Wayback Machine 上也没有存档。Surge 手机端有缓存副本，但无法通过 MCP 导出。

也就是说：**只凭本仓库无法完整重装此模块**——重装后 Surge 会因下载不到这两个脚本而失效。如日后找回这两个脚本文件，把它们放进本仓库，并把模块里两处 `script-path=` 改成本仓库的 raw 链接，即可恢复使用。

## 其他

- 模块作者：VirgilClyne（NSRingo）。原官网说明页 https://nsringo.github.io/guide/GeoServices/location-service.html 当时仍可访问，但安装链接已失效。
- 备份日期：2026-11-25。备份方式：Surge 6 MCP `get_module` 从手机导出。
- 本仓库为私有，仅作个人备份。
