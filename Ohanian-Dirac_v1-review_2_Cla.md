# Ohanian-Dirac v1 review 2

I read through the full essay and checked its citations against sources. Here's the assessment.

## The physics itself is largely accurate and well-handled

The core technical argument is correct and represents real, standard material:

- The canonical vs. Belinfante-symmetrized energy-momentum tensor, and the fact that the antisymmetry of $T^{\mu\nu}_{\rm can}$ is exactly compensated by the divergence of the Dirac spin current — this is the genuine Belinfante-Rosenfeld construction, stated correctly.
- The Gordon decomposition of the Dirac current into convection + spin (curl) pieces, and the resulting momentum-density decomposition, are given in the standard form (up to convention-dependent factors, which the essay flags appropriately).
- The claim that the spin-current contribution to momentum density vanishes for plane waves ($\bar u \Sigma_k u$ = const ⟹ curl = 0) and only appears for wave packets is correct and is in fact the sharpest, most under-appreciated part of Ohanian's actual argument — good that the essay foregrounds it.
- The photon/circularly-polarized-wave analogy (Poynting vector, $L=\hbar$ per photon) is standard classical electrodynamics, correctly computed.
- The Zitterbewegung material ($v=c\alpha$, eigenvalues $\pm c$, frequency $2mc^2/\hbar$, radius $\sim\lambda_C$) is correct, and the order-of-magnitude estimate $L\approx\hbar$ is honestly flagged as approximate ("up to a factor of 1/2").
- The critical points — that the Gordon decomposition is representation-dependent (it doesn't survive the Foldy-Wouthuysen transform cleanly), that the classical relabeling doesn't touch the quantum spin *operator algebra* $[S_i,S_j]=i\hbar\epsilon_{ijk}S_k$ with its discrete $\pm\hbar/2$ spectrum, and that $j^0$ isn't positive-definite in general — are all genuine, substantive objections, not filler. This is the correct professional-physics critique of Ohanian's claim (essentially: it's a real and clarifying statement about *classical field* densities, but it doesn't dissolve the quantum-mechanical irreducibility of spin). That's a more careful and more accurate position than either of the two chat dialogs you showed me earlier, which tended to treat Ohanian's picture more uncritically.

Two places where the essay gets looser and more speculative:

- The fiber-bundle language ("the spin current is related to the curvature of the spin connection in the direction of the Lorentz generators") is evocative but not really a precise, citable statement — it reads as the essay's own gloss rather than an established result.
- The "topological approach" (spin arising from the second Stiefel-Whitney class of the spinor bundle) conflates two different things: $w_2=0$ is the *existence condition* for a spin structure on a manifold, not a mechanism that "gives rise to" the spin angular momentum of a specific particle. As stated, this is imprecise to the point of being misleading.

## The reference list has real, verifiable errors

This is the more serious problem. I checked several citations against the literature:

- **Ref 3, Gordon (1928)** — the essay cites "*Der Drehimpuls bei der Wellenmechanik des Elektrons*, Z. Phys. 48(7–8), 549–557." The actual paper containing the Gordon decomposition is **"Der Strom der Diracschen Elektronentheorie," Z. Phys. 50, 630–632 (1928)** — wrong title and wrong volume/pages.
- **Ref 6, Schrödinger (1930)** — the essay cites the title "*Eine diskrete isotrope Relativistische Quantenmechanik*." Schrödinger's actual 1930 Zitterbewegung paper (same journal, same page range 418–428, which the essay gets right) is titled **"Über die kräftefreie Bewegung in der relativistischen Quantenmechanik."** The title given is fabricated.
- **Ref 5, "Sokolov, A. P., & van der Mark, M. (2023)"** — the DOI/journal/volume/page (ECU2023‑14019, *Phys. Sci. Forum* 7(1), 23) correspond to a real paper titled "Physical Picture of Electron Spin" — but its actual author is **Siva Mythili Gonuguntla**, not "Sokolov & van der Mark." The bibliographic locator is real; the authorship is invented.

So 3 of the 10 references contain fabricated bibliographic details (title, authors, or both), while the surrounding numeric metadata (journal, volume, page) is often correct enough to look convincing. That's a classic hallucination pattern — plausible-sounding citations that don't survive a check — and it's a real accuracy problem for an essay written in this scholarly register, even though it doesn't affect the physics argument itself.

## Bottom line

- **Physics content:** Solid. The core derivations (Belinfante tensor, Gordon decomposition, plane-wave vanishing, FW representation-dependence, the quantum-operator-algebra objection) are accurate and the essay's critical stance toward Ohanian is, if anything, more careful and more correct than typical popular treatments.
- **Speculative asides** (fiber-bundle/spin-connection language, Stiefel-Whitney "topological" spin) are imprecise and shouldn't be taken as established results.
- **Citations:** Not reliable — at least three references have fabricated details. I'd treat every reference in this essay as needing independent verification before citing it elsewhere.
