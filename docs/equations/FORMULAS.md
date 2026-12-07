# ANTWORKS — Formula reference / LaTeX ต้นฉบับ

Shared SVG assets for the [English](../../TECHNICAL_GUIDE_EN.md) and [Thai](../../TECHNICAL_GUIDE_TH.md) guides. Each SVG uses a light background for readability in light and dark modes. The original LaTeX is preserved below for copying into a mathematical editor.

## 01 — voxel-tensor

![voxel-tensor](01-voxel-tensor.svg)

~~~latex
V \in \{-1,0,1,2,3,4,5,6\}^{N\times N\times H}.
~~~

## 02 — flatten-index

![flatten-index](02-flatten-index.svg)

~~~latex
i=x+Ny+N^2z,
~~~

## 03 — inverse-index

![inverse-index](03-inverse-index.svg)

~~~latex
x=i\bmod N,\quad y=\lfloor i/N\rfloor\bmod N,\quad z=\lfloor i/N^2\rfloor.
~~~

## 04 — game-state

![game-state](04-game-state.svg)

~~~latex
S_t=(V_t,Q_t,A_t,\theta_t,L_t,m_t),
~~~

## 05 — color-conservation

![color-conservation](05-color-conservation.svg)

~~~latex
B_c(V_t)=R_c(Q_t)+A_c(A_t),\quad c=0,\ldots,6.
~~~

## 06 — total-conservation

![total-conservation](06-total-conservation.svg)

~~~latex
L_t=\sum_c B_c(V_t)=\sum_{p\in Q_t\cup A_t}p.n.
~~~

## 07 — color-field

![color-field](07-color-field.svg)

~~~latex
j(x,y,z)=\left(\lfloor x/p\rfloor+2\lfloor y/p\rfloor+\lfloor z/p\rfloor+U\right)\bmod K.
~~~

## 08 — camera-direction

![camera-direction](08-camera-direction.svg)

~~~latex
\mathbf d=(\sin\theta,\cos\theta).
~~~

## 09 — dot-product

![dot-product](09-dot-product.svg)

~~~latex
\mathbf n\cdot\mathbf d>10^{-6}.
~~~

## 10 — dda-increments

![dda-increments](10-dda-increments.svg)

~~~latex
\Delta t_x=1/|d_x|,\qquad \Delta t_y=1/|d_y|.
~~~

## 11 — greedy-choice

![greedy-choice](11-greedy-choice.svg)

~~~latex
c^*=\arg\max_c |C_c(V)|.
~~~

## 12 — delta-time

![delta-time](12-delta-time.svg)

~~~latex
\Delta t=\min(0.05,(t_{\rm now}-t_{\rm prev})/1000)
~~~

## 13 — rotation

![rotation](13-rotation.svg)

~~~latex
\theta_{t+1}=(\theta_t+\omega\Delta t)\bmod 2\pi,
~~~

## 14 — time-budget

![time-budget](14-time-budget.svg)

~~~latex
b\leftarrow b+\Delta t\cdot(30+\min(12,2\ell))\cdot s,
~~~

## 15 — step-count

![step-count](15-step-count.svg)

~~~latex
k=\min(10,\lfloor b\rfloor),\qquad b\leftarrow b-k.
~~~

## 16 — rotation-matrix

![rotation-matrix](16-rotation-matrix.svg)

~~~latex
R_z(\theta)=\begin{bmatrix}
\cos\theta&-\sin\theta&0\\
\sin\theta&\cos\theta&0\\
0&0&1
\end{bmatrix}.
~~~

## 17 — projection-matrix

![projection-matrix](17-projection-matrix.svg)

~~~latex
\begin{bmatrix}u\\v\end{bmatrix}
=s\begin{bmatrix}1&0&0\\0&0.43&-0.88\end{bmatrix}
R_z(\theta)
\begin{bmatrix}x-N/2\\y-N/2\\z\end{bmatrix}
+\begin{bmatrix}b_x\\b_y\end{bmatrix}.
~~~

## 18 — depth-key

![depth-key](18-depth-key.svg)

~~~latex
D(x,y,z)=0.88(x\sin\theta+y\cos\theta)+0.43z.
~~~

## 19 — lerp

![lerp](19-lerp.svg)

~~~latex
\operatorname{lerp}(a,b,q)=a+(b-a)q.
~~~

## 20 — leg-motion

![leg-motion](20-leg-motion.svg)

~~~latex
w_k(t)=1.8\sin(38t+1.9k).
~~~

## 21 — midi-frequency

![midi-frequency](21-midi-frequency.svg)

~~~latex
f(n)=440\,2^{(n-69)/12}\ \mathrm{Hz}.
~~~

## 22 — sound-wave

![sound-wave](22-sound-wave.svg)

~~~latex
x(t)=g(t)\sin(2\pi f t).
~~~

## 23 — bellman

![bellman](23-bellman.svg)

~~~latex
J_t(S)=\min_{a\in\mathcal U(S)}\{c(S,a)+J_{t+1}(T(S,a))\}.
~~~

## 24 — logistic

![logistic](24-logistic.svg)

~~~latex
\Pr(\mathrm{win}\mid X)=\sigma(\beta_0+X^\top\beta),\qquad\sigma(z)=\frac{1}{1+e^{-z}}.
~~~
