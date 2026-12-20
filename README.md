# KOReader on Kindle — Paperwhite 7th generation

[Español](README.es.md)

A documented device customization project: installing KOReader on a Kindle Paperwhite 7th generation (PW3), preserving the ability to launch it and integrating the device into a cross-device reading workflow.

This is a walkthrough of my December 2026 setup, not an original jailbreak. LanguageBreak, the hotfix, the launcher and KOReader belong to their respective upstream developers. No binaries, device identifiers or account information are redistributed.

## Outcome

- LanguageBreak jailbreak completed on the PW3.
- Hotfix applied; OTA-blocking status was checked on the device.
- KOReader installed and opened successfully after addressing a launch error.
- Progress-sync login completed after initial connection/authentication errors.
- Integration with the existing ebook workflow; metadata inconsistencies between devices remain a known limitation.

## Before doing anything

Identify the exact Kindle variant and firmware in Device Info. The original firmware number was not retained in this case study. LanguageBreak only supports eligible older firmware up to 5.16.2.1.1; do **not** assume all PW3 units are eligible. The process can erase content or leave the device unusable if performed incorrectly. Back up files, notes and settings; charge the Kindle; read the full device-specific instructions before proceeding; use only your own device or one you have permission to modify.

## Walkthrough

### 1. Compatibility and jailbreak

Use [Kindle Modding](https://kindlemodding.org/) to check the model/firmware, then read the [LanguageBreak upstream instructions](https://github.com/notmarek/LanguageBreak). For this PW3, the historical procedure involved demo mode and the language-selection stage. Follow the upstream sequence exactly; stop if your firmware or screen differs from the documented prerequisites. Do not mix jailbreak packages from different methods.

### 2. Post-jailbreak and persistence

Complete the matching hotfix and post-jailbreak instructions. The hotfix and MRPI packages are not interchangeable. In my setup, one package had initially been placed in the USB root; moving the MRPI-installable package into `mrpackages/` resolved that packaging issue. Only place a package there when its instructions explicitly require MRPI.

Verify the OTA protection according to the supported post-jailbreak guide before enabling network access. My historical OTA-status check reported the original updater executables absent and their backup copies present. That was a device-specific observation, not a universal proof that future updates cannot occur. Blocking updates also means missing security patches; keep the modified device isolated where practical.

### 3. Install KOReader

Read the [Kindle installation wiki](https://github.com/koreader/koreader/wiki/Installation-on-Kindle-devices). For legacy LanguageBreak devices, use the matching manual installer/launcher route in that guide. Download the package from [official releases](https://github.com/koreader/koreader/releases), selecting the build for the device and firmware (not solely the marketing name). Older PW3 firmware uses the legacy Kindle/PW2-family build where the compatibility table specifies it. Do not use KindleHF simply because it is newer.

After the required launcher is available, extract the KOReader archive with the `koreader/` and `extensions/` directories directly under the Kindle USB root, then install the documented compatible launcher. Safely eject, open the launcher and start KOReader. Verify that a genuine DRM-free EPUB opens and page turns work.

### 4. Set up reading progress

Open a book in KOReader. Find the progress synchronization plugin in the tools menu. Sign in with the same account and endpoint as the other readers, then choose the document-identification mode. My cross-device workflow had worked after switching identification from binary to filename. Filename matching requires identical unique filenames and can mistakenly match different editions; binary matching is preferable when the same file is available.

Read several pages on one device, synchronize, then open the same book on the other device and check the position. WebDAV distributes ebook files; it is not the progress-sync service itself.

### 5. Customize the reading experience

Configure the file manager (cover/grid mode where available), and set the standby/sleep-screen options to display the current book cover. These are configuration options to explore rather than verified outcomes of every device.

## Troubleshooting

| Issue encountered | What to check |
|---|---|
| Package is not offered for installation | Check the package type and directory; MRPI packages use the documented `mrpackages/` path. |
| KOReader launch returned exit code 127 | Recheck build compatibility, directory layout and launcher prerequisites; collect logs before retrying. The exact cause was not recorded. |
| Sync server returned 522 | Treat as upstream/network reachability; retry after verifying connectivity. |
| Unauthorized login | Verify endpoint and credentials; ensure registration/login on the same sync service. |
| Metadata differs across readers | Check identical file versions/filenames, EPUB metadata and client metadata extraction. Progress and metadata are separate. |

[Reconstruction and validation checklist](docs/verification.md)

## Skills demonstrated

Embedded device customization · firmware compatibility assessment · file permissions and package layout · log-based troubleshooting · cross-device synchronization · technical documentation

## References

[LanguageBreak](https://github.com/notmarek/LanguageBreak) · [Kindle Modding](https://kindlemodding.org/) · [KOReader wiki](https://github.com/koreader/koreader/wiki/Installation-on-Kindle-devices) · [Progress sync](https://github.com/koreader/koreader/wiki/Progress-sync)
