# Mod Loader Kit for Borderlands 2 on Linux

> ⚠️ **Disclaimer:** 
> This repository is **strictly a collection and installation guide** — it is not a source of original development. 
> The **PythonSDK** included in this bundle is taken directly from the official [Willow2 Mod Manager v3.4 release](https://github.com/bl-sdk/willow2-mod-manager/releases/tag/v3.4). 
> 
> **I do not claim ownership of the source code, and I bear no responsibility for any issues, damages, or violations.** There is no custom license applied to this repository; it is purely a re-upload of existing files for convenience.

> ⚠️ **Important:** This is the **Linux version** of the kit.
> Tested on **Steam Deck** and **Linux Mint** (`7.0.0-44-generic`).

---

## 📦 About This Repository

This repository **does not contain open-source code** for any of its components.
It is simply a **collection of files** bundled together with an **installation guide**.

Included is a **downgrader from version `2.0.0` to `1.8.5`** — the version I personally consider the best.

---

## 🍷 Prerequisites: Proton GE Setup

Before installing the mod loader, you **must ensure** that a custom Proton version is installed. The default Steam Proton may lack the necessary dependencies to run the PythonSDK properly.

1. Open Steam and navigate to your **Library**.
2. Right-click **Borderlands 2** → **Properties**.
3. Go to the **Compatibility** tab.
4. Check the box **"Force the use of a specific Steam Play compatibility tool"**.
5. Select **`GE-Proton11-16-x86_64`** (or any newer GE-Proton version) from the dropdown.

> 💡 **Tip:** If you don't have GE-Proton installed, you can get it via **ProtonUp-Qt** (shown in your screenshot) or **ProtonUp-Plus**. Make sure it's installed to your Steam compatibility tools directory.

---

## 🛠️ Installation Guide

### Step 1 — Extract the Downgrader

Unpack the **downgrader** files into your game folder:

```
/SteamLibrary/steamapps/common/Borderlands 2
```

Replace any existing files and folders when prompted.

### Step 2 — Extract the Mod Loader

Unpack the contents of the **`modloader`** folder into the same game directory.

Optionally, you can also extract a mod collection into the **`sdk_mods`** folder.

### Step 3 — Set Steam Launch Options

In **Steam**, right-click **Borderlands 2** → **Properties** → **General** → **Launch Options**, and paste the following command:

```
- WINEDLLOVERRIDES="ddraw=n,b"
```

If you'd like to skip the launcher and intro cinematics, use the extended version:

```
- WINEDLLOVERRIDES="ddraw=n,b" -nolauncher -nostartupmovies -nomovies
```

---

## 🚀 Launch Options Explained

| Option | Description |
|--------|-------------|
| `- WINEDLLOVERRIDES="ddraw=n,b"` | Integrates **PythonSDK** into the game via Wine. |
| `-nolauncher` | Disables the built-in launcher — the game starts immediately. |
| `-nostartupmovies` | Skips the initial cutscenes. |
| `-nomovies` | Skips loading screens and some cutscenes (e.g., the *Scooter* scene). ⚠️ **Not allowed in speedruns.** |

---

## 📝 Notes & Troubleshooting

- Make sure you have **GE-Proton** configured properly in Steam (see prerequisites).
- If the game fails to launch, verify that the launch options are typed **exactly** as shown — including quotes and spacing.
- Mods placed in `sdk_mods` are optional and depend on what you want to install.
- On **Steam Deck**, you may need to switch to **Desktop Mode** to extract files and set launch options if you don't have a keyboard attached.
