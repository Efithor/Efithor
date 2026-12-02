# Kyle Johntz Connor

This is my personal account - my work account is [SemiKyle](https://github.com/SemiKyle)

[nodeorange.com](https://www.nodeorange.com) |
[Substack](https://efithorsjetsampatch.substack.com) |
[LinkedIn](https://www.linkedin.com/in/kyle-johntz-connor/) |
[X](https://x.com/Efithor) |
[Bluesky](https://bsky.app/profile/nodeorange.com)

## Projects

- **[ozaki-jax](https://github.com/Efithor/ozaki-jax)**: FP64-accurate linear algebra
  on BF16/FP32 hardware (TPU) via Ozaki
- **[podtrack](https://github.com/Efithor/podtrack)**: Runpod pod management tooling for agents (good for leaving agents to do science unattended)

## Contributions to gpu4pyscf

GPU-accelerated computational materials science is fun

Merged upstream in [pyscf/gpu4pyscf](https://github.com/pyscf/gpu4pyscf):

**Library Performance**
- GPU-accelerated GTH pseudopotential's non-local term for nuclear gradients
  ([#740](https://github.com/pyscf/gpu4pyscf/pull/740)) and Fock-build path
  ([#765](https://github.com/pyscf/gpu4pyscf/pull/765)).
- Forward density collocation kernel optimization
  ([#779](https://github.com/pyscf/gpu4pyscf/pull/779)).
- Repair of FP32 multigrid collocation kernels
  ([#855](https://github.com/pyscf/gpu4pyscf/pull/855)).

**Physical Correctness**
- Integer overflow in PBC CUDA kernels fix
  ([#727](https://github.com/pyscf/gpu4pyscf/pull/727),
  [#1081](https://github.com/pyscf/gpu4pyscf/pull/1081)).
- Wrong FFTDF results for bases with f/g orbitals
  ([#729](https://github.com/pyscf/gpu4pyscf/pull/729)).
- k-point gradient weights in unrestricted PBC DFT when having multi k-points
  ([#856](https://github.com/pyscf/gpu4pyscf/pull/856)).
- Non-contiguous from `cupy.einsum`
  ([#904](https://github.com/pyscf/gpu4pyscf/pull/904)).
