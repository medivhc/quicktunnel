# quicktunnel 协调者总览
阶段0：W-01 设计（协议/多路复用/证书路径）→W-02 骨架。
阶段1：W-10 隧道协议（客户端↔服务端多路复用，QUIC 或 HTTP/2 裁决）；W-11 服务端（VPS，反代+ACME 证书，certwarden 对接）；W-12 客户端（nexus 服务自动发现发布）；W-13 访问控制（token/域名白名单）；W-14 Windows/Android 客户端；W-15 e2e+吞吐基线。
D1：传输层 QUIC 优先（弱网/移动友好）；D2：与 certwarden 集成证书。
