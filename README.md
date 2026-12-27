# RedMagic system.img (redmagic)

Compressed backup of `Redmagic/system.img` from
https://huggingface.co/datasets/IQHARRY7/my-files/tree/main/Redmagic

## Public download

Release: https://github.com/catui0041-alt/redmagic-system-img/releases/tag/v1

| File | Size (bytes) | SHA-256 |
|---|---|---|
| redmagic-system.img.xz.part-00 | 1992294400 | b61b3d696eb2a3820f5dee6bb9d5ab0bc512aa3c495b7dd5cc4af013c635c2aa |
| redmagic-system.img.xz.part-01 | 1992294400 | 487ad7ab002768825603113e6cdee219c195d6dcf6a9b983b962225e2a19cb1e |
| redmagic-system.img.xz.part-02 | 1992294400 | 33bd77ecf71e84c3ff255a1919fd8374407eb7eadf051fe3490df34717bebc38 |
| redmagic-system.img.xz.part-03 | 904073552 | 295ed3ea991c2ef433e58a2460e657102f7a6119981022bb24ffbde8beb1ca6d |

- Original: `system.img` — 9,239,789,568 bytes — SHA-256 `a355b971c0d7700495198547af5d408705c5321103d2cae781e8eaf9094d6b90`
- Archive: `xz -9e -T4` — 6,880,956,752 bytes — SHA-256 `6dcb29fde62e4ed2e5549375de01c39bdadbc6f0a398f5e67661dd6f42ca4d61`
- Split into 4 parts of 1900 MiB (last part smaller) to stay under the GitHub release asset limit (2 GiB).

## How to restore

```bash
# download all 4 parts into one folder, then:
cat redmagic-system.img.xz.part-* > redmagic-system.img.xz
sha256sum redmagic-system.img.xz
# expect: 6dcb29fde62e4ed2e5549375de01c39bdadbc6f0a398f5e67661dd6f42ca4d61
xz -d redmagic-system.img.xz
sha256sum system.img
# expect: a355b971c0d7700495198547af5d408705c5321103d2cae781e8eaf9094d6b90
```

Or in one pipe:

```bash
cat redmagic-system.img.xz.part-* | xz -d > system.img
sha256sum system.img
```

Note: the archive is 9 concatenated xz streams (one per 1 GiB source chunk). `xz -d` extracts them as one file.

## Download with curl

```bash
BASE=https://github.com/catui0041-alt/redmagic-system-img/releases/download/v1
for p in redmagic-system.img.xz.part-00 redmagic-system.img.xz.part-01 redmagic-system.img.xz.part-02 redmagic-system.img.xz.part-03; do
  curl -L -O "$BASE/$p"
done
```
