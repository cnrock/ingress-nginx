# NGINX 1.30.7 → 1.30.9 安全升级（cnrock fork）

日期：2026-12-13。状态：**已构建并发布（2026-12-14）**——镜像
`cnrock/ingress-nginx-base:1.30.9` 与 `cnrock/ingress-nginx-controller:1.30.9`
（amd64）已推 Docker Hub，chart 4.15.1-cnrock.3 已发布到 Helm repo，
分支已合并 fork main。

## 为什么升

1.30.7 之后上游发了两个安全版本，共 7 个 CVE：

- **1.30.8（2026-11-23）**：CVE-2026-132779，`ssl_early_data` 开启时客户端可
  造成 CPU 过载；另有一个 SSL 后端连接 CPU 占用 bugfix。
- **1.30.9（2026-12-09）**：6 个安全修复，全部 Medium（CVSS 3.1 4.4–6.5），
  无 RCE：5 个 worker 崩溃（DoS）、1 个内存泄露。

来源：https://nginx.org/en/CHANGES-1.30

## 对本镜像的实际可达性

| CVE | 触发条件 | 本镜像 |
|---|---|---|
| CVE-2026-141128 | TLS 1.3 连接转 keepalive 时有 pending write，worker 段错误（CVSS 6.5） | **默认可达**：ingress 默认开 TLS 1.3。无 workaround，只能升级 |
| CVE-2026-137663 | 丢弃请求体时创建子请求（auth_request/mirror/SSI/addition）UAF | 模块已编入；仅当用了 auth-url 等注解时可达 |
| CVE-2026-132779 | `ssl_early_data` 开启 | 默认关；开了 ssl-early-data 才可达 |
| CVE-2026-141132 | `underscores_in_headers on` + FastCGI/SCGI/uWSGI | scgi/uwsgi 已 `--without`，ingress 不走 FastCGI，实际不可达 |
| CVE-2026-141133 | root/alias 由含空字符的变量拼出且 `$document_root` 回给客户端 | ingress 的 root 是静态路径，不可达 |
| CVE-2026-141135 | HTTP/3 + OCSP stapling/`ssl_ocsp` UAF | v3 模块编入但模板默认不开 QUIC 监听，不可达 |
| CVE-2026-141138 | `mp4` 指令处理特制 mp4 | mp4 模块未编入，不可达 |

## 已验证（2026-12-13 本地实测）

- 官方 tarball `nginx-1.30.9.tar.gz` sha256：
  `ac9d2bdee6da1f98e12eedf25775048dab2ca2253a4979f54f0402eaaf414039`
- 现有 34 个补丁按 build.sh 的顺序（.txt 用 -p0、其余 -p1）全部干净打到
  1.30.9 源码上，零 reject，**补丁无需重新生成**（与 1.27.1→1.30.7 那次不同）。

## 本分支改动

- `images/nginx/rootfs/build.sh`：`NGINX_VERSION` 1.30.7 → 1.30.9，
  tarball sha256 同步更新。
- `images/nginx/TAG`：v2.3.0 → v2.3.1。
- 第三方模块版本全部不动（与上次策略一致）。

## 待确认后执行

1. 构建 base 镜像（`images/nginx/rootfs`）→ `cnrock/ingress-nginx-base:1.30.9`
2. `TAG=v1.15.1-nginx1.30.9 NGINX_BASE=... make image` 构建 controller
   → `cnrock/ingress-nginx-controller:1.30.9`
3. 推 Docker Hub（注意：2026-11-19 在聊天里贴过的 PAT 应已吊销，
   推送需新凭据，经安全入口提供，不要贴聊天）
4. Chart 升 4.15.1-cnrock.3（Chart.yaml/values.yaml 里的 1.30.7 引用同步改），
   Helm repo 更新
5. 生产 `helm upgrade`（注意 UPGRADE-1.30.7.md 里 computed values 陷阱：
   不要把 `helm get values -a` 的导出喂回去，会把旧镜像 pin 回来）
6. README 版本表与 Docker Hub 描述同步更新
