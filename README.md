# ArmSmmu4K

ARM SMMU translation with 4 KiB pages. Map firmware MMIO with `ArmSmmu4KDevice` in the range's
`writeback` field to select Device-nGnRnE memory. Device ranges are execute-never.

used by the GPU and storage SMMU paths on sheng.

Build and interface details: [documentation](https://unixnu.com/reference/components). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
