# doc2chatbot 1.0.0

The first full release of doc2chatbot. It is free, with no limits.

What is new since the release candidates:

- A welcome screen and a two-step setup the first time the app opens.
- An "ask again" icon on every answer, beside the copy icon.
- With OpenAI or Claude, the search also tries two other wordings of your question, so it finds passages that use different words from yours.
- An answer that fails its double-check is tried once more with a wider search, and replaced only if the new answer passes.
- The app reads short files whole, and works out totals, averages and rankings for spreadsheets itself, so those answers do not depend on the AI model's arithmetic.
- Search by meaning now covers indexes of up to about 970,000 passages, four times what it could hold before. Existing indexes are kept as they are.
- A new look: a side panel showing what is being searched, example questions on the first screen, copy and edit icons on questions and answers, and settings split into sections with Save always in view.
- Much faster answers from models on your own PC.
- A list of websites you allow the app to read, in settings.

Earlier in 1.0.0: an optional guardrail that hides people's names, optional reading of email attachments, an optional licence key that shows who a copy is licensed to, and a new icon.

New in 0.14: nightly indexing. Switch it on in settings and the app indexes new files and mail every night at the time you choose, even when it is closed.

New in 0.13: you choose which mail is read (Inbox and Sent, or every folder) and how far back (3 months to everything), and settings shows how many messages each mailbox holds.

New in 0.12: Gmail, alongside Outlook. Because Google limits unreviewed apps that read Gmail, you connect it through a Google Cloud project of your own; the one-time steps are in `GMAIL-SETUP.txt` in the app folder.

New in 0.11: Outlook. Connect your mailbox in settings and ask questions about your mail, or find messages, alongside your files. It is read-only, covers Inbox and Sent for the last 12 months, and does not read attachments. Details are in `PRIVACY.txt`.

New in 0.10: web safety. If you let the app read websites, it now refuses adult sites and sites known for unlawful material, does not send requests for such content to the web, and discards pages that label themselves adult-only. Also new: a button that downloads the Ollama models for you, and much faster removal of a large folder from the index.

New in 0.9: a guardrail that hides sensitive values (passwords, keys, card, bank and ID numbers, email addresses, phone numbers) before any text is sent to an AI model. It is on by default and works on recognisable patterns; it does not catch names, addresses or secrets written in plain words. See `PRIVACY.txt`.

Also new: the app can search several folders with one index. Add folders in settings; what is already indexed is kept, and only new and changed files are read.

Also new since 0.6.5: you can run doc2chatbot entirely on your own PC with [Ollama](https://ollama.com). No API key, and no text from your files sent to an AI provider. It is slower and less accurate than OpenAI or Claude, and needs a capable PC.

To use it: install Ollama, run `ollama pull llama3.2` and `ollama pull nomic-embed-text` in Command Prompt, then choose **This PC, with Ollama** in the app's settings. The app picks the models it finds on your PC.

## Download

`doc2chatbot-portable-1.0.0-win-x64.zip` (148 MB), for Windows 10 or 11, 64-bit.

Unzip it and run `doc2chatbot.exe`. There is no installer.

**SHA-256**

```
3cab7642f52712352082f1bed3f3f485b9630dc504b17d38a6adc24243a306a7
```

To check your download, open PowerShell in the folder that holds the zip and run:

```
Get-FileHash .\doc2chatbot-portable-1.0.0-win-x64.zip -Algorithm SHA256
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

- You need your own OpenAI or Claude API key, or Ollama installed on your PC.
- With OpenAI or Claude, text from the files in the folder you choose is sent to that provider to build the index. With Ollama it stays on your PC. Read `PRIVACY.txt` in the app folder.
- Start with a folder of documents, not a whole drive.
- Scanned and password-protected PDFs are found by file name only.

## Licences

doc2chatbot is free to use under the terms in `LICENSE.txt` in the app folder. The source code is not published. The app folder also includes `THIRD-PARTY-NOTICES.txt` for the libraries it bundles, and Electron's and Chromium's own notices.
