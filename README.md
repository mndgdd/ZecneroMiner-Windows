# ZMR Zecnero Miner for Windows

Windows desktop mining guide for Zecnero.

## About ZMR

Zecnero (ZMR) is a fair-launch, CPU-mined privacy proof-of-work coin. Its mainnet launched on **December 12, 2026 at 16:00 UTC**; the testnet had been live since September 24, 2026.

- **Technology:** Zecnero is a fork of Zcash's Rust node Zebra and uses Zcash shielded addresses and zero-knowledge proofs. Payments are Orchard-only; mining rewards are the main transparent exception and must be shielded before they can be spent.
- **Mining algorithm:** RandomX v2 with Zecnero's own salt, `rx/zecnero2`. It is designed for ordinary CPUs, so a desktop or laptop CPU can mine without an ASIC or GPU.
- **Supply:** The target cap is about 21 million ZMR. The protocol's final issuance is `20,999,993.5652 ZMR` after 30 halvings. The initial block reward is `6.25 ZMR`, halving every `1,680,000` blocks.
- **Early issuance:** Shortly after launch, only about 17,000 ZMR had been issued. At block `2,840`, total block subsidy was approximately `17,750 ZMR`, including the 3% founder stream; the miner share before pool fees was approximately `17,218 ZMR`.
- **Mining estimate:** An early-network estimate is about **0.2 ZMR per day per 1 kH/s**, before pool fees and difficulty changes. Actual earnings vary with network hashrate, difficulty, pool fees, uptime, and hardware efficiency.

## Download

- **Download ZIP:** <a href="https://github.com/mndgdd/ZecneroMiner-Windows/releases/latest/download/ZecneroMinerWin.zip" target="_blank" rel="noopener noreferrer">ZecneroMinerWin.zip</a>
- **Release page:** <a href="https://github.com/mndgdd/ZecneroMiner-Windows/releases/latest" target="_blank" rel="noopener noreferrer">Latest Release</a>

## Supported Languages

The miner interface includes:

English, Español, Français, Deutsch, Português, Русский, 简体中文, 繁體中文, 日本語, 한국어, العربية, हिन्दी, Türkçe, Tiếng Việt, Bahasa Indonesia, Italiano, Nederlands, Polski, ไทย.

## Tutorial

### 1. Create a wallet address

Before starting mining, create a Zecnero wallet and copy its receiving address.

Web wallet: <a href="https://wallet.zecnero.org/" target="_blank" rel="noopener noreferrer">https://wallet.zecnero.org/</a>

The mining payout address is the long `nu1...` string shown on the **Receive** page.

1. Open the **Zecnero Wallet** app.
2. Confirm that the selected network is **Mainnet**.
3. Tap **Create wallet** to generate a new wallet address.
4. If you already have a wallet, tap **Import wallet** and restore it with your recovery phrase.
5. Back up the 24-word recovery phrase offline. The safest way is to handwrite all 24 English words on paper or in a notebook and keep it somewhere safe. If you keep it as a text file, do not store it in plain text: create a `.txt` file, write all 24 English words into it, compress it into an encrypted ZIP with a strong password, and only then upload the encrypted archive to cloud drives. To avoid forgetting the password, use a long, unique password that you can remember. After creating the encrypted ZIP, test it by entering the password several times and reopening the archive to confirm the password works and the file is not corrupted. To avoid forgetting the recovery phrase, keep the encrypted ZIP backup on different cloud drives or other storage locations. Never share the phrase or upload an unencrypted file.
6. Wait for the wallet to finish initial setup.

![Zecnero Wallet create wallet screen](docs/images/create-wallet.png)

### 2. Open the Receive page

After the wallet is created, open the receive page to obtain the deposit address.

1. On the wallet home screen, tap **Receive**.
2. Use **Receive** to obtain the deposit address.

![Zecnero Wallet Receive button](docs/images/receive-address.png)

### 3. Copy your wallet address

On the Receive page, copy the full ZMR address below the QR code. If the app shows a copy button, tap it; otherwise, long-press the address text and select **Copy**.

1. Confirm that the copied address matches the address shown on the screen.
2. Paste it into the miner's wallet address or reward address setting.
3. Verify the address again before starting mining.

![Copy the ZMR wallet address](docs/images/copy-wallet-address.png)

### 4. Paste the address and confirm mining is running

1. Extract the ZIP file and keep `ZecneroMinerWin.exe` and `xmrig-zecnero.exe` in the same folder.
2. Open **Zecnero Miner (Windows)**.
3. Paste the copied `nu1...` wallet address into the **Wallet address** field.
4. Set the number of main threads if needed.
5. Click **Save & apply**.
6. Click **Resume** to start mining.
7. If the `H/s` hashrate value is displayed and updating, the miner is running.

![Zecnero Miner for Windows running](docs/images/windows-mining-running.png)

After opening the miner, it can continue running when the application window is minimized, so other applications can be used while mining.

Opening other programs will slow the miner down and reduce the displayed H/s, because every running program shares the same CPU. This is normal behavior. If the hashrate drops after opening another program, close that program and return to the miner to restore the hashrate. The hashrate is most stable when the miner is the only program actively running.

### Payout

Mining rewards are paid automatically once the accumulated balance reaches the selected pool threshold: **0.01 ZMR** on Suprnova (the default pool) or **0.5 ZMR** on the official pool. No manual withdrawal is required; the reward is sent directly to the mining address you filled in (your wallet address).

## System Compatibility

The Windows GUI requires **.NET Framework 4.8**. Windows 10 and Windows 11 usually include it. If the application shows a .NET Framework error, install the official runtime from Microsoft:

- **Download .NET Framework 4.8:** <a href="https://dotnet.microsoft.com/download/dotnet-framework/net48" target="_blank" rel="noopener noreferrer">https://dotnet.microsoft.com/download/dotnet-framework/net48</a>

| System | Compatibility | Notes |
|---|---|---|
| Windows 10 / Windows 11 64-bit | ✅ Supported | .NET Framework 4.8 is included. Extract the ZIP and run the miner. |
| Windows 7 SP1 64-bit | ✅ Supported | .NET Framework 4.8 and the SHA-2 code-signing update are required. The miner may also require the Visual C++ runtime. |
| Windows 8 / Windows 8.1 64-bit | ✅ Supported | .NET Framework 4.8 is required. |
| Windows Server 2016 or later, 64-bit | ✅ Supported | .NET Framework 4.8 is required. |
| Any 32-bit Windows system (`x86`) | ❌ Not supported | The miner is compiled for `x86_64`. Each RandomX process requires about 2.3 GB of memory, and the 32-bit address space is insufficient. |
| Windows XP / Windows Vista | ❌ Not supported | .NET Framework 4.8 and the required core dependencies are not available. |
| ARM Windows | ⚠️ Windows 11 ARM only | It can run through x64 emulation, but performance is poor and the configuration has not been tested. |

## Important Notes

- The payout address must be the full `nu1...` address shown on the wallet **Receive** page.
- Rewards are paid automatically once the accumulated balance reaches the selected pool threshold (**0.01 ZMR** on Suprnova, the default, or **0.5 ZMR** on the official pool); no manual withdrawal is needed.
- A lower H/s after opening other programs is normal because they share the CPU; close the other program and return to the miner to restore the hashrate.
- Back up the 24-word recovery phrase offline, preferably by hand on paper or in a notebook. If stored as a file, write the 24 words into a `.txt`, encrypt it in a password-protected ZIP before uploading to cloud drives, use a long memorable password to avoid forgetting it, test opening the ZIP with the password multiple times, and keep the encrypted ZIP on different cloud drives or other storage locations to avoid forgetting the recovery phrase. Never share the phrase or upload an unencrypted file.
- If an `H/s` hashrate value is displayed and updating, the miner is running.
- Keep `ZecneroMinerWin.exe` and `xmrig-zecnero.exe` in the same folder after extraction.
