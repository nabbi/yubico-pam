# Upstream EOL Status and Ecosystem Outlook

> **Notice:** This document summarizes research conducted in May 2026 into the status of
> the `yubico-pam` upstream project and the broader Yubico OTP ecosystem. Where information
> is confirmed by official Yubico sources, it is marked **[CONFIRMED]**. Where it is based
> on inference, community reports, or indirect signals, it is marked **[UNCONFIRMED]** or
> **[SPECULATION]**. This document will become stale — verify dates against the
> [Yubico EOL Products page](https://www.yubico.com/support/terms-conditions/yubico-end-of-life-policy/eol-products/)
> before acting on any information here.

---

## 1. `yubico-pam` Repository Status

**[CONFIRMED]** The upstream GitHub repository at https://github.com/Yubico/yubico-pam was
**archived (read-only) on February 20, 2025** by the Yubico organization. No new issues can
be filed and no pull requests can be merged upstream.

**[CONFIRMED]** Yubico formally declared `yubico-pam` End-of-Life on **March 12, 2020**,
with the announcement made on **March 12, 2019**. This is listed on the Yubico EOL Products
page. The URL `https://developers.yubico.com/yubico-pam/` now redirects to that page.

**[CONFIRMED]** The official recommended replacement is
[pam-u2f](https://github.com/Yubico/pam-u2f), which implements FIDO2/U2F authentication
and is actively maintained by Yubico.

**[UNCONFIRMED]** Yubico gave no public written explanation for the decision to EOL the
project. No blog post, press release, or forum announcement has been found stating why.
The EOL table entry on their support site is the closest thing to an official statement.

---

## 2. Why It Was EOL'd

**[CONFIRMED]** Yubico OTP is based on symmetric AES-128 cryptography validated against a
cloud service (YubiCloud). It is not phishing-resistant and requires a network call for
online validation.

**[CONFIRMED]** FIDO2/WebAuthn — the technology behind `pam-u2f` — uses asymmetric
cryptography, is phishing-resistant, and works offline. All new Yubico product lines are
FIDO2-first.

**[SPECULATION]** The implied but never explicitly stated reason for the EOL is Yubico's
industry-wide shift from OTP-based authentication to FIDO2. This is consistent with a
systematic wind-down of the entire OTP software ecosystem between 2019–2026 (see §3).

---

## 3. The OTP Ecosystem Collapse Timeline

The table below shows the progressive EOL of every Yubico-maintained component in the OTP
stack. Dates marked **[CONFIRMED]** come directly from the Yubico EOL Products page or
official support articles. Dates marked **[UNCONFIRMED]** are sourced from GitHub archive
notices or community reports and have not been independently verified against official
documentation.

| Component | Event | Date | Source |
|---|---|---|---|
| YubiCloud 1.0 | EOL → consolidated to v2.0 | 2021-04-04 | **[CONFIRMED]** Yubico EOL page |
| YK-VAL (`yubikey-val`) | Officially EOL'd, GitHub archived | 2021-04-26 / 2021-04-24 | **[CONFIRMED]** Yubico support article |
| YK-KSM (`yubikey-ksm`) | Officially EOL'd, GitHub archived | 2021-04-26 / 2021-04-24 | **[CONFIRMED]** Yubico support article |
| `yubico-c-client` | GitHub archived | 2021-05-04 | **[UNCONFIRMED]** GitHub archive notice |
| `yubico-perl-client` | EOL | 2022-05-04 | **[CONFIRMED]** Yubico EOL page |
| `yubico-dotnet-client` | EOL | 2022-05-04 | **[CONFIRMED]** Yubico EOL page |
| `yubico-java-client` | EOL | 2022-05-03 | **[CONFIRMED]** Yubico EOL page |
| `yubikey-personalization` | EOL announced | 2025-02-19 | **[CONFIRMED]** Yubico EOL page |
| `yubico-pam` | GitHub archived | 2025-02-20 | **[CONFIRMED]** GitHub repository |
| `yubico-c` (libyubikey) | Support ends | **2026-02-19** | **[CONFIRMED]** Yubico EOL page |
| `python-yubico` | Support ends | **2026-02-19** | **[CONFIRMED]** Yubico EOL page |
| `yubikey-personalization` | Support ends | **2026-02-19** | **[CONFIRMED]** Yubico EOL page |
| YubiCloud (api.yubico.com) | No EOL announced | — | **[CONFIRMED]** Still operational as of May 2026 |

**Near-term risk:** `yubico-pam` has a runtime dependency on `libyubikey` (`yubico-c`).
That library's support ends **February 19, 2026** — any CVE discovered after that date
will receive no upstream fix.

---

## 4. YubiCloud — Will It Be Shut Down?

**[CONFIRMED]** YubiCloud (`api.yubico.com`) is **operational as of May 2026**. The Yubico
status page shows no incidents. No shutdown or EOL date has been announced.

**[CONFIRMED]** The YubiKey 5 Series ships from the factory with OTP Slot 1 pre-programmed
and registered to YubiCloud. Shutting down YubiCloud would affect every YubiKey 5 ever
sold, requiring significant advance notice and migration guidance.

**[CONFIRMED]** Services such as [Passbolt](https://www.passbolt.com/docs/admin/authentication/mfa/yubikey/)
have a hard documented dependency on YubiCloud with no self-hosted fallback (YK-VAL/YK-KSM
were EOL'd in 2021).

**[SPECULATION]** Given these dependencies, a YubiCloud shutdown is unlikely in the short
term, but is a plausible long-term risk. Yubico has provided no public commitment to keeping
YubiCloud operational indefinitely. Any fork of `yubico-pam` using online validation
depends on YubiCloud remaining available.

---

## 5. Hardware with Yubico OTP Support

### Currently Sold — OTP Supported, No EOL/EOS Announced

All information in this section is **[CONFIRMED]** from the YubiKey 5 Technical Manual and
Yubico product pages.

Both the standard and FIPS variants of the YubiKey 5 Series support Yubico OTP via two
programmable slots. Slot 1 is factory pre-programmed with a YubiCloud-registered OTP
credential. Slot 2 is empty.

| Model | Connector | NFC | Yubico OTP | EOS/EOL |
|---|---|---|---|---|
| YubiKey 5 NFC | USB-A | Yes | Yes (2 slots) | None announced |
| YubiKey 5C NFC | USB-C | Yes | Yes (2 slots) | None announced |
| YubiKey 5Ci | USB-C + Lightning | No | Yes (2 slots) | None announced |
| YubiKey 5C | USB-C | No | Yes (2 slots) | None announced |
| YubiKey 5 Nano | USB-A | No | Yes (2 slots) | None announced |
| YubiKey 5C Nano | USB-C | No | Yes (2 slots) | None announced |
| YubiKey 5 NFC FIPS | USB-A | Yes | Yes (2 slots) | None announced |
| YubiKey 5C NFC FIPS | USB-C | Yes | Yes (2 slots) | None announced |
| YubiKey 5Ci FIPS | USB-C + Lightning | No | Yes (2 slots) | None announced |
| YubiKey 5C FIPS | USB-C | No | Yes (2 slots) | None announced |
| YubiKey 5 Nano FIPS | USB-A | No | Yes (2 slots) | None announced |
| YubiKey 5C Nano FIPS | USB-C | No | Yes (2 slots) | None announced |

### Currently Sold — No OTP Support

**[CONFIRMED]** The following current product lines have **no OTP slots**:

| Series | OTP | Protocols |
|---|---|---|
| Security Key NFC (Black) | No | FIDO2/U2F only |
| Security Key C NFC (Black) | No | FIDO2/U2F only |
| Security Key NFC Enterprise Edition | No | FIDO2/U2F only |
| YubiKey Bio FIDO Edition (USB-A, USB-C) | No | FIDO2/U2F only |
| YubiKey Bio Multi-Protocol Edition (USB-A, USB-C) | No | FIDO2/U2F + PIV — **still no OTP** |

The Bio Multi-Protocol Edition (released November 2024) added PIV/smart card while
**deliberately excluding** Yubico OTP, OATH-TOTP, OATH-HOTP, and OpenPGP. This is a
product design choice, not a hardware limitation, and is the clearest signal of Yubico's
strategic direction.

### Recently Discontinued — Had OTP Support

**[CONFIRMED]** from the Yubico EOL Products page:

| Model | EOS/EOL | OTP |
|---|---|---|
| YubiKey 5 CSPN series (6 variants, French govt. cert.) | 2024 | Yes |
| YubiKey 4 FIPS series (4 variants) | 2021 | Yes |
| YubiKey 5A | 2021 | Yes |
| YubiKey 4 / 4 Nano / 4C / 4C Nano | 2018 | Yes |
| YubiKey NEO | 2018 | Yes |

---

## 6. Downstream Distribution Status

**[CONFIRMED]** As of May 2026, `yubico-pam` (packaged as `libpam-yubico`, `pam_yubico`,
or `yubico-pam`) remains in active distribution repositories despite upstream archival:

| Distribution | Package | Status |
|---|---|---|
| Debian (sid) | `libpam-yubico` | Still packaged |
| Arch Linux | `yubico-pam` | Still packaged |
| Alpine Linux | `yubico-pam` | Still packaged |
| Fedora | `pam_yubico` | Still packaged |

No downstream distribution has announced removal of the package. Distributions typically
follow their own security triage processes for archived upstream packages.

---

## 7. Summary Assessment

**[CONFIRMED facts]**

- `yubico-pam` upstream is archived and will receive no further patches from Yubico.
- The entire OTP software stack has been EOL'd between 2021–2026.
- `libyubikey` support ends **February 19, 2026** — a direct dependency of this module.
- YubiCloud is still running with no announced shutdown date.
- Only the YubiKey 5 series (standard and FIPS) supports Yubico OTP among currently sold hardware.
- No new Yubico product line released after 2021 includes OTP support.

**[SPECULATION]**

- YubiCloud will eventually be shut down, but no timeline is known. The embedded YubiCloud
  credentials on every shipped YubiKey 5 make an unannounced shutdown unlikely.
- Future YubiKey generations (post-5 series) may omit OTP slots entirely, following the
  pattern set by the Bio series.
- Yubico has internally completed a full transition to FIDO2/passwordless authentication
  (confirmed July 2025 blog post), suggesting OTP is not part of their internal roadmap.

---

*Research conducted May 2026. Verify all dates at the
[Yubico EOL Products page](https://www.yubico.com/support/terms-conditions/yubico-end-of-life-policy/eol-products/)
before relying on this document.*
