# YouTube Viral Scout Proxy — v0.3.1 (flat index.js)

Correção: ENTRYPOINT do apify/actor-node é `node`, por isso o CMD deve ser `["node","index.js"]` (sem bash).

## Passos
1) Upload destes ficheiros na raiz do repo GitHub.
2) Apify → Import from GitHub → Build.
3) Settings → Environment variables → `APIFY_TOKEN` (Secret).
4) Run com:
```json
{
  "forwardInput": { "searchQuery": "microgreens", "maxResults": 25 },
  "lastHours": 24, "topN": 5
}
```
