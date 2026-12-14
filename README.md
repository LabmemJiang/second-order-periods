# Reconstructing complete intersection cycles from second-order periods

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/second-order-periods)

When the period ideal of a primitive middle Hodge class is a complete intersection, Theorem 1.1 gives a linear test for reconstructing a cycle representing its primitive line. Theorem 1.2 expresses that test through second-order periods, with cubic fourfolds excluded from the equivalence.

The last section treats Hodge loci of least codimension on cubic sixfolds and quartic fourfolds without assuming that the period ideal is a complete intersection.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
