---
name: hermes-clash-node-deploy
description: 使用 Hermes Agent 部署 Clash/Mihomo 节点到 Linux 服务器
---

# Hermes 部署 VPN - 服务器创建 Clash 节点

## 公开版 - 去除了所有个人信息，可直接使用

---

## 一、Clash 订阅服务器搭建

### 场景
在 Linux 服务器搭建自用 Clash 订阅服务，Clash for Android/Stash 客户端通过 HTTP URL 订阅导入节点。

### 关键经验（踩坑记录）

#### 1. 订阅 URL 必须带 `?clash=1` 参数
Clash 客户端在添加订阅时会自动追加 `?clash=1&extend=1`，服务器必须识别 `clash=1` 参数才返回订阅内容。
- 订阅 URL 格式：`http://你的IP:28080/sub?clash=1`

#### 2. 全角符号导致解析失败
用户复制 URL 时出现 `invalid control character in URL`，原因是输入法自动将某些字符转为全角符号（如 `＼` U+FF3C）。
- 解决：让用户手动在手机上输入 URL，或确认使用纯 ASCII

#### 3. Python HTTP 服务器端口占用
重启时出现 `OSError: [Errno 98] Address already in use`。
- 解决：使用 `socketserver.TCPServer.allow_reuse_address = True`

#### 4. HEAD 请求支持
Clash 客户端先发 HEAD 请求探测订阅内容，服务器必须实现 `do_HEAD` 方法。

#### 5. 订阅 YAML 字段兼容性
`skip-cert-verify`、`ws-headers` 等字段部分客户端不支持。
- 解决：使用最小化字段集

### 推荐订阅 YAML 格式
```yaml
port: 7890
socks-port: 7891
allow-lan: false
mode: global
log-level: info
proxies:
  - name: my-vmess
    type: vmess
    server: 你的公网IP
    port: 38443
    uuid: 你的UUID
    alterId: 0
    cipher: auto
    network: ws
    ws-path: /你的路径
```

### Python 订阅服务器示例
```python
#!/usr/bin/env python3
import socketserver
from http.server import HTTPServer, BaseHTTPRequestHandler

class ClashSubHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if 'clash=1' in self.path:
            self.send_response(200)
            self.send_header('Content-Type', 'text/yaml')
            self.send_header('Subscription-Userinfo', 'upload=0; download=0; total=107374182400000; expire=9999999999')
            self.end_headers()
            with open('/path/to/你的clash配置.yaml', 'r') as f:
                self.wfile.write(f.read().encode())
        else:
            self.send_response(403)
            self.end_headers()
    
    def do_HEAD(self):
        self.send_response(200)
        self.send_header('Content-Type', 'text/yaml')
        self.end_headers()
    
    def log_message(self, format, *args):
        pass  # 禁用日志

socketserver.TCPServer.allow_reuse_address = True
with HTTPServer(('0.0.0.0', 28080), ClashSubHandler) as httpd:
    httpd.serve_forever()
```

---

## 二、Mihomo（Clash Meta）节点搭建

### 场景
在 Linux 服务器（Ubuntu/Debian）上通过 Mihomo（Clash Meta）搭建单用户代理节点，节点协议 VMess+WebSocket+TLS，手机端 Clash 客户端导入使用。

### 前置约束
- 服务器公网 IP：你自己的 IP
- 需开放端口：38443（VMess）、28080（订阅）
- 服务器访问 GitHub 极慢，需本地下载后传输

### 步骤 1：安装 Mihomo

**本地下载（你的电脑）：**
- 下载地址：`https://github.com/MetaCubeX/mihomo/releases`
- 选择 `mihomo-linux-amd64-vX.XX.XX.gz`（amd64架构）

**上传到服务器后：**
```bash
gunzip mihomo-linux-amd64-v*.gz
mv mihomo-linux-amd64-v* /usr/local/bin/mihomo
chmod +x /usr/local/bin/mihomo
mihomo -v  # 验证安装
```

### 步骤 2：生成配置
```bash
mkdir -p /etc/mihomo /var/log/mihomo

# 生成 TLS 证书（自签，无需 Let's Encrypt）
openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout /etc/mihomo/cert.key \
  -out /etc/mihomo/cert.pem \
  -days 365 -subj "/CN=mihomo-node"

# 生成 UUID
UUID=$(cat /proc/sys/kernel/random/uuid)
echo "你的UUID: $UUID"
```

### 步骤 3：配置文件
```bash
cat > /etc/mihomo/config.yaml << 'YAML'
# HTTP API（仅本地访问）
external-controller: 127.0.0.1:9090
external-ui: ui

# TLS 监听（VMess+WS）
bind: 0.0.0.0:38443

# 节点配置
proxies:
  - name: vmess-ws
    type: vmess
    server: 你的公网IP
    port: 38443
    uuid: 你的UUID
    alterId: 0
    cipher: auto
    network: ws
    tls: true
    ws-path: /mihomo
    ws-headers:
      Host: 你的域名（可选）
    skip-cert-verify: true

# 订阅配置（YAML 内容）
proxy-groups:
  - name: 节点
    type: select
    proxies:
      - vmess-ws
YAML
```

### 步骤 4：启动 Mihomo
```bash
# 前台测试
/usr/local/bin/mihomo -d /etc/mihomo -f /etc/mihomo/config.yaml

# 后台运行（生产环境）
nohup /usr/local/bin/mihomo -d /etc/mihomo -f /etc/mihomo/config.yaml > /var/log/mihomo/mihomo.log 2>&1 &

# 验证运行
curl http://127.0.0.1:9090/proxies
```

### 步骤 5：Clash 客户端订阅 URL
```
http://你的服务器IP:28080/sub?clash=1
```

---

## 安全建议
- 防火墙仅开放 28080 和 38443 端口
- 定期更换 UUID
- 生产环境建议用 systemd 管理进程
