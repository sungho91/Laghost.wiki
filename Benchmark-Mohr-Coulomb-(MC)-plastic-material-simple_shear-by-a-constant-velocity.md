# Plastic Oedometer Test

In this benchmark, a square block (1 m x 1 m) of Mohr-Coulomb (MC) plastic material is compressed with a constant velocity.

![problem illustration](https://github.com/sungho91/Laghos/blob/master/benchmarks/viscoplastic_simple_shear_test/viscoplastic_simple_shear_illustration.png)


- $v_{x}(y) = v_{x}y$ in $\{(x,y)| (x,y) \in [0,1] \times [0,1]\}.$
- $v_{y} = 0$ and $0 \le y \le 1$
- $u(y,t) = (v_{x}yt, 0)$
$$
\varepsilon_{xy} = \frac{1}{2}\frac{\partial (v_{x}yt)}{\partial y} = \frac{1}{2} v_{x} t.
$$

$$
\sigma_{xy} = 2\mu\varepsilon_{xy} = \mu v_{x} t,
$$
where $\mu$ is a shear modulus.

$$
\Delta\boldsymbol{\varepsilon} = 
\begin{pmatrix}
0 & \frac{1}{2} v_{x} \Delta t \\
\frac{1}{2} v_{x} \Delta t & 0
\end{pmatrix}

\Rightarrow

\Delta \mathbf{e} = 
\begin{pmatrix}
-\frac{1}{2} v_{x} \Delta t & 0 \\
0 & \frac{1}{2} v_{x} \Delta t
\end{pmatrix}
$$

$$
\Delta\boldsymbol{\sigma} = 
\begin{pmatrix}
0 & \mu v_{x} \Delta t \\
\mu v_{x} \Delta t & 0
\end{pmatrix}

\Rightarrow

\Delta\mathbf{S} = 
\begin{pmatrix}
-\mu v_{x} \Delta t & 0 \\
0 & \mu v_{x} \Delta t
\end{pmatrix}
$$
Here $S_{1} < S_{2}$ and $e_{1} < e_{2}$ and the tension positive convention is followed.

The principal directions are the columns of the following matrix:
$$
\mathbf{V} = 
\begin{pmatrix}
\cos(\pi/4) & \sin(\pi/4) \\
-\sin(\pi/4) & \cos(\pi/4)
\end{pmatrix}
=
\begin{pmatrix}
1/\sqrt{2} & 1/\sqrt{2} \\
-1/\sqrt{2} & 1/\sqrt{2}
\end{pmatrix}
$$

$$
\begin{split}
\Delta\mathbf{S} &= \mathbf{V}^{T}\Delta\boldsymbol{\sigma}\mathbf{V} \\
\Delta\boldsymbol{\sigma} &= \mathbf{V} \Delta\mathbf{S} \mathbf{V}^{T}.
\end{split}
$$

## Comparison with LHOGS solution
[See the benchmark notebook](https://github.com/sungho91/Laghos/blob/master/benchmarks/plastic_oedometer_test/benchmark_plastic_oedometer_test.ipynb)