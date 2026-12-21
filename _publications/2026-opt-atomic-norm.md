---
title: "From Curvature to Scaling Laws: Atomic-Norm Regularization Paths in Quadratic Feature Learning"
collection: publications
permalink: /publication/2026-opt-atomic-norm
category: workshops
excerpt: 'How a curvature (Gauss–Newton) penalty translates into an atomic-norm regularizer in quadratic feature learning, and how its strength scales with width.'
date: 2026-12-11
venue: 'NeurIPS Workshop on Optimization for Machine Learning (OPT)'
publication_type: workshop
authors: '**Hee-Sung Kim**, Sungyoon Lee'
paperurl: 'https://openreview.net/forum?id=yvPaorXXDl'
citation: |-
  @inproceedings{
  kim2026from,
  title={From Curvature to Scaling Laws: Atomic-Norm Regularization Paths in Quadratic Feature Learning},
  author={Hee-Sung Kim and Sungyoon Lee},
  booktitle={OPT 2026: Optimization for Machine Learning},
  year={2026},
  url={https://openreview.net/forum?id=yvPaorXXDl}
  }
---

**Authors:** **Hee-Sung Kim**, Sungyoon Lee

**Venue:** Optimization for Machine Learning (OPT), NeurIPS 2026 Workshop

Low curvature is often linked to good generalization, but curvature in parameter space alone does not decide which predictor a redundant model picks. In quadratic feature learning, we show that the sample-wise Gauss–Newton penalty equals a data-weighted trace of the predictor, i.e., a weighted atomic norm on the PSD cone, and in a two-factor diagonal model it reduces to a weighted ℓ1 penalty. We then study how the induced regularization strength scales with model width, and what this implies for regularization paths and scaling behavior.
