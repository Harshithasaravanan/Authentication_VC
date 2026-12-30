# H.A.D. — Image-Based Authentication and Ethereum Wallet

A proof-of-concept digital wallet that explores image-based authentication using randomized image watermarking, threshold secret sharing and cryptography, alongside a browser-based wallet for transferring assets on a local Ethereum network.

The project brings together two engineering challenges: protecting image-based authentication material and building a wallet that can query balances, estimate transaction fees and submit native-asset or ERC-20 transactions.

> **Project status:** Research / development prototype intended for isolated local testing. The repository contains both authentication and wallet implementations; the checked-in wallet does not yet enforce authentication-service approval before signing or submitting a transaction.

## Overview

- **Image processing:** OpenCV-based randomized text watermarking of a supplied image.
- **Threshold reconstruction:** Pixel-wise Shamir secret sharing over a finite field, with a 2-of-3 configuration in the authentication prototype.
- **Authentication services:** Flask endpoints for image/share registration and verification experiments, including encryption in the earlier service and rate limiting in the root service.
- **Wallet interface:** React / Next.js dashboard for local Ethereum balances and token transfers.
- **Blockchain integration:** Ethers.js JSON-RPC provider, native ETH transfers, and ERC-20 balance and transfer calls for configured test tokens.
- **Transaction preview:** Gas estimation and indicative fee display in ETH and INR, followed by transaction submission and receipt handling.

## System architecture

The diagram distinguishes the executable component relationships from the authentication-to-wallet link that is not implemented in the current snapshot.

```mermaid
flowchart TB
    U["User / Developer"]

    subgraph AUTH["Image authentication prototypes — Python"]
        direction TB
        IMG["Input image + registration details"]
        W["OpenCV randomized watermarking"]
        S["Shamir image sharing<br/>3 shares · 2 required"]
        ENC["Earlier Flask service<br/>3DES-CBC share encryption"]
        R["Share reconstruction<br/>Lagrange interpolation"]
        API["Root Flask service<br/>Registration · image comparison · rate limiting"]
        FS[("Local roster / image files")]

        IMG --> W --> S
        S --> ENC
        S --> R
        R -. "Reconstructed image supplied by caller" .-> API
        API <--> FS
    end

    subgraph WALLET["Wallet application — Next.js / React"]
        direction TB
        UI["Wallet dashboard<br/>Address · balances · transfer form"]
        T["Transfer confirmation<br/>Fee estimate · receipt handling"]
        CFG["Chain and token configuration<br/>blockchain.json"]
        ETH["Ethers.js wallet and JSON-RPC provider"]
        UI --> T
        CFG --> UI
        CFG --> ETH
        UI <--> ETH
        T <--> ETH
    end

    subgraph CHAIN["Local Ethereum test network — chain 31337"]
        direction TB
        NODE["Ethereum JSON-RPC node"]
        NATIVE["Native test ETH"]
        TOK["ERC-20 test tokens<br/>USDT · DAI"]
        NODE <--> NATIVE
        NODE <--> TOK
    end

    PRICE["CoinGecko ETH/USD price API"]
    U --> IMG
    U --> UI
    T --> PRICE
    ETH <--> NODE
    API -. "Intended authorization integration<br/>not wired in current code" .-> UI
```

**Architecture boundary:** The image-sharing utilities, earlier encryption service and root registration/comparison service represent distinct development-stage implementations. The dashed paths describe the intended handoff, not an active network call in the current wallet frontend. All on-chain transfers shown here target a local development network, not production Ethereum.

## Image-based authentication

### 1. Watermarking

The desktop client and standalone image-processing script use OpenCV to draw characters from supplied registration details and a timestamp onto a copy of the image. The position, font, scale, color and thickness are randomized.

The result is an image associated with the supplied registration context rather than a learned biometric embedding. This is conventional computer vision / image processing; the checked-in implementation does not train or invoke a facial-recognition or other machine-learning model.

### 2. Threshold image secret sharing

[`shamir.py`](Auth/Authentication_VC/Authentication_VC/shamir.py) implements image encoding and reconstruction using a Shamir-style polynomial scheme. The authentication prototype uses three shares with a reconstruction threshold of two.

For each flattened pixel-channel value (s), the 2-of-3 case uses a randomized degree-one polynomial over the finite field GF(257):

```text
f(x) = (s + a₁x) mod 257

Share 1 = f(1)
Share 2 = f(2)
Share 3 = f(3)

Reconstruction: s = f(0) mod 257
```

The general implementation accepts a share count `n` and reconstruction threshold `r`, using degree `r - 1`. Each share is reshaped into an image and stored as PNG. Since PNG uses 8-bit channel values, field elements equal to 256 are recorded separately in embedded PNG metadata and represented by zero in the visible image. The decoder restores those elements before applying modular Lagrange interpolation at zero.

```mermaid
flowchart LR
    I["Original / watermarked image"] --> F["Flatten pixel values"]
    F --> P["Polynomial evaluation<br/>mod 257"]
    P --> S1["Share 1"]
    P --> S2["Share 2"]
    P --> S3["Share 3"]
    S1 --> K["Select any two distinct<br/>correctly indexed shares"]
    S2 --> K
    S3 --> K
    K --> L["Restore metadata and<br/>interpolate at x = 0"]
    L --> R["Reconstructed image"]
```

This illustrates the mathematical design of the threshold scheme. It does not mean every wrapper, storage path or authentication endpoint has been validated as a secure, fully integrated system.

### 3. Authentication and encryption services

Two Flask implementations are included in the repository:

| Component | Responsibility |
| --- | --- |
| [Root `server.py`](server.py) | Receives registration metadata and image shares, maintains a filesystem-based user roster, compares a reconstructed image with the registered reference, and returns a normalized mean-squared-error (MSE) value. Applies per-IP rate limits. |
| [Earlier `Auth/.../server.py`](Auth/Authentication_VC/Authentication_VC/server.py) | Generates three image shares, encrypts their PNG bytes using Triple DES in CBC mode with PKCS#7 padding, and provides an experimental share-decryption/reconstruction endpoint. |
| [Desktop `client.py`](Auth/Authentication_VC/Authentication_VC/client.py) | Tkinter interface for entering registration details, selecting an image/share and submitting multipart HTTP requests. |
| [`main.py`](Auth/Authentication_VC/Authentication_VC/main.py) | Standalone watermarking and secret-sharing demonstration. |

The earlier service generates a random key for each process. Its use of Triple DES is a legacy experimental choice, not a recommendation for new cryptographic systems.

The root service checks that images are readable and have matching dimensions before computing its comparison score. Conceptually, normalized MSE measures the average squared pixel difference divided by the maximum squared 8-bit intensity. The implementation returns a score, not a final authentication decision, and its unsigned-image arithmetic requires correction before the score can be relied upon.

## Blockchain wallet

The browser wallet uses Ethers.js to derive a development wallet from a configured mnemonic and connect to an Ethereum JSON-RPC node. It reads the chain and asset definitions from [`blockchain.json`](src/app/blockchain.json).

| Asset | Kind | Configured decimals |
| --- | --- | ---: |
| ETH | Native local testnet asset | 18 |
| USDT | ERC-20 test token | 6 |
| DAI | ERC-20 test token | 6 |

Both token contracts in the configuration correspond to successful creation transactions recorded in the latest Foundry broadcast artifact on chain ID **31337**. The configured DAI asset is a local demo token with six decimals, not a claim about the production DAI token.

### Transaction lifecycle

1. **Initialize:** Connect to the configured local RPC endpoint and instantiate the demo wallet.
2. **Load holdings:** Fetch the native ETH balance and ERC-20 balances in parallel.
3. **Prepare:** Select an asset, recipient and amount; convert the amount into its smallest denomination.
4. **Estimate:** Obtain gas and fee data from the node and retrieve the ETH/USD quote from CoinGecko. The INR conversion uses a fixed exchange-rate assumption, so it is indicative rather than a live FX quote.
5. **Review:** Display sender, recipient, network, asset, amount and estimated transaction fee in a confirmation modal.
6. **Submit:** Send a native ETH transaction or invoke the selected token's `transfer` method.
7. **Confirm:** Wait for the receipt, check transaction status and handle success/error feedback.

```mermaid
sequenceDiagram
    actor User
    participant UI as Next.js wallet
    participant E as Ethers.js
    participant RPC as Local Ethereum node
    participant Price as CoinGecko
    User->>UI: Select token, recipient and amount
    UI->>E: Estimate gas and obtain fee data
    E->>RPC: JSON-RPC requests
    RPC-->>E: Gas and fee estimates
    E-->>UI: Estimated fee
    UI->>Price: Request ETH/USD quote
    Price-->>UI: Price
    UI-->>User: Preview transaction and estimated cost
    User->>UI: Confirm send
    UI->>E: Sign and submit transfer
    E->>RPC: Broadcast transaction
    RPC-->>E: Transaction receipt
    E-->>UI: Receipt status
    UI-->>User: Result or error
```

## Technology stack

| Layer | Technologies |
| --- | --- |
| Web application | Next.js App Router, React, JavaScript |
| UI | Bootstrap, Bootstrap Icons, CSS Modules |
| Blockchain client | Ethers.js, Ethereum JSON-RPC, ERC-20 ABI |
| Local blockchain tooling | Foundry configuration and deployment artifacts; Forge Standard Library and OpenZeppelin Contracts referenced in configuration |
| Authentication API | Python, Flask, Flask-Limiter |
| Image processing | OpenCV, NumPy, Pillow |
| Threshold sharing | NumPy, PyPNG, PyCryptodome modular arithmetic |
| Cryptography | Python `cryptography` (legacy Triple DES-CBC experiment) |
| Desktop prototype | Tkinter, Requests |
| External price data | CoinGecko simple price API |
| Authentication persistence | Local directory-based roster and image files |

## Repository structure

```text
Authentication_VC/
├── server.py                         # Root registration and comparison API
├── Auth/Authentication_VC/Authentication_VC/
│   ├── client.py                     # Tkinter authentication client
│   ├── main.py                       # Watermark / sharing demonstration
│   ├── server.py                     # Earlier encrypted-share Flask API
│   ├── shamir.py                     # Threshold image encoding/decoding CLI
│   └── samp.jpg                      # Sample input image
├── src/
│   ├── app/
│   │   ├── page.js                   # Wallet dashboard and balance loading
│   │   ├── layout.js                 # Root layout and UI dependencies
│   │   ├── blockchain.json           # Network, assets and ERC-20 ABI
│   │   ├── utils.js                  # Amount formatting
│   │   ├── globals.css               # Global styles
│   │   ├── page.module.css           # Wallet styles
│   │   └── images/                   # Interface graphics
│   └── components/
│       ├── Transfer.js               # Estimate, send and receipt handling
│       ├── Logo.js                   # Asset icon component
│       └── *.css                     # Transfer modal styles
├── public/assets/                    # Asset icons
├── foundry.toml                      # Foundry configuration
├── broadcast/Token.s.sol/31337/       # Recorded token deployments
├── cache/                            # Generated Foundry metadata
└── lib/forge-std/                    # Partial vendored library/test files
```

## Getting started

Use only disposable local test accounts and synthetic images. The checkout is a prototype snapshot, not a one-command deployable application: dependency manifests, the Solidity token sources/deployment script, and a Python helper imported by the root server are not currently included.

### Run the standalone image-sharing example

Requirements: Python 3 and the image/finite-field libraries.

```bash
git clone https://github.com/Harshithasaravanan/Authentication_VC.git
cd Authentication_VC

python -m venv .venv
source .venv/bin/activate             # macOS / Linux
# Windows PowerShell: .\.venv\Scripts\Activate.ps1

python -m pip install numpy Pillow pypng pycryptodome
cd Auth/Authentication_VC/Authentication_VC
```

Generate a synthetic input image to avoid using personal information:

```bash
python -c "from PIL import Image; Image.new('RGB', (32, 32), (30, 120, 210)).save('demo.png')"
```

Encode it into three shares, reconstruct it with shares 1 and 2, and compare the result:

```bash
python shamir.py -e demo.png -n 3 -r 2
python shamir.py -d reconstructed.png -r 2 -i 1 2
python shamir.py -c demo.png reconstructed.png
```

Repeat with another distinct pair, such as shares 1 and 3, to explore the 2-of-3 property. The command-line utility reports encoding/decoding time and image-difference statistics. These instructions are derived from its argument parser; an end-to-end test has not been completed in this review.

### Set up the wallet UI

The wallet source is a Next.js application, but its original `package.json` and lockfile are absent. To reproduce it, restore the original dependencies from the development environment or initialize an isolated development manifest with Next.js, React, React DOM, Ethers.js v6, Bootstrap and Bootstrap Icons. Match compatible versions before building.

The active frontend expects these variables in the repository root's local environment configuration:

```dotenv
NEXT_PUBLIC_RPC_URL=http://127.0.0.1:8545
NEXT_PUBLIC_MNEMONIC=<disposable-local-test-mnemonic>
```

**Never put a real wallet recovery phrase in a `NEXT_PUBLIC_*` variable.** Such variables are exposed to browser code; the current approach is suitable only for throwaway development accounts.

Run or connect to a local Ethereum node (e.g., Anvil) with **chain ID 31337**, fund the disposable test wallet and deploy compatible test ERC-20 contracts. Update the addresses and decimals in `src/app/blockchain.json` to match the actual deployments. Historical deployment records alone do not start a local network or deploy contracts.

After restoring a working Next.js manifest, the usual development command is `npm run dev` (with a `dev` script defined as `next dev`).

### Set up the authentication services

The Python services use Flask, Flask-Limiter (root service), OpenCV, NumPy, Pillow, PyPNG, PyCryptodome, Requests and Cryptography. Tkinter is required for the desktop interface.

The earlier service is configured for port 5000 and the root service uses port 8000. Before starting either service, reconcile filenames and client/API payloads, replace hard-coded environment-specific settings and provide the missing root `utils.py` helper. The root service imports the sharing module from a nested directory, so its Python import path also needs to be configured.

## API reference

These are the active routes in the checked-in sources. The two Flask services have different request formats and should not be treated as interchangeable.

| Service | Method / route | Multipart form fields | Response / intent |
| --- | --- | --- | --- |
| Root | `POST /register` | `name`, `phone`, `email`, `file1`, `file2`, `org` | Stores roster details, two shares and original image; success/error JSON |
| Root | `POST /login` | `name`, `file`, `dec` | Loads original and restored image, validates shape and returns `mse` |
| Earlier | `POST /register` | `file` | Encodes and encrypts three shares; acknowledgement JSON |
| Earlier | `POST /login` | `file` | Attempts share decryption and reconstruction; acknowledgement/error JSON |

The root application configures default limits of 200 requests per day and 50 per hour, plus explicit registration and login limits (10/minute and 5/minute respectively). A custom JSON response handles HTTP 429.

## Engineering status and future work

The project demonstrates the image-sharing algorithm and separate authentication / wallet workflows. To evolve it into a reproducible, integrated application:

- Restore application manifests, missing helpers, Solidity contract sources and deployment scripts; document a fully repeatable setup.
- Connect a validated authentication decision to wallet access and transaction authorization instead of relying on separate workflows.
- Replace development-only keys and browser-visible mnemonic handling with an appropriate key management design; remove secrets and personal samples from source and history.
- Replace legacy encryption with authenticated encryption, strengthen key/share lifecycle management, and validate uploaded files and user-specific storage paths.
- Correct the image comparison arithmetic and introduce an evaluated decision rule; verify share-index handling and eliminate unsafe metadata parsing.
- Complete account allocation, transaction-receipt display and balance refresh; validate the error paths and external price-service failures.
- Add project-level unit, API, integration and blockchain tests. The vendored Forge tests are not an application-specific evaluation suite.

---

**H.A.D.** explores a combination of image processing, threshold cryptography and blockchain application development through a local-testnet wallet prototype.

**Screenshots**

<img width="504" height="514" alt="Screenshot 2026-12-30 at 15 24 24" src="https://github.com/user-attachments/assets/de28356d-2bac-4acf-9a00-ddefcb5e12ec" />

<img width="929" height="580" alt="Screenshot 2026-12-30 at 15 23 57" src="https://github.com/user-attachments/assets/fc738d58-820d-4b48-9e71-71bc25420d74" />



