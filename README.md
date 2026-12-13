# MetadataCleaner MCP Server

Official hosted **Streamable HTTP Model Context Protocol (MCP) Server** for **[MetadataCleaner.org](https://metadatacleaner.org/)** — inspect and losslessly strip EXIF, GPS, XMP, IPTC `DigitalSourceType`, C2PA Content Credentials (`APP11` / `caBX` / `C2PA` / `JUMB`), AI prompt chunks, and PDF/Office document metadata across **8 formats** directly from Claude Desktop, Cursor, Claude Code, and Antigravity.

- **Hosted Streamable HTTP Endpoint**: `https://metadatacleaner.org/api/mcp`
- **Developer Documentation**: https://metadatacleaner.org/developers
- **OpenAPI 3.1 Specification**: https://metadatacleaner.org/openapi.json
- **MCP Discovery Manifest**: https://metadatacleaner.org/.well-known/mcp.json
- **Free Browser-Local Web UI (≤25 MB unlimited, zero uploads)**: https://metadatacleaner.org/
- **Open CC0 Forensic Benchmark Repo**: https://github.com/guyfar/metadata-privacy-benchmark

---

## Quick Setup (Zero Local Binaries)

### Claude Desktop / Cursor (`mcp.json`)

```json
{
  "mcpServers": {
    "metadatacleaner": {
      "type": "streamable-http",
      "url": "https://metadatacleaner.org/api/mcp",
      "headers": {
        "Authorization": "Bearer sk_YOUR_API_KEY"
      }
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http metadatacleaner \
  https://metadatacleaner.org/api/mcp \
  --header "Authorization: Bearer sk_YOUR_API_KEY"
```

---

## Authentication & Pricing

The hosted MCP Server & REST API are **paid programmatic capabilities** requiring a Bearer API key (`sk_...`):

1. Create an API key at **https://metadatacleaner.org/settings/apikeys**.
2. Activate either a **one-time Credit Pack** (from **$4.90 for 50 credits**, valid 365 days, never auto-renews — 1 credit per cleaned file) or a **Pro subscription** (**$9/mo** or **$69/yr**).
3. Need free single-file cleaning? The browser-local web UI at **https://metadatacleaner.org/** is **unlimited free forever** for single files up to **25 MB** with zero uploads.

---

## Available MCP Tools

| Tool | Cost | Description |
| :--- | :--- | :--- |
| `inspect_metadata` | `0 credits` (paid key) | Read-only forensic scan returning EXIF, GPS, XMP, IPTC, C2PA, AI prompts, and Instagram/TikTok AI-label triggers. |
| `clean_metadata` | `1 credit` (or Pro) | Losslessly strips metadata from 1 file (`<= 10 MB`), re-scans to verify `0` privacy tags remain, and returns cleaned base64 + `removed_tags`. |
| `clean_metadata_batch` | `1 credit / file` (or Pro) | Cleans `1–10` files (`<= 25 MB` total) in a single call and returns a base64 ZIP archive with `verification-report.json`. |
| `get_account_usage` | `0 credits` | Returns active plan tier, remaining credits, and API/MCP payload limits. |

---

## Supported Formats (8 Live Formats)

- **Images**: `JPG / JPEG`, `PNG`, `WebP` (including C2PA 2.x `C2PA` + legacy `JUMB`), Apple iPhone `HEIC / HEIF` (in-place lossless ISOBMFF, Display P3 ICC preserved)
- **Documents**: `PDF` (`/Info` + `/Metadata` XMP wiped, hyperlinks & ATS text intact), `DOCX`, `XLSX` (formulas intact), `PPTX`

---

## Privacy & Stateless Edge Execution

Every MCP and REST API request executes strictly inside ephemeral **Cloudflare Workers RAM** and is discarded immediately upon returning the response:

- **0 disk writes**
- **0 R2 / S3 object storage**
- **0 file content or tag-value logging**

Full details: [Privacy Policy](https://metadatacleaner.org/privacy-policy) · [Terms of Service](https://metadatacleaner.org/terms-of-service) · Contact: `support@metadatacleaner.org`
