# publicset

`gfw/` 目录下的规则文件通过 jsDelivr 发布。

## 链接

- direct-me.yaml：<https://testingcf.jsdelivr.net/gh/lzfgit-byte/publicset@main/gfw/direct-me.yaml>
- proxy-me.yaml：<https://testingcf.jsdelivr.net/gh/lzfgit-byte/publicset@main/gfw/proxy-me.yaml>

```
https://testingcf.jsdelivr.net/gh/lzfgit-byte/publicset@main/gfw/direct-me.yaml
https://testingcf.jsdelivr.net/gh/lzfgit-byte/publicset@main/gfw/proxy-me.yaml
```

## Clash

```yaml
rule-providers:
  direct-me:
    type: http
    behavior: domain
    url: "https://testingcf.jsdelivr.net/gh/lzfgit-byte/publicset@main/gfw/direct-me.yaml"
    path: ./ruleset/direct-me.yaml
    interval: 86400

  proxy-me:
    type: http
    behavior: domain
    url: "https://testingcf.jsdelivr.net/gh/lzfgit-byte/publicset@main/gfw/proxy-me.yaml"
    path: ./ruleset/proxy-me.yaml
    interval: 86400
```

分支链接有缓存（约 12 小时），push 后可手动刷新：

```bash
curl "https://purge.jsdelivr.net/gh/lzfgit-byte/publicset@main/gfw/proxy-me.yaml"
```
