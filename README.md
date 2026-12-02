# bruggen.com-graphs

The landing page at https://graphs.bruggen.com: two doors, one to the
[Belgian Beer Graph](https://rvanbruggen.github.io/neo4j-relatedb-beergraph/)
([source](https://github.com/rvanbruggen/neo4j-relatedb-beergraph)) and one to the
[ReadGraph](https://rvanbruggen.github.io/neo4j-relatedb-readgraph/)
([source](https://github.com/rvanbruggen/neo4j-relatedb-readgraph)). Both run
entirely in the browser on [relate](https://relatedb.ai/), Neo4j's embedded graph database.

- One static page, `index.html`, with inline CSS. No build step.
- Served by GitHub Pages from `main`; the domain is in `CNAME`.
- Same Mondrian style, favicon and hidden `?theme=modern` switch as
  [www.bruggen.com](https://github.com/rvanbruggen/bruggen.com-www). The theme is
  carried along on links to the two apps.
- Link preview (Open Graph) image: `og-graphs.jpg`, 1200x630, a screenshot of this
  page. Use a new filename when replacing it, so WhatsApp and others fetch it again.
- Preview locally: `python3 -m http.server 4501` and open http://localhost:4501.

## DNS (at GoDaddy)
- `graphs` CNAME: rvanbruggen.github.io
