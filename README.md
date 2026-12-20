# android_kernel_common

Mirror of [android.googlesource.com/kernel/common](https://android.googlesource.com/kernel/common).

## Branches

- `android16-6.12-2025-12` — synced by GitHub Actions
- `android16-6.12-2025-09`
- `6.12`

## Auto-sync

The workflow [`.github/workflows/sync-kernel.yml`](.github/workflows/sync-kernel.yml):

- can be triggered manually from the **Actions** tab (optional `ref` input),
- clones the selected upstream branch (full history),
- pushes commits oldest-to-newest in batches of 20,000 commits,
- resumes from the last pushed batch if interrupted,
- force-pushes the final upstream tip to the same-named branch in this repository.

Manual run with GitHub CLI:

```bash
gh workflow run sync-kernel.yml --repo usermahiro/android_kernel_common --ref main -f ref=android16-6.12-2025-12
```
