+++
date = '2027-01-01T04:25:33+08:00'
draft = false
title = 'Mihomo + Zashboard 面板配置'
+++

直接照抄即可  
面板应该可以换成其他面板

```yaml
# Mihomo + Zashboard Configuration

# basic
mixed-port: 7890
port: 7891
socks-port: 7892
redir-port: 7893

allow-lan: false
bind-address: "*"
mode: rule
log-level: info
ipv6: false

unified-delay: true
tcp-concurrent: true
find-process-mode: strict

# external-controller
external-controller: 127.0.0.1:9090
secret: "change-this-secret"

# Zashboard board
external-ui: ./ui
external-ui-name: zashboard
external-ui-url: "https://github.com/Zephyruso/zashboard/releases/latest/download/dist.zip"

# TUN

tun:
  enable: false
  stack: system
  device: Mihomo
  auto-route: true
  auto-detect-interface: true
  strict-route: true
  dns-hijack:
    - any:53
  mtu: 1500

# DNS settings

dns:
  enable: true
  listen: 127.0.0.1:1053
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16

  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "localhost"
    - "time.*.com"
    - "ntp.*.com"

  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29

  nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query

  proxy-server-nameserver:
    - https://dns.alidns.com/dns-query

# subscriptions

proxy-providers:

  # example 1
  provider1:
    type: http
    url: "https://example.com/subscribe?token=YOUR_TOKEN"
    interval: 3600
    path: ./providers/provider1.yaml
    health-check:
      enable: true
      interval: 600
      url: https://www.gstatic.com/generate_204

  # example 2
  provider2:
    type: http
    url: "https://example.com/subscribe?token=YOUR_TOKEN_2"
    interval: 3600
    path: ./providers/provider2.yaml
    health-check:
      enable: true
      interval: 600
      url: https://www.gstatic.com/generate_204

# nodes

proxies:
  # - name: "example-ss"
  #   type: ss
  #   server: example.com
  #   port: 443
  #   cipher: aes-128-gcm
  #   password: "YOUR_PASSWORD"

  # - name: "example-VMess"
  #   type: vmess
  #   server: example.com
  #   port: 443
  #   uuid: "YOUR_UUID"
  #   alterId: 0
  #   cipher: auto

# proxy-groups

proxy-groups:

  - name: PROXY
    type: select
    proxies:
      - AUTO
      - DIRECT
    use:
      - provider1
      - provider2

  - name: AUTO
    type: url-test
    proxies:
      - DIRECT
    use:
      - provider1
      - provider2
    url: https://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50

  - name: Select
    type: select
    proxies:
      - DIRECT
    use:
      - provider1
      - provider2

  - name: Direct
    type: select
    proxies:
      - DIRECT
      - PROXY

  - name: FINAL
    type: select
    proxies:
      - PROXY
      - DIRECT

# rules

rules:

  # LAN, local
  - DOMAIN-SUFFIX,lan,DIRECT
  - DOMAIN-SUFFIX,local,DIRECT

  # CN
  - DOMAIN-SUFFIX,cn,DIRECT
  - GEOIP,CN,DIRECT

  # others
  - MATCH,FINAL

profile:
  store-selected: true
  store-fake-ip: true
```

