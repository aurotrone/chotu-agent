# Chotu Agent

Chotu Agent is a tiny agent library: instead of choosing from preset JSON tool calls, your agent writes Python code to act, call tools, or orchestrate other agents. Barebones by design, easy to audit and extend.

## Why

Most agent frameworks decide actions through rigid JSON blobs. Chotu Agent lets the model write plain Python: loops, conditionals, reuse of variables, and any tool you hand it. Small surface, big capability.

## Features

- **Code actions**: agents write and run Python to solve multi-step tasks
- **Any model**: works with OpenAI-compatible endpoints, serverless inference providers, local transformers, LiteLLM, E2B-served models, Azure, Bedrock, MLX
- **First-class tools**: built-in tools (web search, file ops, image generation) plus easy custom tools; load tool collections from a hub
- **Multi-agent**: hand tasks between agents, or run managed agent teams
- **Sandboxed execution**: run code locally or in E2B, Docker, or Modal sandboxes
- **Observability**: OpenTelemetry hooks (Langfuse, and others), plus token-usage tracking

## Install

```bash
git clone https://github.com/aurotrone/chotu-agent.git
cd chotu-agent
pip install -e ".[all]"
```

Python 3.10+.

## Quickstart

```python
from chotu_agent import CodeAgent, DuckDuckGoSearchTool, OpenAIServerModel

model = OpenAIServerModel(
    model_id="Qwen/Qwen2.5-Coder-32B-Instruct",
    api_base="https://your-endpoint.example/v1",
    api_key="YOUR_KEY",
)

agent = CodeAgent(tools=[DuckDuckGoSearchTool()], model=model, add_base_tools=True)

agent.run("How many seconds would it take for a leopard at full speed to run the Pont des Arts?")
```

## CLI

Two commands ship with the package:

```bash
chotu "Plan a trip to Tokyo, Kyoto and Osaka between Mar 28 and Apr 7." \
  --model-type "InferenceClientModel" --model-id "Qwen/Qwen2.5-Coder-32B-Instruct"

webchotu  # starts a local Gradio UI for the vision web agent
```

## Docs

Full documentation lives in `docs/source/en`. For the API reference, see the `docs/source/en/reference` folder.

## License

Apache-2.0. See [LICENSE](./LICENSE).
