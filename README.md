# Measurement WorkFlow

Measurement WorkFlow is a Windows desktop application for laboratory vibration and dynamics measurements. It supports LDV/SLDV and oscilloscope-based scan workflows, external function-generator sweeps, transmission-spectrum plotting, analyzer tools, and optional remote scan input through the companion website.

## Contents

- `PolytecApp/` - Windows WPF desktop application source.
- `APTM_Lab_Machine/` - remote-control website, Cloudflare Worker files, and user manual.
- `LegacyReference/Core/` and `LegacyReference/Core2/` - original MATLAB/PowerShell reference logic.
- `Tooling/` - optional lab/debug tooling.
- `ProductShowcase/` - optional cinematic product-showcase page source.

## Install The Desktop Software

Requirements:

- Windows
- .NET 8 SDK
- VISA runtime used by the lab instruments
- Polytec PSV/LDV software environment for LDV workflows

1. Open PowerShell in the package root.

2. Build the desktop app:

```powershell
dotnet build .\PolytecApp\PolytecApp.csproj -c Release
```

3. Publish the desktop app:

```powershell
dotnet publish .\PolytecApp\PolytecApp.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o .\PolytecApp\publish-single
```

4. Install to `C:\Program Files\Measurement WorkFlow`.

Open PowerShell as Administrator, then run:

```powershell
.\PolytecApp\Install-PolytecWorkflow-ProgramFiles.ps1
```

5. Start the software from:

```text
C:\Program Files\Measurement WorkFlow\Measurement WorkFlow.exe
```

The installer copies the published executable and source snapshot into the installation folder for lab reproducibility.

## Remote Website

The remote website lives in `APTM_Lab_Machine/`.

- `index.html` is the hosted remote interface.
- `_worker.js` is the Cloudflare Worker relay entry point.
- `Remote/` contains a mirrored remote site and Worker helper files.
- `docs/` contains the user manual.

Cloudflare secrets are not included. Generate and store your own values in Cloudflare before deploying the relay.

To publish the website with GitHub Pages or Cloudflare Pages, use `APTM_Lab_Machine/` as the website project folder.

## Publishing To Your Own GitHub

From the package root on your own computer:

```powershell
git init
git add .
git commit -m "Initial Measurement WorkFlow source package"
git branch -M main
git remote add origin https://github.com/YOUR-USER/YOUR-REPO.git
git push -u origin main
```

If you publish this publicly, review the source and choose a license intentionally. Without a license file, the code remains all rights reserved by default.

## Security Notes

Do not commit relay passwords, desktop keys, token secrets, Cloudflare API tokens, or lab machine credentials. Keep generated secret files outside the repository.
