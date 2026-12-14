---
"wry": patch
---

On macOS and iOS, fix a crash when an IPC message holds an unpaired surrogate, such as `window.ipc.postMessage('\uD800')`. On macOS, also fix the same crash for a dragged file path with no UTF-8 form.
