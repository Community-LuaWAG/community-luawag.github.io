---
title: "暂停类玩法：把暂停做成玩法"
weight: 20
---

# 暂停类玩法：把暂停做成玩法

这里说的不是“按 Esc 打开菜单”，而是**暂停本身成为规则**。

## 三种常见形态

### 1. 战术暂停

玩家可以停下来观察、下指令，然后恢复。

```text
暂停时：选择单位、排队指令
恢复时：世界按原速度继续
```

暂停帧只处理选择与排队，不推进世界。

### 2. 时间停止

暂停不是菜单，而是某个角色/道具的能力。

```text
发动时：世界冻结，玩家仍可移动
结束时：世界恢复
```

这需要一个明确的“时间停止”状态，而不是把 `paused` 当成全局布尔值乱用。

### 3. 回合规划

暂停后进入规划阶段，确认后一次性提交。

```text
Planning → Commit → Resolve
```

规划阶段属于 Pause 线；Resolve 才回到 Main 线。

## 代码骨架

```lua
local planning = false

function PauseFrameFunc(info)
    if planning then
        cursor:update(info)
        if input.press("confirm") then
            planning = false
            wag.engine.resume()
        end
    end
end

function MainFrameFunc(info)
    if input.press("plan") then
        planning = true
        wag.engine.pause()
        return
    end
    world:step(info.dtg)
end
```

关键：

```text
PauseFrameFunc 不推进世界
MainFrameFunc 才推进世界
暂停恢复必须显式
```

## 不要把暂停做成逐对象开关

不要给某个单位加：

```text
ignore_pause = true
```

然后让它在暂停帧继续 update。

这会把“世界暂停”撕成多个真值来源。

## 相关

- [引擎机制：帧线与状态变更权](https://github.com/Community-LuaWAG/LuaWAG/blob/main/doc/30-%E6%97%B6%E5%BA%8F%E4%B8%8E%E6%97%B6%E9%97%B4/%E5%B8%A7%E7%BA%BF%E4%B8%8E%E7%8A%B6%E6%80%81%E5%8F%98%E6%9B%B4%E6%9D%83.md)
- [玩法类暂停](/examples/gameplay-pause/)
