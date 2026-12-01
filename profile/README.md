<p align="center">
  <a href="https://sparrowcodes.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/sparrowcodes-dark.png">
      <img src="assets/sparrowcodes-light.png" alt="SparrowCodes" width="420">
    </picture>
  </a>
</p>

<p align="center">
  One OpenAI-compatible API for chat, speech, image and video models, and the SparrowCodes CLI coding agent.
</p>

<p align="center">
  <a href="https://sparrowcodes.com">Website</a> &nbsp;·&nbsp;
  <a href="https://sparrowcodes.com/docs">Docs</a> &nbsp;·&nbsp;
  <a href="https://sparrowcodes.com/models">Models</a> &nbsp;·&nbsp;
  <a href="https://sparrowcodes.com/pricing">Pricing</a> &nbsp;·&nbsp;
  <a href="https://sparrowcodes.com/changelog">Changelog</a> &nbsp;·&nbsp;
  <a href="https://sparrowcodes.com/status">Status</a>
</p>

---

### What we build

| Product | What it does |
| --- | --- |
| [**Models API**](https://sparrowcodes.com/platform) | Models from Anthropic, OpenAI, Google, DeepSeek, Qwen and more behind one key, with automatic fallback and a clear cost on every request. Works with the OpenAI and Anthropic SDKs. |
| [**SparrowCodes CLI**](https://sparrowcodes.com/cli) | A coding agent for your terminal that works with any model in the catalog, on macOS, Linux and Windows. |
| [**Plugins**](https://sparrowcodes.com/plugins) | Skills, commands, agents and MCP servers for the CLI, in the Claude Code plugin format. |
| [**Speech**](https://sparrowcodes.com/speech) | Text to speech in dozens of languages, Hindi included, and speech to text with word timings. |
| [**Images**](https://sparrowcodes.com/images) and [**Video**](https://sparrowcodes.com/video) | Image generation, and short videos with characters, voiceover and captions. |

### Get started

Use any OpenAI-compatible client with a SparrowCodes key:

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.sparrowcodes.com/v1", api_key="sk-sc-v1-...")
reply = client.chat.completions.create(
    model="anthropic/claude-sonnet-5.5",
    messages=[{"role": "user", "content": "Hello"}],
)
print(reply.choices[0].message.content)
```

Install the CLI and sign in:

```sh
curl -fsSL https://sparrowcodes.com/install | sh     # macOS and Linux
irm https://sparrowcodes.com/install.ps1 | iex       # Windows (PowerShell)
sparrowcodes                                         # then type /login
```

Add plugins:

```sh
sparrowcodes plugin install hyperframes
sparrowcodes plugin install sparrowcodes-video
```

### Repositories

| Repository | What it is |
| --- | --- |
| [sparrowcodes-plugins](https://github.com/SparrowCodesofficial/sparrowcodes-plugins) | The official plugin marketplace. The CLI adds it automatically; in Claude Code, `/plugin marketplace add SparrowCodesofficial/sparrowcodes-plugins`. |

### Security and support

Found a security issue? Email info@sparrowhost.in with "Security" in the subject before telling anyone else; we reply within one working day. See [sparrowcodes.com/security](https://sparrowcodes.com/security).

For anything else, [contact us](https://sparrowcodes.com/contact).
