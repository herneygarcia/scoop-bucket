# herneygarcia/scoop-bucket

[Scoop](https://scoop.sh) packages for [@herneygarcia](https://github.com/herneygarcia) projects.

## treat_pdf

Merge and split PDF files on your own computer. For Windows 10/11, 64-bit.

No Scoop yet? Install it first, in PowerShell (from [scoop.sh](https://scoop.sh)):

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

Then:

```powershell
scoop bucket add herneygarcia https://github.com/herneygarcia/scoop-bucket   # once
scoop install herneygarcia/treat-pdf     # install
scoop update treat-pdf                   # update
scoop uninstall treat-pdf                # remove
```

treat_pdf appears in the Start menu under **Scoop Apps**.

**First open:** treat_pdf isn't signed yet, so Windows may show "Windows protected your PC".
Click **More info**, then **Run anyway**. Some antivirus programs also distrust unsigned apps.

**After uninstalling**, the log folder stays at `%LOCALAPPDATA%\treat_pdf`; delete it by hand if you like.

Each release of [treat_pdf](https://github.com/herneygarcia/treat_pdf) updates the manifest here.
The [install test](.github/workflows/test.yml) installs it with Scoop on Windows after every update.
