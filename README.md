# bruggen.com-graphs

The landing page at https://graphs.bruggen.com: three doors. One to the
[Belgian Beer Graph](https://graphs.bruggen.com/beergraph/)
([source](https://github.com/rvanbruggen/neo4j-relatedb-beergraph)) and one to the
[ReadGraph](https://graphs.bruggen.com/readgraph/)
([source](https://github.com/rvanbruggen/neo4j-relatedb-readgraph)). Both run
entirely in the browser on [relate](https://relatedb.ai/), Neo4j's embedded graph database.
The third door goes to the [EnterpriseGraph](https://hammers-nails-web.vercel.app/)
(Hammers & Nails), which is hosted on Vercel and is not built or deployed from here:
it is only a link.

## How the site is put together

| Path | Source |
|---|---|
| `/` | this repo: `index.html` (inline CSS), icons, `og-three-graphs.jpg`, `CNAME` |
| `/beergraph/` | `npm run build` of [neo4j-relatedb-beergraph](https://github.com/rvanbruggen/neo4j-relatedb-beergraph), `main` |
| `/readgraph/` | `npm run build` of [neo4j-relatedb-readgraph](https://github.com/rvanbruggen/neo4j-relatedb-readgraph), `main` |
| `/build.json` | the three commits the live site was built from |

`.github/workflows/deploy.yml` checks out all three, runs each app's tests and
build, and deploys the result to GitHub Pages (source: GitHub Actions).

- **When it rebuilds:** on every push here, by hand (Actions → Run workflow),
  and twice an hour on a schedule that only builds when either app's `main` has
  moved since the commits in `/build.json`. So an app release is live here within
  about 30 minutes, with no token. GitHub disables scheduled workflows in a repo
  with no commits for 60 days: re-enable it in the Actions tab, or push here.
- **Instant rebuilds (optional):** the workflow also listens for a
  `repository_dispatch` of type `app-updated`, which an app repo can send with a
  token that may write to this repo.
- Both apps also still deploy to their own GitHub Pages
  (`rvanbruggen.github.io/neo4j-relatedb-…`). That is a different origin, so the
  browser storage (relate store, likes, agent memory, saved API key) is separate.
- Both apps on one origin: their localStorage keys are prefixed (`beergraph-`,
  `readgraph-`), their relate stores live in separate OPFS folders, and each
  service worker only clears its own caches.

## Notes

- The doors page has no build step.
- Same Mondrian style, favicon and hidden `?theme=modern` switch as
  [www.bruggen.com](https://github.com/rvanbruggen/bruggen.com-www). The theme is
  carried along on links to the two apps.
- Link preview (Open Graph) image: `og-three-graphs.jpg`, 1200x630, a screenshot of this
  page. Use a new filename when replacing it, so WhatsApp and others fetch it again.
- Preview the doors page locally: `python3 -m http.server 4501` and open
  http://localhost:4501 (the app paths only exist in the deployed build).

## DNS (at GoDaddy)
- `graphs` CNAME: rvanbruggen.github.io
