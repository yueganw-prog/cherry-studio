# #26872 visual evidence

CherryIN provider settings: the "API 地址" dropdown must reflect the host actually stored for the
primary chat endpoint, not the first endpoint listed in the registry.

## Environment

- OS: Windows 11 (build 10.0.26200)
- UI language: Chinese (zh-CN)
- Window viewport: 1442 x 904 CSS px (devicePixelRatio 1.5)
- Build: local dev build via `electron-vite dev` from the repository root (Electron 45.2.2)
- Fresh isolated profile per run (`CS_DEV_USER_DATA_SUFFIX=PR-26872-base` / `PR-26872-head`)

## Revisions

| Label | Commit |
| --- | --- |
| base | `e76eae51` (merge-base of the PR branch) |
| head | `66c2bfb2` (PR head) |

## Scenario A: only Anthropic uses the `.cc` host

OpenAI `https://open.cherryin.net`, Anthropic `https://open.cherryin.cc`, Gemini and
OpenAI Responses `https://open.cherryin.net`.

| | Stored endpoints | Dropdown |
| --- | --- | --- |
| base | `base-a-endpoints.png` | `base-a-menu.png`: shows `open.cherryin.net`, 加速域名 checked |
| head | `head-a-endpoints.png` | `head-a-menu.png`: shows `open.cherryin.net`, 加速域名 checked |

Both revisions resolve the primary (OpenAI) endpoint and mark the `.net` preset.

## Scenario B: primary endpoint is a suffix host, `api.open.cherryin.net`

The OpenAI endpoint is set to `https://api.open.cherryin.net`, Anthropic stays on
`https://open.cherryin.cc`.

| | Stored endpoints | Dropdown |
| --- | --- | --- |
| base | `base-b-endpoints.png` | `base-b-menu.png`: shows `open.cherryin.net`, 加速域名 checked (substring match) |
| head | `head-b-endpoints.png` | `head-b-menu.png`: shows `api.open.cherryin.net`, no preset checked |

The head build displays the stored host verbatim and leaves both presets unchecked, because
`api.open.cherryin.net` is not one of the preset hosts.
