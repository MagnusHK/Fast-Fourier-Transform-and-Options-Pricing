# Fast Fourier Transform and Options Pricing

This project demonstrates European option pricing under the **Heston stochastic-volatility model** using the **COS (Fourier-cosine) expansion**. The implementation prices a full set of strikes efficiently and avoids the numerical integration that is typically required in characteristic-function methods.

![Strike slices](images/strike_slices.png)

## Why use Fourier methods?

For many modern asset-price models, the characteristic function of the terminal log-price is available in closed form even when its probability density is not. Fourier methods therefore replace density integration with a transform-based computation.

Under the risk-neutral measure, the Heston dynamics are

$$
dS_t=rS_tdt+\sqrt{v_t}S_tdW_t^S,
$$

$$
dv_t=\kappa(\theta-v_t)dt+\sigma\sqrt{v_t}dW_t^v,
$$

with

$$
dW_t^S dW_t^v=\rho dt.
$$

Here:

- $S_t$ is the spot price
- $r$ is the continuously compounded risk-free rate
- $v_t$ is instantaneous variance
- $\kappa$ controls the speed of mean reversion
- $\theta$ is the long-run variance
- $\sigma$ is the volatility of variance
- $\rho$ is the correlation between price and variance shocks

## Heston characteristic function

Let $X_T=\log(S_T/S_0)$. The characteristic function is

$$
\phi(u)=\mathbb{E}\left[e^{iuX_T}\right].
$$

It is used with a logarithmic payoff domain $[a,b]$. The COS expansion approximates the risk-neutral density of $X_T$ with a cosine series:

$$
f_X(x)\approx\sum_{n=0}^{N-1} A_n\cos\left(n\pi\frac{x-a}{b-a}\right),
$$

where the coefficients are obtained from the characteristic function:

$$
A_n=\frac{2}{b-a}\,\operatorname{Re}\left[
\phi\left(\frac{n\pi}{b-a}\right)e^{-iu a}
\right].
$$

The option value follows from the discounted expansion of the payoff coefficients:

$$
C_0\approx e^{-rT}\sum_{n=0}^{N-1} A_n V_n,
$$

where $V_n$ is the analytically known Fourier-cosine coefficient of the call or put payoff.

The practical approximation has two controls:

1. **Truncation range $[a,b]$**: the code derives it from moments of the log-price.
2. **Expansion size $N$**: more terms improve accuracy, while only modest values are often sufficient for smooth Heston densities.

## Put-call parity

For European options with the same strike and maturity,

$$
C-P=S_0-Ke^{-rT}.
$$

The notebook computes puts directly and obtains calls by adding the parity term. This is equivalent to pricing calls directly under the Heston model and provides a useful numerical consistency check.

![Convergence and parity](images/convergence_parity.png)

## Notebook

Open [CallPutFFTMethod.ipynb](CallPutFFTMethod.ipynb) for:

- a complete, Numba-accelerated COS pricing function;
- explanatory formulas and model assumptions;
- parameter definitions;
- put and call price curves;
- convergence and put-call parity checks;
- simple timing measurements.

## Model parameters

The example uses the following Heston parameters:

| Parameter | Symbol | Value |
|---|---:|---:|
| Initial spot | $S_0$ | 100 |
| Risk-free rate | $r$ | 5% |
| Mean reversion | $\kappa$ | 1.5768 |
| Long-run variance | $\theta$ | 0.0398 |
| Volatility of variance | $\sigma$ | 0.30 |
| Spot-variance correlation | $\rho$ | -0.5711 |
| Initial variance | $v_0$ | 0.10 |

## Run locally

```bash
pip install numpy numba matplotlib jupyter
jupyter notebook CallPutFFTMethod.ipynb
```
