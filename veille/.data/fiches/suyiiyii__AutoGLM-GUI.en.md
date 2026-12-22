# suyiiyii/AutoGLM-GUI

> **Automation interface** for Android using vision models, with scheduling and an MCP server.

## The problem
Repetitive tasks on mobile have no API.
Phone agent models need an interface to drive and monitor them.

## What it actually does
An agent receives a natural-language instruction and acts via ADB, with the screen relayed by scrcpy.
It handles multiple devices, cron tasks, SQLite history, workflows and a planner-plus-executor mode.
It exposes `chat` and `list_devices` over MCP.

## How it is wired
```mermaid
flowchart TD
  UI["routes/chat.tsx"] --> SRV["server.py"]
  SRV --> TM["task_manager.py"]
  SCH["scheduler_manager.py"] --> TM
  TM --> FAC["agents/factory.py"]
  FAC --> GLM["glm/async_agent.py"]
  GLM --> ADB["adb/device.py"]
```

## Trying it
```bash
pip install autoglm-gui
autoglm-gui --base-url http://localhost:8080/v1
uvx autoglm-gui --base-url http://localhost:8080/v1
```

## Cost and gotchas
You need an Android device and an OpenAI-compatible API, paid or self-hosted with vLLM or SGLang. Screenshots are sent to that model. The Docker image recommends the `host` network.

## What it is not
Not deterministic automation: the agent can get things wrong, including on a purchase.
The documentation is mostly in Chinese.

## Alternatives
- Open-AutoGLM: the base it starts from, preferable for the model without an interface.

## For you
Watch to test mobile agents and their MCP integration, without plugging it into sensitive accounts.
