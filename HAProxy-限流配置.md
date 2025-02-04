# HAProxy 限流配置

此配置主要用於限流控制，包含 IP 追蹤、請求頻率限制和自動封鎖功能。

## 前置需求

安裝 socat 工具（用於 HAProxy 運行時管理）：
```bash
sudo apt update
sudo apt install socat
```

## HAProxy 配置

### 1. Global 設定
在 `/etc/haproxy/haproxy.cfg` 的 global 部分添加：
```haproxy
global
    stats socket /var/run/haproxy.sock mode 666 level admin
```

### 2. WebSocket Frontend 配置
```haproxy
frontend webSocket_frontend
    bind *:5678
    timeout client 5s
    
    # WebSocket 檢測規則
    acl is_websocket hdr(Upgrade) -i WebSocket
    acl is_websocket hdr_beg(Host) -i ws

    # Stick Table 配置
    stick-table type ip size 200k expire 0 store gpc0,conn_rate(10s)

    # IP 請求頻率控制
    acl abusive_ip sc0_conn_rate gt 1   # 10 秒內請求超過 1 次視為攻擊
    acl ban_ip src_get_gpc0 gt 0        # 檢查 IP 是否已被封鎖

    # IP 追蹤和封鎖觸發
    http-request track-sc0 src
    http-request set-var(txn.is_abusive) str(1) if abusive_ip
    http-request sc-inc-gpc0(0) if abusive_ip

    # 封鎖已標記的 IP
    http-request deny deny_status 429 if ban_ip

    use_backend webSocket_back
```

## 管理命令

### 查看限流狀態
```bash
# 查看所有記錄
echo "show table webSocket_frontend" | socat stdio /var/run/haproxy.sock

# 查看詳細數據
echo "show table webSocket_frontend data" | socat stdio /var/run/haproxy.sock
```

### 解除 IP 封鎖
```bash
# 清除特定 IP 的封鎖（替換 1.2.3.4 為目標 IP）
echo "clear table webSocket_frontend key 1.2.3.4" | socat stdio /var/run/haproxy.sock
```

## 配置說明

### Stick Table 參數
- `type ip`: 以 IP 為追蹤單位
- `size 200k`: 最多追蹤 200,000 個 IP
- `expire 0`: 記錄永不過期（建議根據需求調整）
- `store gpc0,conn_rate(10s)`: 儲存計數器和 10 秒內的連接率

### ACL 規則
- `abusive_ip`: 檢測連接頻率是否超過閾值
- `ban_ip`: 檢測 IP 是否已被標記為封鎖
- `is_websocket`: 檢測是否為 WebSocket 連接請求

## 建議優化

1. 調整 `expire` 時間：
```haproxy
stick-table type ip size 200k expire 30m store gpc0,conn_rate(10s)
```

2. 調整請求頻率閾值：
```haproxy
acl abusive_ip sc0_conn_rate gt 20   # 調整為更合理的值
```

3. 添加 HTTP 請求率監控：
```haproxy
stick-table type ip size 200k expire 30m store gpc0,conn_rate(10s),http_req_rate(10s)
acl excessive_requests sc0_http_req_rate gt 50
```

## 監控腳本

```bash
#!/bin/bash
SOCKET="/var/run/haproxy.sock"
LOG_FILE="/var/log/haproxy_ws_blocked.log"

# 記錄當前狀態
echo "=== $(date) ===" >> $LOG_FILE
echo "show table webSocket_frontend data" | socat stdio $SOCKET >> $LOG_FILE

# 計算被封鎖的 IP 數量
BLOCKED_COUNT=$(echo "show table webSocket_frontend" | socat stdio $SOCKET | wc -l)
echo "Currently blocked IPs: $BLOCKED_COUNT" >> $LOG_FILE

# 高封鎖數量警告
if [ $BLOCKED_COUNT -gt 100 ]; then
    echo "Warning: High number of blocked WebSocket IPs: $BLOCKED_COUNT"
fi
```

## 注意事項

1. 確保 HAProxy 有足夠權限訪問 socket 文件
2. 定期檢查並清理不需要的封鎖記錄
3. 根據實際流量調整限流參數
4. 建議定期備份配置文件
5. 在生產環境部署前先在測試環境驗證配置

## 故障排除

1. 如果 socat 命令失敗，檢查：
   - socat 是否已安裝
   - socket 文件權限是否正確
   - HAProxy 服務是否正在運行

2. 如果限流不生效，檢查：
   - stick-table 配置是否正確
   - ACL 規則是否正確匹配
   - 監控命令輸出是否顯示預期的數據

3. 如果誤封鎖了正常 IP，使用清除命令：
   ```bash
   echo "clear table webSocket_frontend key <IP>" | socat stdio /var/run/haproxy.sock
   ```