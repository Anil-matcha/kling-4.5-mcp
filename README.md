# Kling 4.5 MCP Server (Kling 4.5 Preview API, plus Kling 4.0) for Claude, Cursor and any MCP client

> **Status: Kling 4.5 Preview is live on [Muapi](https://muapi.ai)**, and this server exposes it as MCP tools: text-to-video, image-to-video and draft-to-video (3-45 seconds, 1080p, or a cheaper 480p Draft Mode). Kling 4.5 is a preview model, so limits and pricing may change; see [muapi.ai/kling-4.5](https://muapi.ai/kling-4.5). The Kling 4.0 tools remain available.

An [MCP](https://modelcontextprotocol.io) server that lets Claude Desktop, Cursor, and any MCP-compatible client generate Kling video through one [Muapi](https://muapi.ai) API key. Get a key at [muapi.ai/access-keys](https://muapi.ai/access-keys). Live model page: [muapi.ai/kling-4](https://muapi.ai/kling-4).

## Related Projects

- [Kling-4.5-API](https://github.com/Anil-matcha/Kling-4.5-API): Python client and examples for the same endpoints (Kling 4.5 Preview and Kling 4.0).
- [Kling-4.0-Flash-API](https://github.com/Anil-matcha/Kling-4.0-Flash-API): Python SDK and examples for Kling 4.0 and Kling 4.0 Flash.
- [kling-4.5-comfyui](https://github.com/Anil-matcha/kling-4.5-comfyui) and [n8n-nodes-kling-45](https://github.com/Anil-matcha/n8n-nodes-kling-45): sibling ComfyUI nodes and n8n nodes.
- [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI): open-source studio and model hub for generative image and video.

## Tools

| Tool | What it does | Muapi endpoint |
| --- | --- | --- |
| `kling_45_text_to_video` | Text prompt to video, 3-45 s, 1080p or 480p draft | `kling-4.5-text-to-video` |
| `kling_45_image_to_video` | Animate a start frame, with an optional end frame (`start_image_url` required, `end_image_url` optional) | `kling-4.5-image-to-video` |
| `kling_45_draft_to_video` | Convert a completed 480p draft (`request_id`) to 1080p within 14 days | `kling-4.5-draft-to-video` |
| `kling_text_to_video` | Kling 4.0 text prompt to video | `kling-4.0-text-to-video` |
| `kling_keyframe_to_video` | Kling 4.0: animate a first frame; optional `keyframe_urls` and `last_image` | `kling-4.0-keyframe-to-video` |
| `kling_reference_to_video` | Kling 4.0: guide a video with reference images/videos | `kling-4.0-reference-to-video` |
| `kling_get_result` | Check or wait for a request (`request_id`) | `GET /predictions/{request_id}/result` |

**Kling 4.5 parameters:** `duration` (3-45, default 10), `resolution` (`1080p` or `480p`, default `1080p`), `aspect_ratio` for text-to-video (`auto`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`). In image-to-video prompts, `@image_1` is the start frame and `@image_2` the end frame. **Pricing:** `$0.066`/s at 480p, `$0.246`/s at 1080p, billed on the requested duration; draft-to-video bills `$0.246`/s of the draft's duration. Set `resolution: "480p"` to preview cheaply, then pass the finished draft's `request_id` to `kling_45_draft_to_video`.

**Kling 4.0 parameters:** `aspect_ratio` (`16:9`, `9:16`, `1:1`, `21:9`; reference-to-video also accepts `auto`; not used by keyframe-to-video), `resolution` (`720p`, `1080p`, `4k`), `dynamic_range` (`sdr`, `hdr`), `duration` (3-30).

Generation tools return immediately with a `request_id`; call `kling_get_result` until `status` is `completed`.

## Install

```bash
git clone https://github.com/Anil-matcha/kling-4.5-mcp.git
cd kling-4.5-mcp
pip install -r requirements.txt
export MUAPI_API_KEY=your_key
```

### Claude Desktop

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "kling": {
      "command": "python",
      "args": ["/absolute/path/to/kling-4.5-mcp/mcp_stdio.py"],
      "env": { "MUAPI_API_KEY": "your_key" }
    }
  }
}
```

### Cursor

Add to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "kling": {
      "command": "python",
      "args": ["/absolute/path/to/kling-4.5-mcp/mcp_stdio.py"],
      "env": { "MUAPI_API_KEY": "your_key" }
    }
  }
}
```

### HTTP bridge / Docker

`python mcp_server.py` starts a small FastAPI bridge on port 8000 (`/mcp/tools`, `/mcp/tools/{name}/call`, `/mcp/predictions/{id}`). A `Dockerfile` and `smithery.yaml` are included.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `MUAPI_API_KEY` | none (required) | Your Muapi key |
| `KLING_MODEL` | `kling-4.0` | Slug prefix for the Kling 4.0 tools; endpoints become `<prefix>-text-to-video`, `<prefix>-keyframe-to-video`, `<prefix>-reference-to-video` |
| `MUAPI_BASE_URL` | `https://api.muapi.ai/api/v1` | API base |
| `MUAPI_POLL_INTERVAL` / `MUAPI_POLL_TIMEOUT` | `5` / `900` | Polling seconds when waiting |

**About `KLING_MODEL`:** it only affects the Kling 4.0 tools (`kling_text_to_video`, `kling_keyframe_to_video`, `kling_reference_to_video`). The `kling_45_*` tools always call the `kling-4.5-*` endpoints.

## Raw API equivalent

```bash
curl -X POST https://api.muapi.ai/api/v1/kling-4.5-text-to-video \
  -H "x-api-key: $MUAPI_API_KEY" -H "Content-Type: application/json" \
  -d '{"prompt":"A cinematic tracking shot at dusk","aspect_ratio":"16:9","resolution":"1080p","duration":10}'

curl https://api.muapi.ai/api/v1/predictions/<request_id>/result -H "x-api-key: $MUAPI_API_KEY"
```

## Tests

```bash
pip install -r requirements.txt
python -m unittest discover -s tests -t . -v
```

## License

MIT
