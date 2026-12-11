# Tenor Role Space

[Open interactive visualization](https://moonjq.github.io/Tenor-Role-Space/)

![Tenor role requirement space](assets/role-space.svg)


Exploratory multidimensional visualization of operatic tenor role requirements.

- X: sustained vocal demand (subjective normalized index)
- Y: vocal weight and projection (subjective normalized index)
- Color: provisional peak pitch band
- Shape: approximate Fach
- Optional illustrative capability region, not attributed to any singer or Fach.

The 39 role entries are initial hypotheses, not score-verified data. Peak pitches may depend on edition, cuts and traditional interpolations. Not a casting or vocal safety guide.

## Run locally

Run `python -m http.server 8000` from the repository root and open http://localhost:8000.

## GitHub Pages

In Settings > Pages, choose Deploy from a branch, main, / (root), and Save.

## Roadmap

Verify pitch data against scores; document editions and sources; quantify tessitura; distinguish peak and sustained projection; add dynamic and agility requirements. No individual singer capability is inferred.
