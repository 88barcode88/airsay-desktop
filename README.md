# Airsay Desktop - download

[Čeština](#čeština) | [English](#english)

---

## Čeština

Airsay Desktop je lokální desktopová aplikace pro diktování a realtime přepis řeči. Běží u tebe v počítači, používá tvoje vlastní API klíče a textovou historii ukládá lokálně s možností ukládání vypnout.

Ve verzích 0.5.0 a 0.5.1 se aplikace jmenovala Airsay, ve verzích 0.4.0 a 0.4.1 Vosio Type a do verze 0.3.6 Local Sonix. Nastavení, klíče i historie při aktualizaci zůstanou. Postup je v [návodu](NAVOD.md#přechod-ze-starší-verze).

**Používáš AI úpravy přes OpenAI? Aktualizuj do 14. ledna 2027.** OpenAI ten den vypíná modely GPT-4.1 a GPT-4.1 mini, které používají verze do 0.6.0. Verze 0.6.1 je sama nahradí modelem GPT-6 Luna.

**Verze do 0.4.0 aktualizuj do 15. ledna 2027.** Od toho dne Soniox odmítne spojení ze všech verzí do 0.4.0 včetně a cloudový přepis v nich přestane fungovat. Nový způsob připojení používají verze 0.4.1 a novější.

## Stáhnout aplikaci

Aktuální verze **[0.6.1](https://github.com/88barcode88/airsay-desktop/releases/tag/v0.6.1)**: [Windows instalátor](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-Setup-0.6.1-x64.exe) · [Windows Portable](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-Portable-0.6.1-x64.exe) · [Mac DMG](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-0.6.1-arm64.dmg) · [Linux deb](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-0.6.1-linux-amd64.deb) · [Linux AppImage](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-0.6.1-linux-x86_64.AppImage). Všechny soubory najdeš v **[Releases](../../releases)**. **Nestahuj** zelené tlačítko `Code -> Download ZIP` - to je jen pro vývojáře.

### Windows

| Soubor | Pro koho |
|--------|----------|
| `Airsay-Desktop-Portable-0.6.1-x64.exe` | **Doporučeno** - stáhnout a rovnou spustit, nic se neinstaluje |
| `Airsay-Desktop-Setup-0.6.1-x64.exe` | Klasický instalátor se zástupcem v nabídce Start |
| `Airsay-Desktop-0.6.1-win.zip` | Rozbalit a spustit `Airsay.exe` |

Build je nepodepsaný, takže Windows SmartScreen může při prvním spuštění zobrazit varování o neznámém vydavateli. Po ověření zdroje a SHA256 můžeš pokračovat přes `Více informací -> Přesto spustit`, pokud tuto možnost systém nabízí. Samotné chybějící podepsání není důkazem bezpečnosti souboru.

### macOS

Pro Macy s čipem **Apple Silicon (řada M)**. Vyžaduje macOS 13 nebo novější. Tento balíček nepodporuje Macy s procesorem Intel.

| Soubor | Pro koho |
|--------|----------|
| `Airsay-Desktop-0.6.1-arm64.dmg` | **Doporučeno** - otevři a přetáhni aplikaci do Aplikací |
| `Airsay-Desktop-0.6.1-arm64-mac.zip` | Doplňková varianta |

Je to **unsigned beta**. Pokud macOS po prvním spuštění aplikaci zablokuje, otevři **Nastavení systému -> Soukromí a zabezpečení -> Přesto otevřít**. [Postup Apple](https://support.apple.com/cs-cz/102445).

### Linux

Pro počítače x64 (Intel a AMD).

| Soubor | Pro koho |
|--------|----------|
| `Airsay-Desktop-0.6.1-linux-amd64.deb` | **Doporučeno** pro Ubuntu a Debian - `sudo apt install ./Airsay-Desktop-0.6.1-linux-amd64.deb` |
| `Airsay-Desktop-0.6.1-linux-x86_64.AppImage` | Ostatní distribuce - povol spouštění (`chmod +x`) a spusť |

Na Ubuntu použij raději `.deb`, nainstaluje i ochranný profil pro systém. AppImage tam běží bez oddělené ochrany prohlížečového jádra. Soubor `Airsay-Desktop-0.6.1-linux-whisper-runtime-x86_64.tar.gz` nestahuj ručně, aplikace si ho pro lokální Whisper stáhne sama.

## Návod

**[Návod k použití a nastavení](NAVOD.md)**: první spuštění, API klíče, Soniox EU, nastavení a řešení problémů.

---

## English

Airsay Desktop is a local desktop app for dictation and real-time speech transcription. It runs on your computer, uses your own API keys, and saves text history locally with an option to disable saving.

The app was called Airsay in versions 0.5.0 and 0.5.1, Vosio Type in 0.4.0 and 0.4.1, and Local Sonix up to 0.3.6. Your settings, keys and history stay in place when you update. The [guide](GUIDE.md#moving-from-an-older-version) has the steps.

**Using AI cleanup through OpenAI? Update before January 14, 2027.** On that day OpenAI shuts down GPT-4.1 and GPT-4.1 mini, which versions up to 0.6.0 use. Version 0.6.1 replaces them with GPT-6 Luna on its own.

**Update versions up to 0.4.0 before January 15, 2027.** From that day Soniox rejects connections from all versions up to and including 0.4.0, and cloud transcription in them stops working. Versions 0.4.1 and later use the new connection method.

## Download The App

Current version **[0.6.1](https://github.com/88barcode88/airsay-desktop/releases/tag/v0.6.1)**: [Windows installer](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-Setup-0.6.1-x64.exe) · [Windows Portable](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-Portable-0.6.1-x64.exe) · [Mac DMG](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-0.6.1-arm64.dmg) · [Linux deb](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-0.6.1-linux-amd64.deb) · [Linux AppImage](https://github.com/88barcode88/airsay-desktop/releases/download/v0.6.1/Airsay-Desktop-0.6.1-linux-x86_64.AppImage). All files are available in **[Releases](../../releases)**. Do **not** use the green `Code -> Download ZIP` button - that is only for developers.

### Windows

| File | Use case |
|------|----------|
| `Airsay-Desktop-Portable-0.6.1-x64.exe` | **Recommended** - download and run, no installation needed |
| `Airsay-Desktop-Setup-0.6.1-x64.exe` | Standard installer with Start menu shortcut |
| `Airsay-Desktop-0.6.1-win.zip` | Unzip and run `Airsay.exe` |

The build is unsigned, so Windows SmartScreen may show an unknown publisher warning on first launch. After verifying the source and SHA256, you can use `More info -> Run anyway` if the system offers it. A missing signature alone does not establish that a file is safe.

### macOS

For Macs with **Apple Silicon (M series)**. Requires macOS 13 or later. This package does not support Intel Macs.

| File | Use case |
|------|----------|
| `Airsay-Desktop-0.6.1-arm64.dmg` | **Recommended** - open it and drag the app to Applications |
| `Airsay-Desktop-0.6.1-arm64-mac.zip` | Alternative download |

This is an **unsigned beta**. If macOS blocks the app after the first launch attempt, open **System Settings -> Privacy & Security -> Open Anyway**. [Apple instructions](https://support.apple.com/en-us/102445).

### Linux

For x64 computers (Intel and AMD).

| File | Use case |
|------|----------|
| `Airsay-Desktop-0.6.1-linux-amd64.deb` | **Recommended** for Ubuntu and Debian - `sudo apt install ./Airsay-Desktop-0.6.1-linux-amd64.deb` |
| `Airsay-Desktop-0.6.1-linux-x86_64.AppImage` | Other distributions - make it executable (`chmod +x`) and run it |

On Ubuntu prefer the `.deb`, which also installs the system security profile. The AppImage runs there without the browser engine sandbox. You do not need to download `Airsay-Desktop-0.6.1-linux-whisper-runtime-x86_64.tar.gz` yourself, the app fetches it for local Whisper.

## Guide

**[User guide and settings](GUIDE.md)**: first launch, API keys, Soniox EU, settings and troubleshooting.
