# sam-dumont.github.io

Only forwards the old Immich Memories docs URLs (`/immich-video-memory-generator/...`) to their pages under `/immich-memories/...`. See sam-dumont/immich-memories#1983.

- `redirects/immich-memories.json` maps every old docs route to its current page. It's the only thing to edit.
- `immich-video-memory-generator/**/index.html` are generated redirect pages (HTTP 200, meta refresh, canonical link), so crawlers that don't run JavaScript follow them too.
- `404.html` is generated from the same table and catches anything without a page: the longest matching old route wins, otherwise the path keeps its rest under `/immich-memories/`.

Regenerate after editing the table:

```sh
uv run scripts/gen-redirects.py
```
