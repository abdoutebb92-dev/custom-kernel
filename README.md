# Infinix Hot 60i custom kernel

Experimental GitHub Actions build scaffold for the Infinix Hot 60i (X6728).

## Important

- This workflow does **not** assume a source URL or device defconfig. Supply the verified Infinix source repository and matching defconfig when manually starting the workflow.
- The initial workflow builds the upstream baseline only. It does not yet enable KVM/container options or package a flashable boot/vendor_boot image.
- Android 15 alone does not identify the exact kernel source revision. Verify the source against the device build before using any output.
- Never flash an artifact until its image format, partition target, AVB state, and recovery path are confirmed.

## Run

GitHub → Actions → **Hot 60i custom kernel** → Run workflow.

Inputs:
1. `source_url`: verified kernel source Git URL.
2. `source_ref`: matching branch/tag/commit.
3. `defconfig`: exact file under `arch/arm64/configs/`.
4. `build_target`: normally `Image`, subject to source build instructions.

The workflow uploads the image, resulting .config, and build metadata as an artifact.

## Next steps

After a successful baseline build, inspect the source's Kconfig and build instructions, then add compatible container/KVM options and device-specific packaging. Do not enable guessed options blindly.
