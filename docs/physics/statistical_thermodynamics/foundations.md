# Foundations

## Classical vs. Statistical Thermodynamics
Classical thermodynamics is the mathematical development of experimentally based laws. Despite its power it has limits:

* What is the origin of the laws?
* Only macroscopic events are explained.
* There are no 1st principle calculations of the macroscopic properties of systems.

Examples of such experimentally based laws include the Ideal Gas Law:

$$
    f(P, V, T) = 0
$$

or equivalently

$$
    PV = n RT
$$

where $R$ is determined from _experiment_.

In contrast, statistical thermodynamics assumes the _atomic nature of matter_ and deduces macroscopic properties from atomic properties. It can predict the collective behaviour of particles without knowing the behaviour of any one particle.

Quantum systems are conceptually easier to work with in thermodynamics, for example, by taking the postulates of quantum mechanics and one additional assumption about probability (that each microstate has equal likelihood) we get a function with the same properties as **entropy**. However, these systems can be **computationally complex!**

## Thermodynamic Equilibrium
A system is in thermodynamic equilibrium when there is no net flow of energy or matter between it and its surroundings. 

## Macrostates & Microstates
A **macrostate** of a system is any state where some constraining parameter of the system as a whole is known, for example pressure $P$, volume $V$, or temperature $T$. A macrostate is time-independent when the system is in thermodynamic equilibrium.

Each quantum state of a system is a separate and distinct **microstate**. Considering microstates, classical thermodynamics is conceptually harder as calculations rely on classical mechanics.

## Weakly Coupled Systems
In isolated systems (i.e. $V$ is constant), weak coupling means that the energy levels of a single part of the system are unchanged by weak interactions between the parts, _but_ the interactions are strong enough for the _system_ to come to a common $T$.

For example, quantum mechanics can calculate the properties of individual atoms in hydrogen gas, the single-particle microstates.

## Counting States
Statistical thermodynamics needs to know the number of microstates in a macrostate, _that's all_. Given the discrete nature of quantum mechanics, it is easy to count these states. The procedure is as follows:

1. Specify the _constraining parameter_ of the macrostate.
2. Determine the single particle states.
3. Determine whether particles are _localized_.

### Localized
If particles are **distinguishable** they are localized. Example: the magnetic nuclei of atoms in a solid. These are weakly coupled as their interactions are much weaker than their interactions with an external magnetic field. Lattice sites can be labelled.

### Non-Localized
The particles are **indistinguishable**. Example: the particles in a gas. The wave function of non-localized particles depends on if the particle is a boson or fermion.

Take the number of particles $N$ as even. As $N$ is very large, e.g. a microgram of material has $N \sim 10^{16}$, a difference of one is insignificant.