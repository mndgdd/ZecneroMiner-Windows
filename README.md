# ZMR Zecnero Miner for Windows

Windows desktop mining guide for Zecnero.

## Download

- **Download ZIP:** <a href="https://github.com/mndgdd/ZecneroMiner-Windows/releases/download/v1.0.0/ZecneroMinerWin.zip" target="_blank" rel="noopener noreferrer">ZecneroMinerWin.zip</a>
- **Release page:** <a href="https://github.com/mndgdd/ZecneroMiner-Windows/releases/latest" target="_blank" rel="noopener noreferrer">Latest Release</a>

## Usage

1. Extract the ZIP file and keep `ZecneroMinerWin.exe` and `xmrig-zecnero.exe` in the same folder.
2. Open **Zecnero Miner (Windows)**.
3. Create or import a Zecnero wallet, then copy the receiving address.
4. Paste the address into the **Wallet address** field. The address must start with `nu1`.
5. Set the number of **Main threads** if needed.
6. Click **Save & apply**, then click **Resume** to start mining.
7. Confirm that the `H/s` value and mining log are updating.

Use **Pause** to stop mining temporarily, **Restart** to restart the miner, and **Pool stats** to view pool statistics. The **Start with Windows (miner in background)** option starts the miner in the background when Windows starts.

After opening the miner, it can continue running when the window is minimized, so other applications can be used while mining.

## System Compatibility

The Windows GUI requires **.NET Framework 4.8**. Windows 10 and Windows 11 usually include it. If the application shows a .NET Framework error, install the official runtime from Microsoft:

- **Download .NET Framework 4.8:** <a href="https://dotnet.microsoft.com/download/dotnet-framework/net48" target="_blank" rel="noopener noreferrer">https://dotnet.microsoft.com/download/dotnet-framework/net48</a>

| System | Compatibility | Notes |
|---|---|---|
| Windows 10 / Windows 11 64-bit | ✅ Supported | .NET Framework 4.8 is included. Extract the ZIP and run the miner. |
| Windows 7 SP1 64-bit | ⚠️ Untested | .NET Framework 4.8 and the SHA-2 code-signing update are required. The miner may also require the Visual C++ runtime. |
| Windows 8 / Windows 8.1 64-bit | ⚠️ Untested | .NET Framework 4.8 is required. |
| Windows Server 2016 or later, 64-bit | ⚠️ Generally works | .NET Framework 4.8 is required. |
| Any 32-bit Windows system (`x86`) | ❌ Not supported | The miner is compiled for `x86_64`. Each RandomX process requires about 2.3 GB of memory, and the 32-bit address space is insufficient. |
| Windows XP / Windows Vista | ❌ Not supported | .NET Framework 4.8 and the required core dependencies are not available. |
| ARM Windows | ⚠️ Windows 11 ARM only | It can run through x64 emulation, but performance is poor and the configuration has not been tested. |

The detailed wallet setup steps are below.

## Wallet Setup

### 1. Create a wallet address

Before starting mining, create a Zecnero wallet and copy its receiving address.

Web wallet: <a href="https://wallet.zecnero.org/" target="_blank" rel="noopener noreferrer">https://wallet.zecnero.org/</a>

The mining payout address is the long `nu1...` string shown on the **Receive** page.

1. Open the **Zecnero Wallet** app.
2. Confirm that the selected network is **Mainnet**.
3. Tap **Create wallet** to generate a new wallet address.
4. If you already have a wallet, tap **Import wallet** and restore it with your recovery phrase.
5. Save the recovery phrase offline. Do not share it, upload it, or store it in a cloud note.
6. Wait for the wallet to finish initial setup.

![Zecnero Wallet create wallet screen](docs/images/create-wallet.png)

### 2. Open the Receive page

After the wallet is created, open the receive page to obtain the deposit address.

1. On the wallet home screen, tap **Receive**.
2. Use **Receive** to obtain the deposit address. Do not use **Send** for the mining reward address.

![Zecnero Wallet Receive button](docs/images/receive-address.png)

### 3. Copy your wallet address

On the Receive page, copy the full ZMR address below the QR code. If the app shows a copy button, tap it; otherwise, long-press the address text and select **Copy**.

1. Confirm that the copied address matches the address shown on the screen.
2. Paste it into the miner's wallet address or reward address setting.
3. Verify the address again before starting mining.

![Copy the ZMR wallet address](docs/images/copy-wallet-address.png)

### 4. Paste the address and confirm mining is running

1. Open **Zecnero Miner (Windows)**.
2. Paste the copied `nu1...` wallet address into the **Wallet address** field.
3. Set the number of main threads if needed.
4. Click **Save & apply**.
5. Click **Resume** to start mining.
6. If the `H/s` hashrate value is displayed and updating, the miner is running.

![Zecnero Miner for Windows running](docs/images/windows-mining-running.png)

## Important Notes

- The payout address must be the full `nu1...` address shown on the wallet **Receive** page. Do not use the **Send** address.
- Save the wallet recovery phrase offline. Do not share it, upload it, or store it in a cloud note.
- If an `H/s` hashrate value is displayed and updating, the miner is running.
- Keep `ZecneroMinerWin.exe` and `xmrig-zecnero.exe` in the same folder after extraction.
