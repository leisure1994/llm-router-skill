# LLM Router Skill

## Description

多 LLM API 智能路由与降级系统，支持豆包/DeepSeek/Kimi。

## Usage

```lua
local Router = require("scripts/Router")
local r = Router({ providers = {...} })
local result = r:route({ prompt = "..." })
```

## Files

- `scripts/Router.lua` — 核心路由器（2057 行）
