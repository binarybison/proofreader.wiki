# Citing Proofreader

Proofreader is described in *Proofreader: Informally Auditing Formal Proofs with LLMs* ([Ward, 2026](https://doi.org/10.5281/zenodo.21302109)), archived on Zenodo (DOI [10.5281/zenodo.21302109](https://doi.org/10.5281/zenodo.21302109)). If Proofreader contributes to a paper of yours, whether by catching an issue you fixed before submission, in a subsequent erratum, or as the methodology in a paper about papers, please cite:

```bibtex
@misc{ward2026proofreader,
  author       = {Ward, Bryan C.},
  title        = {{Proofreader: Informally Auditing Formal Proofs with
                   LLMs}},
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.21302109},
  url          = {https://doi.org/10.5281/zenodo.21302109}
}
```

More about the project is on the [Proofreader project page](https://my.vanderbilt.edu/bryancward/projects/proofreader/).

## Provenance

Proofreader's flaw-pattern library is empirically grounded. It was distilled from a retrospective screening pass over a corpus of real-time systems papers, in which a precursor pipeline acted as a mechanical first-pass reviewer to surface candidate flaws for human follow-up. Proofreader is the author-facing evolution of that work: rather than screening published papers retrospectively, it is meant to be run by authors on their own drafts, or their own prior work, before a reviewer or later reader finds the same issues.

Version 2.0 rebuilt the harness following the principle of [*Unhobbling agent harnesses*](https://claude.dev/blog/unhobbling-agent-harnesses): prompts state the goal, the reasons behind each rule and what done looks like, rather than prescribing every step, and hard rules remain only where they protect something, such as the independence of the defender, arbiter and statement reviewer. See the [v2 design notes](https://github.com/binarybison/proofreader/blob/main/docs/v2-design.md).

## License

MIT. See [LICENSE](https://github.com/binarybison/proofreader/blob/main/LICENSE). Pull requests are welcome.
