# 备份备注

> 本文件由备份流程添加，仅记录来源、用途与当前审计状态，不代表安全审计结论。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/pion/dtls |
| 备份仓库 | https://github.com/cenjinqing/jscode_beifen_pion_dtls |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 721（2026-12-09 查询） |
| 仓库体积 | 约 4.9 MB |

## 审计状态

**尚未进行后门 / 恶意代码审查**，当前仅为原样 fork 备份。使用前建议先做静态审查。

## 用途与要点

- DTLS 协议实现：WebRTC 握手与密钥协商，决定 SRTP/SCTP 的加密参数。
- 证书指纹校验是安全关键点

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork** 拉取上游更新；本地同步：

```bash
git remote add upstream https://github.com/pion/dtls.git
git fetch upstream && git merge upstream/main
```
