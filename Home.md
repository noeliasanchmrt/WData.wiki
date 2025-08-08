# WData: Statistical Inference for Weighted Data
<!-- badges: start -->
[![R-CMD-check](https://github.com/noeliasanchmrt/WData/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/noeliasanchmrt/WData/actions/workflows/R-CMD-check.yaml)
[![Codecov test coverage](https://codecov.io/gh/noeliasanchmrt/WData/graph/badge.svg)](https://app.codecov.io/gh/noeliasanchmrt/WData)
<!-- badges: end -->

<p align="center">
<img src="https://github.com/user-attachments/assets/bb83fc5c-1f94-46d6-8509-9afdd94a182b" width="600"/>
</p>

Analyzes and models data affected by sampling biases.
Provides functions to estimate the density and cumulative distribution functions from biased samples of continuous distributions.
Implements density estimators proposed by Bhattacharyya et al. (1988) [doi:10.1080/03610928808829825] and Jones (1991) [doi:10.2307/2337020], as well as distribution function estimators by Cox (2005, ISBN:052184939X) and Bose & Dutta (2022) [doi:10.1007/s00184-021-00824-3].
Multiple bandwidth selection methods are included for flexible estimation.
The package also provides a real-world length-biased dataset on shrub width, originally published by Muttlak (1988) (https://www.proquest.com/openview/3dd74592e623cdbcfa6176e85bd3d390/1?cbl=18750&diss=y&pq-origsite=gscholar).