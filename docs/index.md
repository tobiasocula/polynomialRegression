
Let $A\in\mathbb{R}^{n\times k}$ be the matrix of datapoints, where we're given $n$ datapoints of dimension $k$.
In the most general case, we will determine a polynomial function $f:\mathbb{R}^{k-m}\to\mathbb{R}^m$ that, when inputted a datapoint of dimension $k-m$ (being the first $k-m$ columns in the datapoints matrix), will return the best polynomial estimate of a given degree $p$ of the last $m$ dimensions of the datapoints.

For this, we optimize the function $F:\mathbb{R}^l\to\mathbb{R}^n$, where $l$ is the amount of parameters for the multivariable polynomial, which will, given a combination of parameters, return an error rate for each datapoint. We thus need to minimize its norm.

### Linear regression in the simple case when k = 2 and m = 1

In the simplest case, our datapoints are simply points in $\mathbb{R}^2$.

The goal is to minimize the function (meaning minimize its norm)

$F:\mathbb{R}^2\to \mathbb{R}^n$ defined as $F(a,b)=
\begin{pmatrix} ax_1+b-y_1 \\ ... \\ ax_n+b-y_n \end{pmatrix}$

which takes in the parameters $a$ and $b$, such that they best describe the relation between the x-values and y-values.

The implementation `regression_2D` in `regression.py` returns a function $f:\mathbb{R}\to\mathbb{R}$ mapping an input $x$ to its best fit on the y-data, being $f(x)=ax+b$.

### Polynomial regression (p > 1)

In the more general case where we want a polynomial approximation of order $p$, we define

$F:\mathbb{R}^{p+1}\to \mathbb{R}^n,(a_1,\dots,a_n)\mapsto
\begin{pmatrix} a_1+a_2x_1+a_3x_{1}^2+\dots+a_{p+1}x_{1}^p \\ ...
\\ a_1+a_2x_n+a_3x_{n}^2+\dots+a_{p+1}x_{n}^p\end{pmatrix}$

and we minimize this. Similarly, we return $f:\mathbb{R}\to\mathbb{R}:f(x)=a_1+a_2x+a_3x^2+\dots+a_{p+1}x^p$.

### Datapoints of dimension > 2

We can extend this further: given a table $A\in\mathbb{R}^{n\times k}$ of the form

$A=\begin{pmatrix}
x_{11} & x_{12} & ... & x_{1(k-1)} & y_1
\\
x_{21} & x_{22} & ... & x_{2(k-1)} & y_2
\\ \dots \\
x_{n1} & x_{n2} & ... & x_{n(k-1)} & y_n
\end{pmatrix}$

We now optimize a similar function, now from $\mathbb{R}^m$ to $\mathbb{R}^n$, that maps the coefficients $(a_1,\dots,a_n)$ to, for datapoint $(x_{i1},\dots,x_{i(k-1)})$ all multivariable (amount of variables equal to $k-1$ to be precise) polynomials with coefficients $(a_1,\dots,a_n)$, minus $y_i$. This is the same principle as before, but now using multivariable polynomials. Here, $m$ needs to be $\sum_{l=0}^p\binom{m+k-2}{k-2}=\binom{p+k-1}{p}$, where we sum from degree $l=0$ to $p$ and count the amount of monomials of degree $l$ in $k-1$ variables.

### Given > 1 target components of the datapoints

We are now in the case where $m>1$.

Now, $A$ looks like

$A=\begin{pmatrix}
x_{11} & x_{12} & ... & x_{1(k-m)} & y_{1(k-m+1)} & ... & y_{1m}
\\
x_{21} & x_{22} & ... & x_{2(k-1)} & y_{2(k-m+1)} & ... & y_{2m}
\\ \dots \\
x_{n1} & x_{n2} & ... & x_{n(k-1)} & y_{n(k-m+1)} & ... & y_{nm}
\end{pmatrix}$

We use the same principle as before, but now we need to do this $m$-times, for each component of each target-datapoint.

Thus $f$ will now map from $\mathbb{R}^{k-m}$ to $\mathbb{R}^m$.

### Examples

Below some images that serve as graphical examples.

Here, we are in the simplest case where $k=2$ and $m=1$. We chose $p=3$ as an example.

![Logo](assets/test_2D.png)

Now we are in the case $k=3$. We chose $p=1$ here.

![Logo](assets/test_3D.png)

Here we are in the case $k=3$ and $m=2$. We chose $p=1$ again. Notice that this is just linear regression but in 3D now.

![Logo](assets/test_parametrisation.png)