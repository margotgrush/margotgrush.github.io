
![Me_Paris](https://user-images.githubusercontent.com/89254397/170114042-7f9c4514-8d97-4925-9c5f-c3762a4ea7ef.jpg)

# About me
I am a Research Associate for Bayesian Statistics and Causal Inference in the [Department of Epidemiology and Biostatistics, School of Public Health, Imperial College London](https://www.imperial.ac.uk/school-public-health). My research focuses on developing Bayesian statistical methods for learning latent structure in complex, high-dimensional biomedical data, with particular interests in latent factor models, mixture models, structured sparsity and scalable inference. 

I obtained my PhD in Statistics and Econometrics from Vienna University of Economics and Business in 2023 under the supervision of [Sylvia Frühwirth-Schnatter](https://statmath.wu.ac.at/~fruehwirth/). Prior to joining Imperial, I worked as an economist and quantitative analyst at the Research Department of [Erste Group](https://www.erstegroup.com/en/home), where I was responsible for macroeconometric modelling and forecasting.

My detailed CV can be found here: [CV](CV.pdf)

# Research Interests
- Bayesian nonparametrics and mixture models
- Probabilistic machine learning
- Sparse latent variable models
- Model-based clustering and biclustering
- High-dimensional inference
- Scalable Bayesian computation

# News

I am currently looking for new academic opportunities in statistics, Bayesian methodology and machine learning. I would be happy to hear about relevant positions or potential collaborations.

- **December 2026** — Invited talk on [*Multi-Study Factor Regression Biclustering*](Presentation_CMStatistics_Grushanina.pdf) at CFE-CMStatistics 2026 in Berlin, Germany.

- **December 2026** — My paper with Sylvia Frühwirth-Schnatter, [*Dynamic Mixture of Finite Mixtures of Factor Analysers*](https://projecteuclid.org/journals/bayesian-analysis/advance-publication/Dynamic-Mixture-of-Finite-Mixtures-of-Factor-Analysers/10.1214/25-BA1543.full), appeared in the December issue of *Bayesian Analysis*.

- **October 2026** — New preprint: [*Weak Factor Recovery in Sparse Bayesian Factor Models under Exchangeable Shrinkage Process Prior*](http://arxiv.org/abs/2610.40491).


# Current projects

**Multi-study factor regression biclustering**\
*Joint work with Leonardo Bottolo, Verena Zuber and Sylvia Frühwirth-Schnatter*

A Bayesian biclustering model for identifying groups of genes exhibiting coordinated expression patterns in subsets of individuals across multiple studies. We extend multi-study factor regression by imposing sparsity on both the loadings and scores of shared latent factors, allowing biclusters to overlap across genes and individuals while accounting for study-specific variation and covariate effects. We establish conditions for the identifiability of shared latent factors and develop scalable variational inference algorithms. The model is applied to colorectal cancer gene expression data.

[Presentation slides (CFE-CMStatistics 2026, Berlin)](Presentation_CMStatistics_Grushanina.pdf)

**Bayesian biclustering for multi-subject single-cell transcriptomic count data**\
*Joint work with Leonardo Bottolo and Verena Zuber*

A Bayesian latent factor model for uncovering transcriptional programmes shared across subsets of individuals from single-cell RNA sequencing data. The model distinguishes between the presence of a transcriptional programme in an individual and the degree to which it is expressed in individual cells. Biclustering is performed jointly over genes and individuals, while accounting for within-subject dependence and gene-specific overdispersion. Computationally efficient inference is developed using variational Bayes and data augmentation techniques.

[Presentation slides (MASAMB 2026, Cambridge)](Presentation_MASAMB26_Grushanina.pdf)

**Variational Inference for Dynamic Mixtures of Finite Mixtures**\
*Joint work with Thomas J. Bucco and Franz Hlawatsch*

We develop scalable variational inference methods for Bayesian model-based clustering with dynamic mixtures of finite mixtures. This class of models provides considerable flexibility by placing priors on both the number of mixture components and the concentration parameter governing the sparsity of the mixture weights. We introduce a statistically equivalent reformulation of the model that enables tractable variational inference and derive both coordinate ascent and stochastic variational inference algorithms.

# Publications
## Papers and Preprints

- **Weak Factor Recovery in Sparse Bayesian Factor Models under Exchangeable Shrinkage Process Prior**.
M. Grushanina (2026). Under review.  
  [arXiv preprint](http://arxiv.org/abs/2610.40491)

- **Dynamic Mixture of Finite Mixtures of Factor Analysers**.
M. Grushanina and S. Frühwirth-Schnatter (2026). Bayesian Analysis, 21(4), 1829–1858.  
[published paper](https://projecteuclid.org/journals/bayesian-analysis/advance-publication/Dynamic-Mixture-of-Finite-Mixtures-of-Factor-Analysers/10.1214/25-BA1543.full) | [arXiv preprint](https://arxiv.org/abs/2307.07045) | [R code](https://github.com/margotgrush/Dynamic_MFMFA)

- **A Review of Bayesian Methods for Infinite Factorisations**.  
M. Grushanina (2023).   
[arXiv preprint](http://arxiv.org/abs/2309.12990)


## Conference Proceedings
- **Bayesian infinite factor models with non-Gaussian factors**.  
M. Grushanina and S. Frühwirth-Schnatter (2021).        
In *JSM Proceedings*, International Society for Bayesian Analysis (ISBA) Section. Alexandria, VA: American Statistical Association. 396-415.     
[conference paper](https://ww2.amstat.org/meetings/proceedings/2021/data/assets/pdf/1913713.pdf)

## Discussions
- Discussion on **Sparse Bayesian Factor Analysis When the Number of Factors Is Unknown** by S. Frühwirth-Schnatter, D. Hosszejni, and H. F. Lopes.  
M. Grushanina (2025). Bayesian Analysis, 20(1), pp. 316-318.     
[discussion](https://projecteuclid.org/journals/bayesian-analysis/advance-publication/Sparse-Bayesian-Factor-Analysis-When-the-Number-of-Factors-Is/10.1214/24-BA1423.full)

# Presentations & Posters
- Invited talk at [CMStatistics 2026](https://www.cmstatistics.org/CFECMStatistics2026/) (Berlin, December 2026). Multi-study factor regression biclustering. [Slides](Presentation_CMStatistics_Grushanina.pdf)
- Talk at [MASAMB 2026](https://www.mrc-bsu.cam.ac.uk/events/mathematical-and-statistical-aspects-molecular-biology-masamb-annual-meeting-2026) (Cambridge, September 2026). Multi-subject factor regression biclustering for scRNA-seq data. [Slides](Presentation_MASAMB26_Grushanina.pdf)
- Poster at [CSML Workshop 2026](https://fsml-ucl.github.io/CSMLworkshop2026/) (London, April 2026). Multi-study factor regression biclustering. [Poster](MSFRB_Poster.pdf)
- Talk at [Research Computing Showcase Day 2026, Imperial College London](https://www.imperial.ac.uk/admin-services/ict/self-service/research-support/rcs/service-offering/research-engagement/rcs-events/research-computing-showcase-day-2026/) (London, April 2026). Multi-study factor regression biclustering. [Recording](https://www.youtube.com/watch?v=cAfzbZcxs7k)
- Seminar at [EUSP](https://eusp.org/en) (virtual, January 2025). Dynamic mixture of finite mixtures of factor analysers.
- Invited talk at [CFE-CMStatistics 2024](https://www.cmstatistics.org/CFECMStatistics2024/) (London, December 2024). Dynamic mixture of finite mixtures of factor analysers.
- Poster at [2024 ISBA World Meeting](https://www.unive.it/web/en/2208/home) (Venice, July 2024). Dynamic mixture of finite mixtures of factor analysers model with automatic inference on number of clusters and factors.
- Contributed talk at [EWMES 2023](https://www.econometricsociety.org/regional-activities/schedule/2023/12/17/2023-EWMES-Manchester-United-Kingdom#:~:text=We%20are%20pleased%20to%20announce,%2C%20in%20Manchester%2C%20United%20Kingdom.) (Manchester, December 2023). Dynamic mixture of finite mixtures of factor analysers model with automatic inference on number of clusters and factors.
- Invited talk at [IDWSDS 2023](https://www.idwsds.org) (virtual, October 2023). Dynamic mixture of finite mixtures of factor analysers model with automatic inference on number of clusters and factors.
- Contributed talk at [ESOBE 2023](https://www.gla.ac.uk/schools/business/events/headline_929062_en.html) (Glasgow, September 2023). Dynamic mixture of finite mixtures of factor analysers model with automatic inference on number of clusters and factors.
- Invited talk at [CMStatistics 2022](http://www.cmstatistics.org/CMStatistics2022/) (London, December 2022). Dynamic mixture of finite mixtures of factor analysers model with automatic inference on number of clusters and factors.
- Talk in young researcher session at [ESOBE 2022](https://sites.google.com/view/esobe2022salzburg/home) (Salzburg, September 2022). Dynamic mixture of finite mixtures of factor analysers model with automatic inference on number of clusters and factors.
- Poster at [2022 ISBA World Meeting](https://isbawebmaster.github.io/ISBA2022/) (Montreal, June 2022). Mixture of factor analysers and adaptive telescoping sampler for automatic inference on number of clusters and factors.
- Contributed talk at [BNP 2022 Networking Event](http://cyprusconferences.org/bnp2022/) (Nicosia, April 2022). Mixture of factor analysers and adaptive telescoping sampler for automatic inference on number of clusters and factors.
- Seminar at [CEBA](https://ceba-lab.org/eng) (virtual, December 2021). Bayesian infinite factor models with non-Gaussian factors.
- Contributed talk at [JSM 2021](https://ww2.amstat.org/meetings/jsm/2021/) (virtual, August 2021). Bayesian infinite factor models with non-Gaussian factors.
- Contributed talk at [2021 ISBA World Meeting](https://events.stat.uconn.edu/ISBA2021/) (virtual, July 2021). Bayesian infinite factor models with non-Gaussian factors.

# Teaching
## Imperial College London

- **Introduction to Statistical Thinking and Data Analysis**  
  Teaching Assistant · Autumn 2026  
  *MSc Epidemiology and MSc Health Data Analytics and Machine Learning*

- **Bayesian Reasoning and Methods for Spatio-Temporal Data**  
  Lecturer · Spring 2026  
  *MSc Epidemiology*

## Saint Petersburg State University

- **Insurance Mathematics**  
  Lecturer · 2004–2005  
  *BSc in Economics*

# Selected Work Experience

- 2024–present: Research Associate for Bayesian Statistics and Causal Inference, Department of Epidemiology and Biostatistics, [School of Public Health, Imperial College London](https://www.imperial.ac.uk/school-public-health) (London, UK)
- 2014–2024: Economist and Quantitative Analyst, [Research Department](https://www.erstegroup.com/en/research), [Erste Group](https://www.erstegroup.com/en/home) (Vienna, Austria)
- 2007–2013: Data Analyst and Bank Analyst, [Erste Group](https://www.erstegroup.com/en/home) (Vienna, Austria)
- 2006: Researcher, Strategic Research and Economics Branch, [UNIDO](https://www.unido.org/) (Vienna, Austria)
- 2004–2005: Lecturer, Department of Economics, [Saint Petersburg State University](https://english.spbu.ru/) (Saint Petersburg, Russia)


# Beyond Research

Music has always been an important part of my life. I studied classical piano and singing for several years and have more recently developed a particular interest in jazz and songwriting. I have also attended several summer courses in jazz and creative music at the [Guildhall School of Music and Drama](https://www.gsmd.ac.uk) and occasionally performed at various events.

<div style="display:grid; grid-template-columns:minmax(0,1280fr) minmax(0,793fr); gap:10px; max-width:460px; margin:18px auto 0">
  <img src="/Photo_piano.jpeg" alt="Playing piano and singing">
  <img src="/Photo_mic.jpeg" alt="Singing">
</div>

# Contact me

m.grushanina at imperial.ac.uk        
margarita.grushanina at gmail.com



