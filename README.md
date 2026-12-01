# BaMFA: Construction Aggregates

Bayesian material flow analysis of the construction aggregate cycle in England.

[BaMFAHub](https://bamfahub.github.io/) · [Releases](https://github.com/BaMFAHub/BaMFA-Construction-Aggregates/releases)

## Related publications

Mason, A. R., Bide, T., Wang, J., Morley, J., Arora, M., Yayla, A., Stegemann, J. A., & Myers, R. J. (2025). Bayesian material flow analysis of the construction aggregate cycle in England. *Resources, Conservation and Recycling, 215*, Article 108135. https://doi.org/10.1016/j.resconrec.2025.108135

Mason, A. R., Bide, T., Myers, R. J., & Stegemann, J. A. (2026). Bayesian material flow analysis and life cycle assessment reveal decarbonisation and land use trade-off in England’s cement and concrete sector. *Journal of Cleaner Production, 574*, Article 149045. https://doi.org/10.1016/j.jclepro.2026.149045

## Model documentation

The study uses BaMFA methodology for reconciliation of the available data to quantify uncertainty and improve the reliability of the quantitative results. The repository contains input stock and flow data (`.txt` files), model components, and the model notebook (`runaggregatemodel.ipynb`).

### System requirements

The original codebase used Python 3.11.7, PyMC 5.10.3, and Jupyter Notebook.

### Python dependencies

- `pymc`
- `arviz`
- `pandas`
- `numpy`
- `matplotlib`

The code also uses the Python standard library modules `math` and `random`.

### Coding environment

The original Conda environment is provided in [`BaMFA_Eng19_aggs.yml`](BaMFA_Eng19_aggs.yml). It records the package versions used in the case study.

From the repository root, create the environment:

```bash
conda env create -f BaMFA_Eng19_aggs.yml
```

List the available environments:

```bash
conda info --envs
```

The environment name in the supplied YAML file is `pymc_env`. The file contains platform-specific dependencies and the original Windows environment path; these may require adjustment on other systems.

See the [Conda environment management guide](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for further information.

### Model runtime

The reported runtime for the England (2019) dataset was approximately 40 minutes. Runtime varies with hardware and configuration.

## Source and licence

Original repository: [arm319/aggregates_BaMFA_England_2019](https://github.com/arm319/aggregates_BaMFA_England_2019).

Source commit: [`02688f1`](https://github.com/arm319/aggregates_BaMFA_England_2019/commit/02688f1be181e06e7c29cda7b4e68aa7a4239456).

The original software is distributed under the [MIT License](LICENSE).