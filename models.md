models.json文件中存储的第三方模型信息大致如下：
> 用户配置的第三方模型信息会存放在这个文件中，为了安全对应的apikey需要单独存放
```json
{
  "providers": {
    "kso-codeplan": {
      "name": "KSO CodePlan",
      "baseUrl": "https://ai-kas.kso.net/codeplan/anthropic",
      "api": "anthropic-messages",
      "apiKey": "$KSO_CODEPLAN_TOKEN",
      "authHeader": true,
      "models": [
        {
          "id": "deepseek/deepseek-v4-pro",
          "name": "DeepSeek V4 Pro",
          "reasoning": false,
          "input": ["text"],
          "contextWindow": 128000,
          "maxTokens": 16384
        },
        {
          "id": "zhipu/glm-5.3",
          "name": "GLM 5.3",
          "reasoning": false,
          "input": ["text"],
          "contextWindow": 128000,
          "maxTokens": 16384
        },
        {
          "id": "deepseek/deepseek-v4-flash-0731",
          "name": "DeepSeek V4 Flash 0731",
          "reasoning": false,
          "input": ["text"],
          "contextWindow": 128000,
          "maxTokens": 16384
        }
      ]
    }
  }
}

```