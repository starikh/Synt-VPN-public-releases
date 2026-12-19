# Synthetic VPN: downloads

Synthetic VPN is a VPN client for iPhone, iPad, Mac, Windows and Android. It connects to your own servers and subscriptions (VLESS, VMess, Trojan, Shadowsocks, Hysteria2, WireGuard, AmneziaWG), and routing profiles decide which sites and apps use the VPN.

This repository holds only the files of the stable versions. The desktop apps look for their updates here.

## Download

These links always give the latest stable version:

| Platform | File |
|---|---|
| Android (most devices) | [SyntheticVPN-android-arm64-v8a.apk](https://github.com/starikh/Synt-VPN-public-releases/releases/latest/download/SyntheticVPN-android-arm64-v8a.apk) |
| Android (any device, larger file) | [SyntheticVPN-android-universal.apk](https://github.com/starikh/Synt-VPN-public-releases/releases/latest/download/SyntheticVPN-android-universal.apk) |
| Windows 10 1809+ and 11, x64 | [SyntheticVPN-windows-x64-setup.exe](https://github.com/starikh/Synt-VPN-public-releases/releases/latest/download/SyntheticVPN-windows-x64-setup.exe) |
| macOS 14+, Mac with Apple silicon | [SyntheticVPN-macos-arm64.dmg](https://github.com/starikh/Synt-VPN-public-releases/releases/latest/download/SyntheticVPN-macos-arm64.dmg) |
| iOS, unsigned, for self-signing | [SyntheticVPN-ios-unsigned.ipa](https://github.com/starikh/Synt-VPN-public-releases/releases/latest/download/SyntheticVPN-ios-unsigned.ipa) |

Every version with its notes is in [Releases](https://github.com/starikh/Synt-VPN-public-releases/releases). For the App Store and Google Play, see [keeped.cloud](https://keeped.cloud).

## Verify the files

Download `SHA256SUMS.txt` and `SHA256SUMS.txt.sig` of the release, and [allowed_signers](https://raw.githubusercontent.com/starikh/Synt-VPN-public-releases/main/allowed_signers) from this repository, into the folder with the file.

1. Check that the checksums are signed with our key (macOS, Linux, Git Bash on Windows):

   ```sh
   ssh-keygen -Y verify -f allowed_signers -I release@synthetic-vpn -n file -s SHA256SUMS.txt.sig < SHA256SUMS.txt
   ```

2. Check the file:

   ```sh
   sha256sum --ignore-missing -c SHA256SUMS.txt
   ```

   On Windows, `Get-FileHash <file>` in PowerShell shows the checksum to compare with `SHA256SUMS.txt`.

Fingerprints of our keys:

| Key | SHA-256 |
|---|---|
| Android signing certificate | `B1:7E:E1:83:5E:91:D8:DF:A1:8B:E7:04:5D:E6:50:B2:BB:77:7D:8C:65:4A:10:A2:25:22:74:14:F4:B1:83:EE` |
| Windows root certificate (Synthetic VPN Root CA, Paperlovers OÜ) | `8D:87:3D:24:C8:37:28:7D:7F:62:EB:7C:75:1E:13:BC:3B:6B:8F:1B:44:64:29:7D:60:D1:DA:25:AD:2F:0A:74` |
| Signature of `SHA256SUMS.txt` (Ed25519) | `SHA256:Q+RcbFx1li67L7ePgZMsqSCzAKgMtA/f0zN2ovbW3K0` |

The `.dmg` is signed with Developer ID (Paperlovers OÜ, `4GC99AF835`) and notarized by Apple.

## Open-source components

`SyntheticVPN-<version>-sbom.cdx.json` in every release lists them (CycloneDX); their licences are in the app, in Settings → About. The VPN core is a fork of Xray-core under MPL-2.0, and its source is [starikh/Xray-core](https://github.com/starikh/Xray-core).
