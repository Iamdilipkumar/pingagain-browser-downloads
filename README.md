# PingAgain Browser

PingAgain Browser is a desktop app for figuring out why a website is slow, unavailable, or behaving unexpectedly. Enter a URL and run a check from your own device to see HTTP status, redirects, response headers, cache signals, DNS, and TLS in one place. No account is required for local diagnostics.

It can sample pages and sitemaps for broken links and flag mixed content found in static HTML. Local history lets you compare runs after a change. Optional X-Ray recording is available for deeper investigation. For scheduled checks and alerts, use the separate PingAgain cloud monitoring service.

## Download v0.4.1 · Public preview

This release enlarges module names, result values and supporting text throughout the Overview and inspectors. Select **Connect PingAgain** in the upper-right corner of any diagnostic page to open the PingAgain workspace. Select **Diagnostics** to return to the same scan and module.

| Operating system | Download |
| --- | --- |
| Windows x64 | [Setup installer](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.4.1/PingAgain-Browser-0.4.1-windows-x64-setup.exe) |
| Ubuntu amd64 | [Debian package](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.4.1/PingAgain-Browser-0.4.1-ubuntu-amd64.deb) |
| macOS Apple Silicon | [ARM64 app ZIP](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.4.1/PingAgain-Browser-0.4.1-macos-arm64.app.zip) |
| macOS Intel | [x64 app ZIP](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.4.1/PingAgain-Browser-0.4.1-macos-x64.app.zip) |

[Release notes](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/tag/v0.4.1) · [SHA-256 checksums](https://github.com/Iamdilipkumar/pingagain-browser-downloads/releases/download/v0.4.1/PingAgain-Browser-0.4.1-SHA256SUMS.txt)

## Upgrading an existing installation

If you have v0.3.0, download v0.4.1 once using the table above. Close PingAgain Browser before installing. On Ubuntu, installing the newer local DEB upgrades the existing package. On Windows, run the setup under the same Windows user. On macOS, replace the existing app in Applications with the matching architecture. Local diagnosis works without a PingAgain account.

Starting with v0.4.0, the app checks on launch and daily while open. A notice names the release and installer for your device. You can also select **••• → Check for updates**. Choose **View release & download** to open GitHub Releases in your default browser. Under **Assets**, download the installer for your device and match its SHA-256 checksum. Close PingAgain Browser and install the package using the steps below. On Ubuntu, APT installs the downloaded DEB with your local administrator approval.

## Install and launch

Run the checksum command from your download folder before installing. Compare the result for your file with the matching line in the checksum file linked above. If the hashes differ, discard that download and fetch it again.

### Windows x64

1. Download the Windows setup installer.
2. Open PowerShell in your download folder and run:

   ```powershell
   Get-FileHash .\PingAgain-Browser-0.4.1-windows-x64-setup.exe -Algorithm SHA256
   ```

3. Open the verified installer, follow the setup prompts, then launch **PingAgain Browser** from the Start menu.

The Windows installer is unsigned. If Windows or your organization blocks installation, follow your device policy and use an approved test environment.

### Ubuntu amd64

1. Download the Debian package.
2. Open Terminal in your download folder and run:

   ```bash
   sha256sum PingAgain-Browser-0.4.1-ubuntu-amd64.deb
   ```

3. Once the hash matches, install the package:

   ```bash
   sudo apt install ./PingAgain-Browser-0.4.1-ubuntu-amd64.deb
   ```

4. Open **PingAgain Browser** from your applications menu.

### macOS · Apple Silicon and Intel

1. Open **Apple menu → About This Mac**. Choose Apple Silicon if the window lists an Apple chip, or Intel if it lists an Intel processor.
2. Download the ZIP for your Mac. Open Terminal in your download folder and run the matching command:

   ```bash
   # Apple Silicon
   shasum -a 256 PingAgain-Browser-0.4.1-macos-arm64.app.zip

   # Intel
   shasum -a 256 PingAgain-Browser-0.4.1-macos-x64.app.zip
   ```

3. Once the hash matches, double-click the ZIP, move **PingAgain Browser.app** to **Applications**, and open it there.

The macOS builds lack Apple Developer ID signing and notarization. If macOS or your organization blocks the app, follow your device policy and use an approved test environment.

## Run your first check

1. Open **PingAgain Browser** and enter a full URL, such as `https://example.com`.
2. Choose **Analyze Website**. The Overview displays all 14 modules. Select a module to see its timing, evidence or next action.
3. After changing DNS, a certificate, or a redirect, rerun the same URL and use local history to compare the results.

## Preview limitations

The Ubuntu build was tested on Linux across all 14 inspectors, including keyboard navigation and returning from the PingAgain workspace. Native Windows and macOS launch testing is pending. Broken link and sitemap checks use bounded sampling. Link and mixed content checks can miss references in static HTML. Some broken URLs can appear under the same masked path in reports. Full recursive crawling and local Lighthouse are outside the scope of this preview.
