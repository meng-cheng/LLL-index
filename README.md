# A continuum charge-transport index for the lowest Landau level

This project was inspired by Barry Bradlyn’s Haldane–Rezayi torus project
on GitHub (<https://github.com/bbradlyn/hr-torus-proof>).

In the paper cited as [7] in our manuscript, Bradlyn and his AI collaborators proved that
the gap above the ten Haldane–Rezayi zero modes on the torus closes in
the thermodynamic limit.

Our main contribution is a more streamlined proof that works directly
in the continuum. Under the direction of M. Cheng, ChatGPT (GPT-6 Astra)
developed the original continuum proof in early November 2026.

The physical intuition comes from Laughlin’s flux-threading argument.
Consider a gapped, spin-symmetric quantum Hall phase at filling $\nu=1/2$.
Adiabatically threading a $2\pi$ flux of $`\mathrm{U}(1)_{\uparrow}`$ through
one cycle of the torus amounts to transporting an Abelian anyon (the
“vison”) $`v_{\uparrow}`$ around the other cycle. An ordinary electromagnetic
flux quantum couples to both spins and pumps charge $1/2$ in units of
the electron charge. By spin-exchange symmetry, the two spin contributions
to this response are equal. Threading flux for the up spins alone thus
pumps charge $1/4$, so $`v_{\uparrow}`$ carries charge $1/4$ modulo one.

Fusion with $`v_{\uparrow}`$ permutes the anyon types, including non-Abelian
ones, by $`a\mapsto v_{\uparrow}\times a`$. Each step along an orbit increases
the electric charge by $1/4$ modulo one. Every orbit therefore has length
divisible by four. It follows that the number of anyon types, and hence
the ground-state degeneracy on the torus for even particle number, must
be a multiple of four.

The microscopic proof establishes this constraint without assuming a
topological field theory description or a spectral gap throughout the
flux-threading process.

Both [7] and the present work use the many-body charge-transport index
to constrain the number of low-energy states at a given filling. The
[original proof](https://github.com/bbradlyn/hr-torus-proof/tree/main/papers/hr)
constructs a redundant, spatially localized Parseval frame to embed the
lowest Landau level (LLL) into a two-dimensional lattice of auxiliary
fermionic modes. This makes standard lattice locality estimates available.

We embed the LLL into the original continuum one-particle Hilbert space.
This lets us count electrons of a given spin in a physical region of the
torus. An energy penalty for particles outside the LLL preserves the
low-energy spectrum. A variational argument also removes the need for a
bound on the energy spread of the lowest states.

For the Haldane–Rezayi Hamiltonian, we use the exact zero-mode count
proved in [7] and obtain the quantitative bound
$E_{11} = O((\log N)/\sqrt{N})$ for even particle number $N$ on
rectangular tori of bounded aspect ratio.

[Read the paper](main.pdf) · [LaTeX source](main.tex)
