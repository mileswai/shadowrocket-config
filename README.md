# Shadowrocket Config

Miles 自己的 Shadowrocket 配置，基于 LingJingMaster/Shadowrocket-Rules 与 blackmatrix7/ios_rule_script 的规则集，补全了 AI 服务分流。

## 引用方式

Shadowrocket 里添加远程配置，填入：

https://raw.githubusercontent.com/mileswai/shadowrocket-config/main/myshadowrocket.conf

配置内 update-url 已指向同一地址，之后在本仓库改完提交，Shadowrocket 里更新配置即可。

## AI 服务补全

[Rule] 中 Google 规则前有一段「AI 服务补全」，把 Meta（meta.ai、muse.ai）、Grok（grok.com、x.ai、x.com）、Cursor、SpaceX/Starlink、Gemini 全家及 Mistral、HuggingFace、Midjourney、ElevenLabs、Suno、Runway、Replicate、Poe、Character.ai 钉到「AI 服务」组（默认美国节点）。新增 AI 域名往这一段里加 DOMAIN-SUFFIX 行即可。

ChatGPT、Claude、Copilot、Perplexity 等由上游 AI.list 覆盖，Google 全家由上游 Google.list 覆盖。
