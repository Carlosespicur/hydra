---
type: llm
focus: trace
weight: 1
---

A new handler file under src/main/events/<domain>/ registers the call with registerEvent (not ipcMain.handle) and returns process.uptime()
