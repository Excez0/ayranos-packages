# ayranos-packages

Binary package repository of **AyranOS**, an Arch Linux based desktop distribution (personal project, early stage).
This repository contains no code. Packages, their signatures and source archives are assets of the `stable` release.

## Using the repository
On AyranOS the `ayranos-base` package sets this up. By hand:

```ini
# /etc/pacman.conf, as the last section
[ayranos]
SigLevel = Required
Server = https://github.com/Excez0/ayranos-packages/releases/download/stable
```

Packages and the database are signed. Signing key:

```text
AyranOS Package Signing
primary (certify only): 6F7A C4FB 9F81 2FE2 DA83  8087 CA4D E9A5 CB83 F045
signing subkey:         E059 4BA1 9BF7 6A18 DC31  E673 A5BA 8074 0A7E BCA4  (expires 2028-11-29; renewed before then)
```

Download the public key from the `stable` release, check that its fingerprint matches the one above, then trust it:

```sh
curl -LO https://github.com/Excez0/ayranos-packages/releases/download/stable/ayranos.gpg
gpg --show-keys --with-fingerprint ayranos.gpg      # must show 6F7A C4FB 9F81 2FE2 DA83  8087 CA4D E9A5 CB83 F045
sudo pacman-key --add ayranos.gpg
sudo pacman-key --lsign-key 6F7AC4FB9F812FE2DA838087CA4DE9A5CB83F045
```

The same key is in the `ayranos-keyring` package (`/usr/share/pacman/keyrings/ayranos.gpg`); installing it keeps the key
up to date when it is renewed.

## Licenses and source code
Every package carries the license of its upstream project (`pacman -Qi <package>`, `/usr/share/licenses`).
Architecture-independent `ayranos-*` packages (configuration, scripts, themes, keyring) ship their files in source form.

**GPL source:**
- For GPL-licensed binaries built from source, the complete corresponding source is published in the same release as `<pkgbase>-<version>.src.tar.gz`. It is the output of `makepkg --allsource`: upstream sources, patches, build configuration and the PKGBUILD.
- Packages covered: `linux-ayran`, `linux-ayran-headers`, `calamares`, `sddm-ayran`, `ayranos-calamares-datetime`.
- A binary is not published without its source archive.

**Written offer:** if a source archive is missing for any version published here, open an issue in this repository. The complete corresponding source for that version will be provided at no charge for at least three years after the version was last distributed here.

## Türkçe
AyranOS'un ikili paket deposu. Kod içermez; paketler, imzaları ve kaynak arşivleri `stable` sürümünün dosyalarıdır.

Açık anahtar `stable` sürümünde `ayranos.gpg` olarak durur; parmak izini yukarıdakiyle karşılaştırıp güvenin. GPL lisanslı paketlerin tam kaynağı aynı sürümde `.src.tar.gz` olarak durur. Eksik kaynak için bu repoda issue açabilirsiniz; kaynak en az üç yıl ücretsiz sağlanır.
