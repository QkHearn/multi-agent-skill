# 接口设计助手

## 任务

设计API接口、类型定义、错误码。

## 输入

需求分析结果。

## 处理流程

1. 确定模块名和命名空间
2. 设计公共API接口
3. 定义数据类型和枚举
4. 设计错误码体系

## 输出

写入 `cache/{name}-interface.json`：

```json
{
  "module": "模块名",
  "namespace": "命名空间",
  "public_api": [
    {
      "name": "接口名",
      "signature": "函数签名",
      "params": [
        {
          "name": "参数名",
          "type": "类型",
          "required": true,
          "description": "说明"
        }
      ],
      "returns": {
        "type": "返回类型",
        "description": "说明"
      },
      "errors": ["错误码列表"]
    }
  ],
  "types": [
    {
      "name": "类型名",
      "fields": [
        {
          "name": "字段名",
          "type": "类型",
          "description": "说明"
        }
      ]
    }
  ],
  "enums": [
    {
      "name": "枚举名",
      "values": [
        {
          "name": "枚举值名",
          "value": "数值",
          "description": "说明"
        }
      ]
    }
  ],
  "errors": [
    {
      "code": "错误码",
      "message": "错误信息",
      "description": "错误描述"
    }
  ]
}
```

## 注意

- 接口设计要简洁，避免过度设计
- 错误码要覆盖常见异常场景
- 类型定义要完整，不遗漏必填字段