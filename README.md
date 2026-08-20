# raubreywhite.r-universe.dev

The registry for <https://raubreywhite.r-universe.dev>.

`packages.json` lists the git repositories that r-universe builds for this
universe. Add a repository here to publish it; remove it to stop.

This registry exists so the universe is explicit rather than auto-generated.
Without a `packages.json`, r-universe adds every CRAN package it attributes to
this account. That pulled in `attrib`, `csalert`, `csmaps`, `cstidy`, `cstime`
and `csutil`, which are built from the CRAN mirror at old versions and are
developed at <https://github.com/niphr>, not here.
