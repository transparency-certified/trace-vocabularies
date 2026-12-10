# Agents working with trace-vocabularies

This repository builds and publishes the TRACE vocabularies. It holds no vocabulary
of its own: TROV's files come from the trov repository, included here as the
submodule `trov/`. Edit them there, not here.

On each push to `main`, the build runs Widoco on each vocabulary's `trov.ttl` and
deploys the HTML documentation and the Turtle, JSON-LD, RDF/XML and N-Triples files
to GitHub Pages, where w3id.org serves them. The site changes only when the
submodule pointer is advanced and pushed.

Like any RDF vocabulary, the published files make only positive statements about
TROV's terms. They cannot say that no other terms are allowed, or that a term has no
properties beyond those given. See trov's AGENTS.md
(https://github.com/transparency-certified/trov/blob/main/AGENTS.md) for what they
can be relied on for, and where to look instead.
