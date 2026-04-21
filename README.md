# LLM Router Skill

多 API 智能路由 —— 豆包、DeepSeek、Kimi 自动降级与成本优化。

## 核心能力

- **智能评分路由**：延迟 EWMA + 成功率窗口 + token 效率 → 0~1 综合评分
- **批次合并**：多请求合并为单次 API 调用，降低开销
- **成本预算控制**：日度/月度预算，超支自动降级
- **故障转移**：单点失败时毫秒级切换备用模型
- **5 次 JSON fallback**：逐次加严的 system prompt，保证输出可用

## 用法

```lua
local Router = require("scripts/Router")
local router = Router({
    providers = {
        doubao = { api_key = os.getenv("DOUBAO_KEY"), weight = 0.4 },
        deepseek = { api_key = os.getenv("DEEPSEEK_KEY"), weight = 0.3 },
        kimi = { api_key = os.getenv("KIMI_KEY"), weight = 0.3 }
    },
    budget_daily = 1000  -- 美元
})

local result = router:route({ prompt = "你好", complexity = 0.5 })
```

## 赞助

- 爱发电: https://ifdian.net/a/leisure1994

## License

MIT
