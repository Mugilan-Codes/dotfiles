# Audit the inventory and refresh selected packages

Start read-only. Follow prompt 01, identify the owners and compare the
recorded revisions with upstream. Rank material changes and list the
proposed package names. If the user authorized those updates, use the
appropriate route in `agents/README.md` and verify each result.
Otherwise end with findings. Report repository edits and native application
updates individually, including the versions actually installed.
