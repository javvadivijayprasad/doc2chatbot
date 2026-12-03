# doc2chatbot 0.6.5

The first public release of the doc2chatbot Windows app.

## Download

`doc2chatbot-portable-0.6.5-win-x64.zip` (148 MB), for Windows 10 or 11, 64-bit.

Unzip it and run `doc2chatbot.exe`. There is no installer.

**SHA-256**

```
f3495f538b7c5e33278717c564310d724f34c13000e8ed65cd5cfadd59fa8d08
```

To check your download, open PowerShell in the folder that holds the zip and run:

```
Get-FileHash .\doc2chatbot-portable-0.6.5-win-x64.zip -Algorithm SHA256
```

The value shown should match the one above.

## Windows warning on first run

The app is not code-signed yet, so Windows shows "Windows protected your PC". Choose **More info**, then **Run anyway**. Only do this for a file whose checksum matches.

## What is in this release

- Ask questions of the documents in a folder, with sources listed under each answer.
- Find files by name or content: "find latest form 16 file".
- Every answer is checked against its sources, and a self-test measures search on your own folder.
- Optional: live share prices with a Finnhub key, and reading a page from websites you list.
- Reads PDF, Word, Excel, Markdown, text, HTML and LaTeX.
- Your keys are stored encrypted. The index stays on your computer.

## Before you use it

- You need your own OpenAI or Claude API key.
- To build the index, text from the files in the folder you choose is sent to your AI provider. Read `PRIVACY.txt` in the app folder.
- Start with a folder of documents, not a whole drive.
- Scanned and password-protected PDFs are found by file name only.

## Licences

doc2chatbot is free to use under the terms in `LICENSE.txt` in the app folder. The source code is not published. The app folder also includes `THIRD-PARTY-NOTICES.txt` for the libraries it bundles, and Electron's and Chromium's own notices.
