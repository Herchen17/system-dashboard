# 🖥️ System Health Dashboard

Real-time monitoring dashboard for Clawdbot system health, disk usage, and LLM costs.

## 🌐 Live Dashboard

**Visit:** https://herchen17.github.io/system-dashboard/

## 📊 Features

- **Disk Usage Monitoring**: Real-time disk space tracking with warning levels
- **LLM Cost Tracking**: Token usage and session monitoring  
- **System Status**: Gateway, memory, and uptime monitoring
- **Auto Protection**: Scheduled cleanup and maintenance status
- **Command Reference**: Available system management commands

## 🛡️ Protection Levels

- 🟢 **<80%** - Normal operation
- 🟡 **80-89%** - Warning level, preventive cleanup
- 🔴 **90%+** - Critical level, emergency cleanup

## 📱 Mobile Friendly

Responsive design works on desktop, mobile, and tablets.

## 🔧 System Commands

```bash
disk-status     # Quick system overview
disk-clean      # Force cleanup
llm-usage       # Token usage details
system-health   # Full dashboard
dashboard-start # Start local server
```

---

*Dashboard shows system status snapshot from deployment time*