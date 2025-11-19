# Raspberry Pi - Important Services to Keep

## Services quan trọng cần giữ lại (Auto-start enabled)

Những service này đang chạy trên Raspberry Pi và cần được bật auto-start khi khởi động lại:

### ✅ Core Services
- **cloudflared-tunnel.service** - n8n tunnel (auto.248nail.cloud)
- **docker.service** - Docker daemon
- **n8n-docker.service** - n8n service

### ✅ Network & VPN
- **ssh.service** - SSH server
- **tailscaled.service** - Tailscale VPN

### ✅ Application Services
- **kiotviet-dashboard.service** - KiotViet Dashboard Web Service
- **kiotviet-integration.service** - KiotViet Integration ETL Service
- **kiotviet-monitor.service** - KiotViet Integration Monitor Service
- **telegram-ip-notifier.service** - IP notifier

## Status Check Command
```bash
# Check service status
systemctl status cloudflared-tunnel.service
systemctl status docker.service
systemctl status n8n-docker.service
systemctl status ssh.service
systemctl status tailscaled.service
systemctl status telegram-ip-notifier.service
systemctl status kiotviet-dashboard.service
systemctl status kiotviet-integration.service
systemctl status kiotviet-monitor.service

# Check all enabled services
systemctl list-unit-files --type=service --state=enabled
```

## Restart Services
```bash
# Restart a service
sudo systemctl restart SERVICE_NAME

# Enable auto-start for a service
sudo systemctl enable SERVICE_NAME

# Disable auto-start for a service
sudo systemctl disable SERVICE_NAME
```

---
**Created**: 2025-11-19
**Raspberry Pi IP**: 192.168.1.99
**Username**: hhaiviet
