# Resources

## Introduction

[Marios Pi talk](https://www.youtube.com/watch?v=Dli5slNaJu0)
[Armins summary](https://lucumr.pocoo.org/2026/1/31/pi/)
[DOCS entrypoint](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent)
[Love letter to PI | Lucas Meijer](https://www.youtube.com/watch?v=fdbXNWkpPMY)
-> improve you agent harness/repo friendliness -> analyze the whole session
-> /share with pi -> manual review -> prompt "Find places the agent went in a wrong direction, only to later figure out the right way.", "Make me recommendations on what I could have added to the repo that would have helped the agent reach its goal faster."

### MCP

If absolutely necessary MCP tools can be exposed with [MCPorter/Pi-bridge](https://github.com/mavam/pi-mcporter)

You can preload mcp tools so they get amended to the system prompt and you save the initial mcporter search/describe steps
and depending on MCP server get instructions from the tools:

.pi/agent/mcporter.json

```bash
{
   "timeoutMs": 3000,
   "mode": "preload"
}
```

## direnv

Use `direnv` to load MCP servers over env var dependant on `$PWD`

## review session for system prompt

https://pi.dev/session/#d4ce533cedbd60040f2622dc3db950e2
