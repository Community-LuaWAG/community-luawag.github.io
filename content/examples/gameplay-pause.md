---
title: "玩法类暂停：拖拽窗口时自动暂停"
weight: 10
---

# 玩法类暂停：拖拽窗口时自动暂停

这是一个**玩法/交互策略**，不是引擎内置行为。

目标：

```text
拖住窗口标题栏 → 世界暂停
松开鼠标 → 不自动恢复
玩家必须显式恢复
```

为什么要“不自动恢复”：

```text
拖拽结束不等于玩家想继续；
如果自动 resume，可能把玩家自己按下的暂停也一起放掉。
```

## 依赖

```lua
local input = require("WagLib.input")
local drag_pause = require("Lumi.Basic.drag_pause").enabled
```

关闭时直接不加载这个策略即可。

## 思路

引擎只提供事实：

```text
info.dragging
```

是否暂停、什么时候恢复，由脚本决定。

拖拽开始时按住一个暂停源，结束后只释放这个源，不要调用无参数的 `resume()`。

## 最小接线

```lua
local input = require("WagLib.input")
local drag_pause = require("Lumi.Basic.drag_pause").enabled

function MainFrameFunc(info)
    if info.dragging then
        wag.engine.pause()
    end
end
```

实际项目里建议把“窗口拖拽”与“玩家暂停”分开处理，避免拖拽结束误松玩家的暂停。

## 验证

```text
拖住窗口 → 世界停止
松开窗口 → 仍然暂停
玩家显式恢复 → 世界继续
```

如果拖完窗口游戏不跑了，先检查是不是没有恢复入口，而不是引擎坏了。

## 相关

- [引擎机制：暂停与恢复](https://github.com/Community-LuaWAG/LuaWAG/blob/main/doc/30-%E6%97%B6%E5%BA%8F%E4%B8%8E%E6%97%B6%E9%97%B4/%E6%9A%82%E5%81%9C%E4%B8%8E%E6%81%A2%E5%A4%8D.md)
- [暂停类玩法](/examples/pause-gameplay/)
