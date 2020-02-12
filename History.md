XCrypto is a *non-standard* RISC-V extension.  Over time, it has
evolved along various branches
(each identified by an associated major version):

- The (now abandoned)
  `0.x.y` branch
  represents an initial prototype.
  It can be characterised as deliberately disjoint from the RISC-V 
  base ISA(s), and so, in concept, aligned with implementation as a 
  separate co-processor.

- The (current)
  `1.x.y` branch
  represents a refinement of `0.x.y`.
  It can be characterised as taking the functionality from `0.x.y`, 
  but integrating inline with vs. alongside the RISC-V base ISA(s), 
  i.e., in the form of a conventional ISA vs. a co-processor.

The long-term goal is to develop the `1.x.y` branch, ultimately
using it as a basis for a *standard* (i.e., "official") RISC-V 
extension proposal.



- *Originally* this was a 
  [monorepo](https://en.wikipedia.org/wiki/Monorepo)
  that housed *all* resources in one place.

- For the `v0.15.0` release, it was re-rorganised as a container where each
  resource was housed in dedicated submodule.

- For the `v1.0.0` release, it was re-organised again.

  - Some submodules (`xcrypto-rtl`, `xcrypto-spec`) were merged back into
    the top level repository.

  - The `xcrypto-ref` submodule was dropped, as it was an implementation
    of the old `v0.15.0` version.
    This was replaced with references to the new `scarv-cpu` and
    `scarv-soc` repositories, which implement the new `v1.0.0` branch.
