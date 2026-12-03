---
tags:
  - stats
---
Analysis of variance (ANOVA): used when comparing more than 2 groups

1. between subjects ANOVA
2. within subjects/repeated measures ANOVA

based on the f statistic (critical values based on df & [[alpha level]]

$$
F= \frac {MS_{between}}{MS_{within}}
$$

get a ton of info from each group:

$n$
$\Sigma X$
$\bar X$
$\Sigma (X^2)$
$\frac {(\Sigma X)^2}{n}$

all to get this information:

$N$
$\Sigma \Sigma X$ | sum of all $\Sigma X$
$\Sigma \Sigma (X^2)/N$
$\Sigma (\Sigma X)^2/n$

| between sum of squares | $\Sigma (\Sigma X)^2)/n - (\Sigma \Sigma X)^2/n$ |
| ---------------------- | ------------------------------------------------ |
| within sum of squares  | $\Sigma \Sigma (X)^2 - \Sigma (\Sigma X)^2/n$    |
| total sum of square    |                                                  |

df
- Numerator 
	- $k-1$
		- number of groups, minus one
			- e.g., 3 groups: $3-1=2$
- Denominator
	- $N-k$
	- total number of observations, minus the number of groups
	- 30 participants: $30-3=27$
$k$ = conditions