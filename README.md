# Scribd Downloader

Save a Scribd document as a PDF with one command. It lands in your Downloads folder.

This is a copy of [themrsami/scribd-downloader](https://github.com/themrsami/scribd-downloader) by Usama Nazir. The script is their work; this page adds step-by-step setup for Mac and Windows.

**You need:** [Google Chrome](https://www.google.com/chrome/) and [Python 3](https://www.python.org/downloads/).

## Mac

**1. Set up (once).** Open Terminal, paste this whole block and press Enter:

```bash
cd ~
git clone https://github.com/materialcritic/scribd-downloader.git
cd scribd-downloader
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cat >> ~/.zshrc <<'END'

sc() {
  if [ -z "$1" ]; then echo "Usage: sc <scribd-url>"; return 1; fi
  (cd "$HOME/Downloads" && echo "$1" | "$HOME/scribd-downloader/.venv/bin/python" "$HOME/scribd-downloader/scribd-downloader.py")
}
END
source ~/.zshrc
```

If your Mac asks to install "command line developer tools", click Install, wait for it to finish, and paste the block again.

**2. Download a document (any time).**

```bash
sc "https://www.scribd.com/document/123456789/Document-Title"
```

## Windows

Install [Git](https://git-scm.com/download/win) too. When installing Python, tick **Add python.exe to PATH**.

**1. Set up (once).** Open **PowerShell**, paste this whole block and press Enter:

```powershell
cd $HOME
git clone https://github.com/materialcritic/scribd-downloader.git
cd scribd-downloader
py -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned -Force
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force | Out-Null }
Add-Content $PROFILE @'

function scribd($Url) {
  if (-not $Url) { "Usage: scribd <scribd-url>"; return }
  Push-Location "$HOME\Downloads"
  try { $Url | & "$HOME\scribd-downloader\.venv\Scripts\python.exe" "$HOME\scribd-downloader\scribd-downloader.py" }
  finally { Pop-Location }
}
'@
. $PROFILE
```

`Set-ExecutionPolicy` lets PowerShell load your own profile file, where the command is saved.

**2. Download a document (any time).**

```powershell
scribd "https://www.scribd.com/document/123456789/Document-Title"
```

On Windows the command is `scribd`, because `sc` already means something else there.

## Problems

- **Command not found:** close the terminal and open a new one.
- **Blank pages in the PDF:** some documents come out with an empty page after each real one. Delete them in Preview (Mac) or any PDF editor.
- **Pages missing or half loaded:** run the command again. Very large documents take several minutes.

## Note

Only download documents you have the right to access, and respect copyright and Scribd's Terms of Service.
