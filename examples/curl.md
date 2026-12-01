# Calling Dramlyx without an MCP client

## MCP (JSON-RPC over HTTP)

```sh
curl -s https://dramlyx.com/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_dramas","arguments":{"query":"hidden heiress","limit":3}}}'
```

## REST

```sh
curl -s 'https://dramlyx.com/api/public/v1/search?q=second%20chance&limit=3&lang=en'
curl -s 'https://dramlyx.com/api/public/v1/dramas/d-b31df33e'
```
