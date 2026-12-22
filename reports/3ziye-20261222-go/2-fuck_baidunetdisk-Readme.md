<h1 align="center">fuck_baidunetdisk</h1>

<p align="center">
  <strong>Baidu Netdisk client accelerated download tool</strong><br>
  <sub>Unlimited acceleration tickets · Unlimited acceleration time</sub>
</p>

<p align="center">
  <a href="https://github.com/Futureppo/fuck_baidunetdisk">Project</a> ·
  <a href="https://github.com/Futureppo/fuck_baidunetdisk/releases">Releases</a> ·
  <a href="LICENSE">License</a>
</p>

<p align="center">
  <a href="https://github.com/Futureppo/fuck_baidunetdisk/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Futureppo/fuck_baidunetdisk?display_name=tag&sort=semver"></a>
  <img alt="License" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey">
  <img alt="Go" src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&logoColor=white">
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/392561?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-392561" target="_blank" rel="noopener noreferrer"><img src="assets/trendshift-go-daily-3.svg" alt="Futureppo%2Ffuck_baidunetdisk | Trendshift" width="250" height="55"/></a>
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> | <a href="README.md">English</a> | <a href="README.ja.md">日本語</a>
</p>

---

> [!WARNING]
> **Read before use:** This tool installs a local CA certificate, modifies the client proxy or system hosts, listens on local ports, and terminates/restarts the Baidu Netdisk client process. These are high-privilege, high-risk operations. Be sure to read the full Disclaimer below; continued use means you have read and agree to it.

## Disclaimer

> Read this disclaimer in full before use. By downloading, running, or continuing to use this tool, you confirm that you understand and voluntarily accept all of the following. If you do not agree, stop using it immediately and delete this tool and related files.

1. **Unofficial nature**: This is a personal open-source project with no affiliation to Baidu or the official Baidu Netdisk team. It is not authorized, endorsed, or supported by them. Names and trademarks mentioned belong to their respective owners.
2. **Purpose**: This tool is for personal learning, research, and technical exchange only. It must not be used for commercial purposes, resale, paid downloading services, illegal profit, or any use that violates laws, regulations, or public order.
3. **Terms of service risk**: Using this tool may violate Baidu Netdisk's user agreement, terms of service, or operating rules, and may result in rate limiting, restricted features, abnormal membership benefits, warnings, or account bans.
4. **Data and account risk**: This tool uses a local proxy and an HTTPS man-in-the-middle certificate and rewrites specific requests. This mechanism may be abused, misconfigured, or leak the certificate private key, potentially causing interrupted downloads, corrupted files, data loss, privacy leakage, or exposure of account information. Do not use it on untrusted networks or devices, and back up your data.
5. **System and device risk**: The program installs a local CA certificate, modifies client proxy settings or `/etc/hosts`, listens on local ports, and terminates/restarts the Baidu Netdisk process. It may conflict with security software, firewalls, other proxies, or existing certificate environments, causing network anomalies or system instability.
6. **Legal liability**: Use this tool only where permitted by the laws of your country or region. You are solely responsible for any direct or indirect consequences, disputes, or legal liability arising from the use or inability to use this tool. The author and contributors accept no responsibility.
7. **No warranty**: This tool is provided "as is" without warranties of availability, stability, security, or fitness for any purpose, whether express or implied. No commitment is made to fix issues or provide ongoing updates.
8. **Limitation of liability**: To the maximum extent permitted by applicable law, the author and contributors are not liable for account loss, data loss, device damage, loss of profits, or any other direct or indirect loss caused by using this tool.
9. **Acceptance**: The program displays this disclaimer at startup and requires you to type `同意` or `y` to confirm; otherwise it exits. Continued use means you have read, understood, and agreed to this disclaimer.
10. **Cleanup obligation**: After you stop using the tool, follow the "Configuration and cleanup" section to run `-uninstall`, which restores runtime configuration, removes certificate trust, and deletes state to avoid leftover configuration affecting future use.

---

In practice, a single acceleration ticket slows down after about 5 minutes of downloading. Open a new ticket to continue. Keeping each session below 300 seconds is recommended.

## Suppor