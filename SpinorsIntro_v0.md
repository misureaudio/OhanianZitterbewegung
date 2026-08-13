# Spinors: intro v0

Spinors are the mathematical objects that make electron spin possible, and they are best understood first as a response to rotation.

In ordinary space a vector is what you get when you rotate an arrow. Rotate it by $360^\circ$ and you are back where you started. A spinor is the square root of that operation. Under a rotation in 3-space it transforms not by the usual rotation matrix $R\in SO(3)$ but by a matrix $U\in SU(2)$ which is the double cover of $SO(3)$. That means

* $U(\theta = 2\pi)= -{\bf 1}$,
* $U(\theta = 4\pi)= +{\bf 1}$.

A spinor returns to itself only after a $720^\circ$ rotation. This is not a curiosity: it is the mathematical expression of the experimental fact that the electron's spin-$1/2$ wave function changes sign under $2\pi$ rotation and only becomes single valued after $4\pi$. No ordinary vector or tensor can do that.

Formally a spinor is an element of a complex vector space that carries a representation of the Spin group, $Spin(1,3)$ in Minkowski space, the double cover of the Lorentz group $SO^+(1,3)$. In the Dirac theory the relevant space is 4-dimensional complex. A Dirac spinor field is

$$
\psi(x)=\begin{pmatrix}\psi_A\\ \psi_B\end{pmatrix},\qquad 
\psi_A,\psi_B\in\mathbb{C}^2,
$$

a 4-component complex field over spacetime. The components have no direct classical meaning individually; only Lorentz invariant bilinears such as $\bar\psi\psi$, $\bar\psi\gamma^\mu\psi$ and $\bar\psi\sigma^{\mu\nu}\psi$ are observable. The Dirac matrices $\gamma^\mu$ provide the linear map between spinor space and the Clifford algebra $Cl_{1,3}$, so that $\psi$ can be seen as a section of the spinor bundle $S\to M$ associated to the Lorentz frame bundle.

Physically the spinor encodes both the charge current $j^\mu=\bar\psi\gamma^\mu\psi$ and the spin density $S^{\lambda\mu\nu}=\tfrac{i}{2}\bar\psi\gamma^\lambda\sigma^{\mu\nu}\psi$. It is the spinor structure that allows a local field to carry intrinsic angular momentum. The canonical energy-momentum tensor built from $\psi$ is not symmetric, and the antisymmetric part is precisely the spin current. That is why the Belinfante improvement and the Gordon decomposition, which split the current into a convection part and a divergence of a spin part, can be performed at all: the spinor has a natural bivector structure $\bar\psi\sigma^{\mu\nu}\psi$ which is absent for ordinary vector fields.

In short, a spinor is not a small arrow in space. It is a geometric object that transforms under the double cover of rotations and Lorentz boosts, and whose bilinears give the energy-momentum, charge and angular momentum densities of a relativistic quantum field. It is that double-valuedness under rotation that forces the electron to have spin $1/2$, and it is the spatial structure of the spinor field $\psi(x)$ that Ohanian identifies with a circulating flow of energy-momentum.
