# 大文件（local-bigfile）

让 dsh-go 用上超过 200 MB 的文件。

## 为什么

dsh-go 的附件单文件上限是 200 MB，而且是在 App 客户端拦的，插件改不了。
这个插件换个走法：文件留在手机上（或工作区里），插件只把它的**路径**写进输入框，
助手用 bash 直接读，文件多大都行（实测 1.9 GB 的安装包也能读）。

## 安装

```sh
# 把解压出来的 local-bigfile 目录放到宿主机的插件目录
mv local-bigfile "${DSH_HOME:-$HOME/.dsh}/dsh-go/plugins/"
# 装进当前 profile（手机本机引擎用的是 web）
dsh plugin --profile web add "${DSH_HOME:-$HOME/.dsh}/dsh-go/plugins/local-bigfile"
```

装完即生效。改了 `lib/` 里的代码后，要在 App 的 `设置 → 引擎` 重启一次引擎。

卸载：

```sh
dsh plugin --profile web remove local-bigfile
```

要求：dsh-go 桥接 0.4.0 以上（协议 v1），App 1.3+ 支持面板。

## 使用

1. 点输入框上方的胶囊 **「大文件」**；加号面板、「全部功能」里也有同一个面板。
2. 面板按大小列出 100 MB 以上的文件，带所在目录（几个下载目录里的同名文件能分清）。
3. 点一个文件：路径和大小写进输入框（**不会自动发送**）；也可以直接在面板里填路径。
4. 发送后，助手按这个路径处理。

## 扫描范围

- `/sdcard`（只看根目录）、`/sdcard/Download`、`/sdcard/Documents`、`/sdcard/DCIM`、
  `/sdcard/Movies`、`/sdcard/Pictures`，以及当前工作区（`$DSH_WORKSPACE` 或 `~/workspace`）。
- 只看 ≥ 100 MB，按大小排序取前 12 个；结果缓存 1 分钟，面板里有「重新扫描」。
- 隐藏目录、`Android/`、`node_modules/` 等跳过；单次扫描最多 2 万个目录项、9 秒。

## 限制

- 只对**手机本机引擎**有效：远程主机看不到 `/sdcard`，那种情况要先把文件放进工作区，
  面板也会扫工作区，并会提示「这台主机看不到手机存储」。
- 附件本身仍然受 200 MB 限制；这个插件是把文件绕过附件使用，不是提高上限。

## 结构

| 文件 | 作用 |
|---|---|
| `package.json` | npm 包信息 + `dshGo` 清单（胶囊、加号工具、面板） |
| `cordis.patch.yml` | 把插件插进宿主组合 |
| `lib/index.js` | 扫描、数据推送、面板视图和点按处理 |
