Terminology / principles behind the naming scheme:

* An "orbital" refers to a specific single-particle state (within some symmetry group). E.g. `(n=1, ℓ='s', mℓ=0, ms=1/2)` or `(n=:a, κ='p_3/2', m=-3/2)`.
* Groups of orbitals are referred to as subshells. In the case where we're using angular momenum quantum numbers to label them, it is usually the `m` quantum numbers that are not specified. E.g.
  - `(n=2, ℓ='p')` refers to all six possible orbitals with those quantum numbers (`mℓ=(-1,0,1) × ms=(-1/2, 1/2)`).
  - `(n=:a, κ='p_1/2')` refers to the two possible orbitals where `m = (-1/2, 1/2)`.
* Saying "relativistic" or "non-relativistic" is not really that meaningful. You can always rotate between the two bases with Clebch-Gordan coefficients. Also, physically, you may want to use "relativistic" orbitals in non-relativitic theory (spin-orbit coupling) or "non-relativistic" orbitals in relativistic theory (figuring out dominant LS-coupled CSF for of a jj-coupled state).
* The purpose of the orbital types is to provide a _labelling scheme_ for a particular symmetry group or some other classification system.

## Abstract types

Top level type would be `AbstractOrbitalOrSubshell` (OK, it's a bit of a mouthful). It would have the following abstract subtypes:

```
AbstractOrbital <: AbstractOrbitalOrSubshell
AbstractSubshell <: AbstractOrbital
```

The difference between an orbital and a subshell is that `multiplicity(::AbstractOrbital) = 1` must always hold (orbitals are fully-qualified and represent exactly one function).

* One option is to consider orbitals to be a special case of a subshell, so we could have `AbstractSubshell` as the top level type.

## Atomic types

For atomic systems it is useful to distinguish between two different labelling schemes -- using `L` and `S` separately, and labelling with `κ`

```
JSubshell <: AbstractSubshell
LSSubshell <: AbstractSubshell
```

* `JSubshell` is the current `RelativisticOrbital` and `LSSubshell` is the current `Orbital`

We also need to have a way to represent single orbitals for each case, hence we would also have:

```
JOrbital <: AbstractOrbital
LSOrbital <: AbstractOrbital
```

* The J-orbitals also sort of (indirectly) use the `L` operator to label them quickly (each `(j,m)` has two distinct orbitals). Hence, the more correct label would be `JLOrbital` or `LJOrbital`. But that does not look very readable.

  In non-relativistic theory the dependence on `L` is explicit — the `j`-orbitals are created by coupling together ℓs-orbitals, restricting the set of "basis" orbitals to a subset with specific `ℓ`.

  I relativistic theory, however, you actually just need the `K` operator, so no need to explicitly define the `L` operator. Hence the "indirectly". So I guess `KappaOrbital`/`KappaSubshell` would be another possible name?

## Limitations

* We have no way to represent scalar functions (i.e. spatial orbitals; e.g. `(n,ℓ,m)`). But we can't do that right now either, as `multiplicity(::Orbital) = 2*(2ℓ + 1)`, meaning they are implicitly representing functions in the spatial×spin space.
* This loses the generic notion of "spin-orbitals", i.e. putting treating the spin space in a special way, which may have applications outside of atomic orbitals. But it feels like this is something that should be done with traits of some sort.
* We could still maintain a generic "spin-orbital" type and just have e.g. `const JOrbital = SpinOrbital{JSubshell}`, so we could maybe avoid some code duplication.

## `degeneracy` vs. `multiplicity`

We currently use the `degeneracy` function to count how many orbitals correspond to an instance of `Orbital`/`RelativisticOrbital`. Should this be changed to the `multiplicity`, since "degeneracy" implies equal energies?