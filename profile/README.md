<p align="center">
  <a href="https://5060solutions.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/5060-Solutions/.github/main/profile/images/banner-dark.svg" />
      <img src="https://raw.githubusercontent.com/5060-Solutions/.github/main/profile/images/banner-light.svg" alt="5060 Solutions, voice and calling software: Aria, the softphone on every device, and AriaRoute, the hosted cloud PBX" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://aria-softphone.com"><img src="https://img.shields.io/badge/aria--softphone.com-8b5cf6?style=flat-square" alt="aria-softphone.com" /></a>
  <a href="https://ariaroute.com"><img src="https://img.shields.io/badge/ariaroute.com-6366f1?style=flat-square" alt="ariaroute.com" /></a>
  <a href="https://5060solutions.com"><img src="https://img.shields.io/badge/5060solutions.com-0EA5E9?style=flat-square" alt="5060solutions.com" /></a>
  <a href="mailto:sales@5060solutions.com"><img src="https://img.shields.io/badge/sales%405060solutions.com-141B2D?style=flat-square" alt="sales@5060solutions.com" /></a>
</p>

<p align="center">
  We build the whole call: SIP and RTP stacks in Rust,<br/>the softphones people hold, and the cloud PBX they register to.<br/>
  <sub>Denver, Colorado. 5060 is the SIP port.</sub>
</p>

## Products

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://aria-softphone.com">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/5060-Solutions/.github/main/profile/images/aria-dark.webp" />
          <img src="https://raw.githubusercontent.com/5060-Solutions/.github/main/profile/images/aria-light.webp" alt="The same encrypted call on an Android phone, the Aria desktop app and an iPhone" width="100%" />
        </picture>
      </a>
      <h3><img src="https://raw.githubusercontent.com/5060-Solutions/aria/main/public/icon.png" alt="" width="22" align="absmiddle" />&nbsp; Aria</h3>
      <b>Business calling on every device.</b> One softphone for your desk, your phone and your wrist, with your extension, business number, texts and voicemail on all of them.
      <br/><br/>
      <sub>macOS &middot; Windows &middot; Linux &middot; iPhone &middot; Apple&nbsp;Watch &middot; Android &middot; Wear&nbsp;OS</sub>
      <br/><br/>
      <a href="https://aria-softphone.com"><img src="https://img.shields.io/badge/Download_for_desktop-8b5cf6?style=for-the-badge" alt="Download for desktop: macOS, Windows and Linux" height="32" /></a>
      <br/>
      <a href="https://apps.apple.com/app/id6840804628"><img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" alt="Download on the App Store" height="36" /></a>
      <a href="https://play.google.com/store/apps/details?id=com.solutions5060.aria"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="53" align="top" /></a>
      <br/>
      <a href="https://github.com/5060-Solutions/aria">5060-Solutions/aria</a> &middot; <a href="https://github.com/5060-Solutions/aria-ios">aria-ios</a> &middot; <a href="https://github.com/5060-Solutions/aria-android">aria-android</a>
      <br/>
      <sub>Free for personal and non-commercial use. Business licenses from <a href="mailto:sales@5060solutions.com">sales@5060solutions.com</a>.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://ariaroute.com">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/5060-Solutions/.github/main/profile/images/ariaroute-dark.svg" />
          <img src="https://raw.githubusercontent.com/5060-Solutions/.github/main/profile/images/ariaroute-light.svg" alt="A call to your number goes through the auto-attendant to the sales ring group, which rings Aria on a Mac, an iPhone and a desk phone" width="100%" />
        </picture>
      </a>
      <h3>AriaRoute</h3>
      <b>The hosted cloud PBX.</b> Numbers, extensions, auto-attendant, queues, voicemail and recording, on telephony infrastructure we wrote and operate ourselves.
      <br/><br/>
      <ul>
        <li>Aria on every plan, set up from a QR code</li>
        <li>Move calls between devices, business texting and visual voicemail in Aria</li>
        <li>Desk phones from six vendors, provisioned automatically</li>
        <li>E911 with validated addresses; TLS and SRTP</li>
      </ul>
      <a href="https://ariaroute.com"><img src="https://img.shields.io/badge/Visit_ariaroute.com-6366f1?style=for-the-badge" alt="Visit ariaroute.com" height="32" /></a>
      <br/>
      <sub>From $19.99 per user per month, with a 14-day free trial. <a href="https://ariaroute.com/pricing">Pricing</a></sub>
    </td>
  </tr>
</table>

## Open libraries

The Rust building blocks under Aria, published under permissive licenses.

<table>
  <tr>
    <th align="left" width="30%">Library</th>
    <th align="left">What it does</th>
    <th align="left" width="22%">Used by</th>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/5060-Solutions/rtp-engine"><b><code>rtp-engine</code></b></a><br/><img src="https://img.shields.io/badge/Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust" /><br/><img src="https://img.shields.io/badge/license-MIT_or_Apache--2.0-0EA5E9?style=flat-square" alt="License: MIT or Apache-2.0" /></td>
    <td valign="top">RTP media for VoIP: G.711, G.722, G.729 and Opus, RTP/RTCP, SRTP, jitter buffer, audio devices and echo cancellation. On <a href="https://crates.io/crates/rtp-engine">crates.io</a>.</td>
    <td valign="top"><sub>Aria desktop, aria-mobile-core</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/5060-Solutions/5060-sip"><b><code>5060-sip</code></b></a><br/><img src="https://img.shields.io/badge/Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust" /><br/><img src="https://img.shields.io/badge/license-MIT-0EA5E9?style=flat-square" alt="License: MIT" /></td>
    <td valign="top">SIP message parsing and building with typed headers: crate <code>sip-5060</code>, a maintained fork of rsip.</td>
    <td valign="top"><sub>Aria desktop, aria-push-gateway</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/5060-Solutions/aria-mobile-core"><b><code>aria-mobile-core</code></b></a><br/><img src="https://img.shields.io/badge/Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust" /><br/><img src="https://img.shields.io/badge/license-MIT_or_Apache--2.0-0EA5E9?style=flat-square" alt="License: MIT or Apache-2.0" /></td>
    <td valign="top">The shared engine of the iPhone and Android apps: SDP, RTP media and the gateway client, with UniFFI bindings for Swift and Kotlin.</td>
    <td valign="top"><sub>aria-ios, aria-android</sub></td>
  </tr>
</table>

<details>
<summary><b>Forks we maintain, and where to install Aria from</b></summary>
<br/>

| Repository | Why it exists |
| :-- | :-- |
| [webrtc-audio-processing](https://github.com/5060-Solutions/webrtc-audio-processing) | Fork of tonarino/webrtc-audio-processing (BSD-3-Clause) with a fix that lets the echo canceller build with MSVC, for Aria on Windows. |
| [aria-vendor](https://github.com/5060-Solutions/aria-vendor) | Patched `whisper-rs-sys` and `llama-cpp-sys-2` so whisper.cpp and llama.cpp share one ggml in Aria's on-device transcription and summaries. |
| [homebrew-tap](https://github.com/5060-Solutions/homebrew-tap) | `brew install --cask 5060-solutions/tap/aria` |
| [aur-aria-softphone-bin](https://github.com/5060-Solutions/aur-aria-softphone-bin) | Mirror of the AUR package `aria-softphone-bin`. |

</details>

## For businesses

> [!TIP]
> **Aria is free for personal and other non-commercial use. Using it at work needs a commercial license.**
>
> - **Commercial licenses** for Aria, per seat.
> - **Branded and custom builds**: Aria with your name and logo, or integrated with your tools.
> - **[AriaRoute](https://ariaroute.com)**, the hosted cloud PBX, where Aria is at its best.
> - **Telephony engineering**: SIP and RTP in Rust, Asterisk, FreeSWITCH and Kamailio systems, and voice agents.
>
> Write to **[sales@5060solutions.com](mailto:sales@5060solutions.com)**.

<br/>

<p align="center">
  <a href="https://5060solutions.com"><img src="https://raw.githubusercontent.com/5060-Solutions/.github/main/brand/5060-mark.svg" alt="5060 Solutions" width="40" /></a>
  <br/>
  <sub><a href="https://5060solutions.com">5060solutions.com</a> &nbsp;&middot;&nbsp; <a href="https://aria-softphone.com">aria-softphone.com</a> &nbsp;&middot;&nbsp; <a href="https://ariaroute.com">ariaroute.com</a> &nbsp;&middot;&nbsp; <a href="mailto:sales@5060solutions.com">sales@5060solutions.com</a></sub>
</p>
