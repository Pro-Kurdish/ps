
<div align="center">

# Pro-Kurdish

<img src="includes/assets/icons/webkitty.svg" width="220" alt="IBRAHIM 0750 4058639 Logo">

**A modular collection of IBRAHIM-based exploit chains for the PlayStation 4.**


[Firmware Compatibility](#supported-by-this-repository)

</div>

---

## Features

### Core Exploit & Execution
- **Auto-detection:** Automatically detects console type and firmware version.
- **WebKit Exploits:** Entry point via the console's web browser using **PSFree**, **Bad Hoist**, **CSSFontFace** or **slopkit**.
- **Kernel Exploits:** Escalates privileges to kernel level using **Lapse**, **Netctrl**, **Relapse**, or **Sleirsgoevy's 6.7x**.
- **Payload Loader:** After successful kernel exploitation, payloads or listens for incoming payloads on port `9020`.
- **Barebone Jailbreak Experience option:** Executes the exploit in a minimal DOM footprint and automatically redirects back to the main page upon completion.
- **Firmware-Based Caching:** Caches *only* what your specific firmware version requires instead of caching everything offline.

### Interface & Customization
- **Themes & Layouts:** Customizable layout modes with independent theme options.
- **HEN Flavor Selector:** Toggle between **HEN** and **GoldHEN**, with integrated GoldHEN version selection.
- **Descriptive Payload Selection:** Clear descriptions and unsupported payload loading protection.
- **Multilingual Support:** Dynamic language switcher.

---

## Supported by this Repository

This table indicates firmware versions for which the *current version* of this repository provides a functional and tested exploit chain.

| Userland | Kernel | Firmware |
| :--- | :---: | :--- |
| **Have A Bad Time & <br> Stack Unitialized Read** | Bpf Double Free | 4.50 - 5.07 |
| **Bad Hoist** | sleirsgoevy's kexploit | 6.70 - 6.72 |
| **PSFree** | Lapse | 7.00 - 9.60 |
| **CSSFontFace** | Lapse | 7.00 - 11.02 |
| **CSSFontFace** | Netctrl | 9.00 - 11.02 |
| **Wobkot (Slopkit)**      | Lapse |   9.00 - 12.02 |
| **Wobkot (Slopkit)**      | Afterglow |   9.00 - 14.02 |
| **Slopkit**     | Lapse  |  10.00 - 12.02 |
| **Slopkit**     | Netctrl  |  12.50 - 13.00 |
| **Slopkit**     | Relapse  |  12.50 - 13.52 |
| **Slopkit**     | Afterglow  |  14.00 - 14.02 |
| **Slopkit** | Blackpool | 14.04 |
|  |  | 14.05 |
| **HEN Payload Loader** | - | 5.05 - latest |


