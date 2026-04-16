# Pattern:

The `MinPattern` involves dividing critical chunk of software into easy to digest and read modules, for example:

- `minkernel` <-- Core NeKernel.
- `bootz` <-- BootZ Loader.
- `chk.efi` <-- BootZ check module.

## Rationale:

This is to prevent security vulnerabilities and allow greater expansion of the software.