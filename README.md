# PingAgain Browser

PingAgain Browser is a desktop app for figuring out why a website is slow, unavailable, or behaving unexpectedly. Enter a URL and run a check from your own device to see HTTP status, redirects, response headers, cache signals, DNS, and TLS in one place. No account is required for local diagnostics.

It can sample links found on a page, validate a sitemap and flag mixed content found in static HTML. Local history lets you compare runs after a change. For scheduled checks and alerts, use the separate PingAgain cloud monitoring service.

## Download v0.6.1 · Public preview

Use **+** to open a website tab or **New window** for a separate browser window. Each tab has Back, Forward, Refresh, a searchable address bar and bookmarks. **Connect PingAgain** opens the monitors workspace in a regular tab. Select the pinned **Diagnostics** tab to return to the same scan and module.

The native menu bar is shown by default on Ubuntu and Windows; macOS uses its application menu. The persistent **⋮** menu is available in normal and private windows, including ordinary websites and diagnostic tabs. Its working commands include navigation, tabs, windows, bookmarks, history, Find, downloads, Print, fullscreen and updates.

Open **⋮ → Browser Settings** for the dedicated **Settings** tab at `pingagain://settings`. Opening it again focuses that window's existing Settings tab and preserves the website or diagnostic scan you left. The browser uses the light teal-and-biscuit theme in normal and private windows. Previously saved dark preferences switch to light automatically. Appearance settings show Light and a default page zoom saved for each local profile. Zoom controls show the current percentage and support minus, plus, reset and fullscreen. Scan-specific preferences remain under **Diagnostics → Tools → Scan preferences**.

The URL field uses one clear teal focus outline without a second box inside it. The Overview keeps the labeled request journey and its compact waterfall together. **Explore all diagnostics** now comes before **What should I inspect next?**, placing the full diagnostic index ahead of follow-up suggestions. Request Journey and Performance show the full measured TCP, TLS, response-wait and body-read timeline, with elapsed first-byte and completion milestones. DNS timing remains separate from the request timeline. A self-signed certificate failure shows its cause and an **Inspect certificate** action. All 14 diagnostics remain accessible.

HTTP Headers and Security keep readable Referrer-Policy and Content-Security-Policy values while masking sensitive values. **Redacted for privacy** identifies a deliberate mask; **Value not retained in this scan** identifies an older omission whose reason is unknown. Sensitive header values remain redacted in saved scans and exports.

Click **Analyze** from a website tab to run a separate local probe for its URL. Use **Sitemap** to inspect automatic discovery or check and remember a custom path. Create **local profiles** to separate site logins, bookmarks, browsing history and scan data. The original profile becomes **Personal** after upgrading, and **Private window** provides a temporary session. Profiles stay on this device.

| Operating system | Download |
| --- | --- |
| Windows x64 | [Setup installer](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.6.1/PingAgain-Browser-0.6.1-windows-x64-setup.exe) |
| Ubuntu amd64 | [Debian package](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.6.1/PingAgain-Browser-0.6.1-ubuntu-amd64.deb) |
| macOS Apple Silicon | [ARM64 app ZIP](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.6.1/PingAgain-Browser-0.6.1-macos-arm64.app.zip) |
| macOS Intel | [x64 app ZIP](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.6.1/PingAgain-Browser-0.6.1-macos-x64.app.zip) |

[Release notes](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/tag/v0.6.1) · [SHA-256 checksums](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.6.1/PingAgain-Browser-0.6.1-SHA256SUMS.txt)

## Upgrading an existing installation

If you have v0.3.0, download v0.6.1 once using the table above. Close PingAgain Browser before installing. On Ubuntu, installing the newer local DEB upgrades the existing package. On Windows, run the setup under the same Windows user. On macOS, replace the existing app in Applications with the matching architecture. Local diagnosis works without a PingAgain account.

Starting with v0.4.0, the app checks on launch and daily while open. A notice names the release and installer for your device. You can also select **⋮ → Check for updates** or **Browser Settings → Browser updates**. Choose **View release & download** to open GitHub Releases in your default browser. Under **Assets**, download the installer for your device and match its SHA-256 checksum. Close PingAgain Browser and install the package using the steps below. On Ubuntu, APT installs the downloaded DEB with your local administrator approval.

## Install and launch

Run the checksum command from your download folder before installing. Compare the result for your file with the matching line in the checksum file linked above. If the hashes differ, discard that download and fetch it again.

### Windows x64

1. Download the Windows setup installer.
2. Open PowerShell in your download folder and run:

   ```powershell
   Get-FileHash .\PingAgain-Browser-0.6.1-windows-x64-setup.exe -Algorithm SHA256
   ```

3. Open the verified installer, follow the setup prompts, then launch **PingAgain Browser** from the Start menu.

The Windows installer is unsigned. If Windows or your organization blocks installation, follow your device policy and use an approved test environment.

### Ubuntu amd64

1. Download the Debian package.
2. Open Terminal in your download folder and run:

   ```bash
   sha256sum PingAgain-Browser-0.6.1-ubuntu-amd64.deb
   ```

3. Once the hash matches, install the package:

   ```bash
   sudo apt install ./PingAgain-Browser-0.6.1-ubuntu-amd64.deb
   ```

4. Open **PingAgain Browser** from your applications menu.

### macOS · Apple Silicon and Intel

1. Open **Apple menu → About This Mac**. Choose Apple Silicon if the window lists an Apple chip, or Intel if it lists an Intel processor.
2. Download the ZIP for your Mac. Open Terminal in your download folder and run the matching command:

   ```bash
   # Apple Silicon
   shasum -a 256 PingAgain-Browser-0.6.1-macos-arm64.app.zip

   # Intel
   shasum -a 256 PingAgain-Browser-0.6.1-macos-x64.app.zip
   ```

3. Once the hash matches, double-click the ZIP, move **PingAgain Browser.app** to **Applications**, and open it there.

The macOS builds lack Apple Developer ID signing and notarization. If macOS or your organization blocks the app, follow your device policy and use an approved test environment.

## Run your first check

1. Open **PingAgain Browser** and enter a full URL, such as `https://example.com`.
2. Choose **Analyze Website**. The Overview displays all 14 modules. Select a module to see its timing, evidence or next action.
3. After changing DNS, a certificate, or a redirect, rerun the same URL and use local history to compare the results.

## Preview limitations

The running Ubuntu app was exercised across the 14 inspectors, website tabs, bookmarks, in-page search, keyboard shortcuts and multiple windows. The direct monitors route was tested with a local response. The final v0.6.1 source passed all 69 automated tests. All four package versions and application payloads were verified. Isolated Ubuntu upgrade tests preserved bookmarks, browsing history, saved scans and the 125% default zoom through relaunch. The exact Ubuntu package passed its native smoke test for real 200/503 scans, all 14 inspectors, tabs and profile isolation. The updated interface in the running Ubuntu app was checked at 1366 × 768 with 125% renderer zoom for native menus, active-page zoom, Settings tab preservation and per-profile preference persistence. Native Windows and macOS launch testing is pending. Broken link and sitemap checks use bounded sampling. Link and mixed content checks can miss references in static HTML. Some broken URLs can appear under the same masked path in reports. Full recursive crawling is outside the scope of this preview. The local Lighthouse module reports engine availability; an unavailable check does not contribute a passing result.

Source revision: `c29d0d5ebfea0ab9cf4e96f76a67a212c0dd3b41`.
