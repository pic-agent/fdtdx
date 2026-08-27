# pic-agent downstream build

This branch packages a narrowly scoped, validated repair on top of official
FDTDX `v0.6.2` (`bf7e45a406c8ee6026daa95bec6fbb57e4f595ca`). It is identified as
`0.6.2+picagent.1` so execution records cannot confuse it with the unmodified
upstream release.

The repair lets single-device material initialization donate destination buffers
while preserving the existing multi-device sharding path. PML extension uses the
same destination-donation primitive and reconstructs the immutable array
container after donation.

The retained validation includes:

- 49 focused tests and the complete upstream unit suite (1,954 passed);
- GPU buffer-alias probes for all new donation helpers;
- exact setup equality against stock FDTDX 0.6.2;
- exact bit-for-bit parity for the reviewed straight-waveguide physics run; and
- completion of the exact 10/12/14-cell directional-coupler build corpus,
  including the formerly failing 12-cell case.

The durable evidence, failure history, source patch, hashes, and measured memory
peaks are recorded under
`simulation_routing/validation/2026-08-27-fdtdx-single-device-donation-v1` in
the `pic-agent/project-context` repository.

This downstream build is not an upstream acceptance claim and does not establish
a portable memory envelope. General changes should continue to target the
official project at <https://github.com/ymahlau/fdtdx>.
