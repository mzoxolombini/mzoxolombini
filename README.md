<div align="center">

# Mzoxolo Mbini

PhD researcher in computer science at the University of Pretoria.

I lead data and AI teams in banking. In my research I build algorithms that design other algorithms, mostly for image segmentation.

[Website](https://mzoxolombini.github.io) · [LinkedIn](https://www.linkedin.com/in/mzoxolo-mbini-98427121) · [ORCID](https://orcid.org/0009-0009-2181-5296) · [Thesis code](https://github.com/mzoxolombini/hsi-automated-design)

[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--2181--5296-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0009-2181-5296)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Profile views](https://komarev.com/ghpvc/?username=mzoxolombini&label=Profile%20views&color=0e75b6&style=flat)

</div>

## Currently

- Finalising my PhD thesis, *Automated Design of Hyperspectral Image Segmentation*
- Testing how well large language models can write and improve segmentation code

## Research Projects

- [hsi-automated-design](https://github.com/mzoxolombini/hsi-automated-design) - the code behind my thesis. A high-level algorithm designs a classical segmentation method, and the result is compared with the same method set up by design of experiments. Covers thresholding, watershed, edge detection and region growing on four hyperspectral scenes.
- [LLM-region-growing](https://github.com/mzoxolombini/LLM-region-growing) - an LLM rewrites a region-growing pipeline as Python code inside an evolutionary loop. All 40 prompts and replies are in the repo.
- [hyper-hed](https://github.com/mzoxolombini/hyper-hed) - ILS-HED, a hyper-heuristic that picks classical edge detectors and fuses them with Holistically-Nested Edge Detection. No retraining of the backbone.
- [hsi-dependency-aware](https://github.com/mzoxolombini/hsi-dependency-aware) - a genetic algorithm with dependency-aware encoding for watershed segmentation of hyperspectral images.
- [auto-design-multi-level-threshold](https://github.com/mzoxolombini/auto-design-multi-level-threshold) - ten bio-inspired and hybrid algorithms for multilevel thresholding, comparing single-point and multipoint search.
- [hy-pso-mri](https://github.com/mzoxolombini/hy-pso-mri) - HyPSO, a particle swarm optimiser with a hyper-heuristic controller, for brain MRI segmentation. Needs no training data.
- [hsi-hyper-pso](https://github.com/mzoxolombini/hsi-hyper-pso) - memetic particle swarm optimisation for hyperspectral images. A hyper-heuristic sits above the swarm and chooses which hill-climbing search to use while it sets the thresholds.
- [pso-hyperspectral-classification](https://github.com/mzoxolombini/pso-hyperspectral-classification) - particle swarm variants for hyperspectral classification, including one that uses reinforcement learning to choose its local search.
- [mode-seeking](https://github.com/mzoxolombini/mode-seeking) - k-nearest neighbour mode seeking in R. Every point climbs towards the densest spot nearby, and points that reach the same peak form a cluster.
- [ann-optimisation](https://github.com/mzoxolombini/ann-optimisation) - my master's dissertation. Particle swarm optimisation, grammatical evolution and differential evolution tune a network that predicts default.

## About Me

I'm based in Pretoria, South Africa. I started out as a software developer in 2007, moved into business analysis, and have worked in analytics since 2012, mostly in banking.

My research sits between computational intelligence and computer vision. Most segmentation methods depend on settings somebody has to choose by hand. I look at how to hand that job to a search algorithm, and whether the result really beats careful manual design.

## What I Work On

- Data and AI strategy, governance and analytics platforms
- Automated algorithm design and hyper-heuristics
- Hyperspectral and medical image segmentation
- Evolutionary and swarm optimisation, including LLM-driven program search

## Experience

**Head: Data & Analytics · Standard Bank South Africa** (Sep 2024 - Present · Johannesburg)

- Lead data and analytics strategy, with a team of data engineers, data scientists and analysts
- Oversee machine learning work in areas like credit, risk and customer experience, along with data governance

**Head of Business Intelligence · FNB South Africa** (Feb 2022 - Aug 2024 · Johannesburg)

- Led BI platforms and analytic modelling, including executive and board reporting
- Designed a business scorecard framework to support strategic decisions

**Business Intelligence Manager · FNB South Africa** (Aug 2021 - Feb 2022 · Johannesburg)

- Set up data governance policies, built data warehouses and marts, and deployed predictive models

**Senior Analytics Manager · Absa Group** (Feb 2018 - Jan 2021 · Johannesburg)

- Led the data analytics and data warehousing departments, covering marketing, sales and operations

**Data Science Manager · Accenture Digital** (Aug 2015 - Jan 2018 · Johannesburg)

- Advised clients on digital operations and analytics, and managed onshore and offshore teams

**Earlier roles**

- Business Analytics Manager · ITHUBA Holdings (Apr 2015 - Jul 2015)
- Senior Analytics Specialist · IBM (Dec 2012 - Oct 2014)
- Senior Systems Analyst · First National Bank (Feb 2012 - Nov 2012)
- Business Analyst · Discovery Health (Jan 2009 - Feb 2012)
- Software Developer · Powertech IST (Feb 2007 - Dec 2008)

## Education

- PhD, Computer Science · University of Pretoria (in progress)
- Master of Information Technology, Data Science · University of Pretoria (2022)
- Diploma, Business Analysis · Faculty Training Institute (2009)
- MSc, Applied Statistics · University of Fort Hare (2008)
- BSc Honours, Applied Statistics · University of Fort Hare (2005)
- BSc, Mathematics and Computer Science · University of Fort Hare (2004)

## Reviews And Coursework

- [Non-neural CI for hyperspectral segmentation](https://doi.org/10.5281/zenodo.23531475) - data and PRISMA audit trail for a systematic literature review of non-neural computational intelligence methods, covering 90 studies
- [optimisation-hed-slr](https://github.com/mzoxolombini/optimisation-hed-slr) - data and analysis scripts for a systematic literature review of HED, covering 48 studies
- Evolutionary algorithms for the automated design of metaheuristics (no public repo yet) - a systematic literature review of the methods, how they are measured and where they are applied
- [MIT805-Part2](https://github.com/mzoxolombini/MIT805-Part2) - MapReduce algorithms in Java for an eCommerce dataset

## Stack

- **Languages:** Python, Java, R
- **Imaging and machine learning:** NumPy, SciPy, scikit-learn, scikit-image, PyTorch
- **Optimisation:** GA, PSO, ABC, ILS, differential evolution, SMAC
- **Experiment design and statistics:** Taguchi arrays, Wilcoxon signed-rank, Mann-Whitney U
