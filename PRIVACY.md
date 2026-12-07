# Privacy

This describes what the doc2chatbot Windows app does with your data. It is written from how the code works in version 1.0.0.

## The short version

- There is no doc2chatbot server and no account. The author of the app receives nothing: no files, no questions, no usage statistics, no crash reports.
- Your files and the index stay on your computer.
- If you choose OpenAI or Claude, text from your files is sent to that provider to build the index and answer questions, using your own key. That is the one place your content leaves your computer.
- If you choose **This PC, with Ollama**, the index and the answers are made on your own computer and no text from your files is sent to any AI provider.

## What stays on your computer

Everything the app keeps is in your Windows profile, under `%APPDATA%\doc2chatbot`:

- **Settings**, including the folders you chose and the websites you listed.
- **Your keys**, encrypted with Windows' own data protection for your user account. The app never shows them again after you save them.
- **The index**: a database holding the names, paths, sizes and dates of your files, the text extracted from them, and the numbers used for search.

The index contains the text of your documents. Anyone who can read your Windows profile can read it, so treat it like the documents themselves. Deleting the `index` folder removes it.

Conversations are not saved. They are gone when you close the window.

## What is sent, and to whom

Nothing is sent until you save your settings.

The first five rows of this table apply to OpenAI and Claude. With the Ollama option, those steps run on your PC: the app talks only to the Ollama program on the same computer (`127.0.0.1`), and nothing in those rows leaves it. This holds for models stored on your PC. Ollama also offers models that run in its cloud; if you type the name of one of those, your text goes to Ollama's servers under Ollama's terms. The share-price and web-page rows apply whichever option you choose.

| When | What is sent | To |
| --- | --- | --- |
| Indexing | The text of every readable file in the folder, in passages, with the file's name and section headings | The embeddings service: OpenAI if you use an OpenAI key, or the service you entered if you use Claude |
| Each question | Your question | The embeddings service and the AI provider |
| Each answer | Your question, the last few turns of the conversation, and the passages that matched: up to 24 short ones to pick the best, then up to 6 in full | The AI provider |
| Double-check (if on) | The answer and the same passages again | The AI provider |
| Self-test (when you run it) | About 20 passages picked from your index | The AI provider |
| Share prices (if you added a key) | The ticker symbols or company names in your question | Finnhub |
| Web pages (if you listed sites) | A request for one page, which shows the site your internet address | The site you listed |

Requests for files, such as "find latest form 16 file", are answered from the index on your computer and send nothing.

## The guardrail for sensitive values

Before any text is sent to an AI model or an embeddings service, the app replaces sensitive values with a tag such as `[CARD NUMBER]` or `[EMAIL]`. This applies to document text sent for indexing, the passages sent with a question, your question, and the double-check. It is on unless you switch it off in settings.

It hides:

- passwords, PINs, secrets and usernames that follow a label, such as `Password: ...`
- API keys and private keys
- card numbers, confirmed with the card checksum
- bank account, routing, IFSC, SWIFT and IBAN numbers
- SSN, Aadhaar, PAN, passport, driving licence and other labelled ID numbers, and dates of birth
- email addresses and phone numbers

A second, optional setting also hides people's names. It finds a name after a title, a greeting, a sign-off or a label such as `From:` or `Manager:`; a common given name followed by a surname; and any further appearance of a name already found in the same text. It is off unless you switch it on, because answers can then no longer say who wrote or said something.

It works by recognising patterns, so it has limits you should know:

- Without the names option it does **not** hide people's names. With it, unusual names and names in unexpected places are still missed, and a capitalised word that is not a name can occasionally be hidden.
- It does **not** recognise postal addresses, salaries, medical details, or a secret written in ordinary words with no label.
- An unusual format can be missed, and an ordinary number can occasionally be hidden by mistake.
- The index on your computer keeps the original text. The guardrail controls what is sent, not what is stored locally.
- Anything indexed with a version before 0.9.0 was sent without it.

Treat it as a second line of defence. Choosing which folders to index is still the first.

## Web safety

If you list websites, the app reads one page at a time from those sites only. On top of that list, three checks are built in and cannot be switched off:

- Adult sites, and sites known for pirated or other unlawful material, are never read and cannot be added to the list.
- A question that asks the web for adult content, or for help with something unlawful, is not sent to the web. The app answers from your documents only and says so.
- A page that labels itself adult-only, or consists mostly of explicit words, is discarded.

This is a filter built on word lists and on labels that sites put on their own pages. It can miss a site it does not know about. The app does not ask for or check anyone's age; adult content is blocked for everyone.

## Outlook and Gmail

Connecting a mailbox is optional. What follows applies to both. If you connect one:

- You sign in on Microsoft's or Google's own page in your browser. The app never sees your password. The provider gives the app a sign-in token, which is stored encrypted on your computer like your keys.
- Gmail is connected through a Google Cloud client that you create yourself (see `GMAIL-SETUP.txt`). Its client ID is stored in the settings, and its client secret is stored encrypted.
- The app asks for one permission: to read your mail. It cannot send, delete, move or change anything.
- It reads the mail you choose in settings: Inbox and Sent only, or every folder except Junk, Deleted and Drafts; and the last 3 months, 12 months, 2 years, or everything. The default is Inbox and Sent for the last 12 months. For each message it reads the subject, sender, recipients, date and the message text. Attachments are read only if you tick that option, and then only PDF, Word, Excel, text and CSV files up to 10 MB; they are saved next to the message and treated like your documents.
- A copy of each message is kept as a text file in the `mail` folder under `%APPDATA%\doc2chatbot`, and its text is added to the index. Treat that folder like the mail itself.
- Message text is then handled exactly like your documents: it is sent to the AI provider you chose when it is indexed and when it is used in an answer, after the guardrail has hidden what it recognises. With the Ollama option it stays on your PC.
- Email often contains other people's words and details. The note below about other people's information applies in full.
- **Disconnect** in settings deletes the stored sign-in and every saved message, and the index drops them on its next run. To withdraw the permission at the provider as well, remove doc2chatbot from the list of apps in your Microsoft or Google account.

## Licence key

A licence key is optional. If you enter one, it is stored in the settings file on your computer and checked on your computer. It holds the name and email it was issued to. It is never sent anywhere.

## Nightly indexing

If you switch on nightly indexing, the app adds one task to Windows Task Scheduler, named "doc2chatbot nightly index". At the time you chose, it starts the app without a window, does the same indexing the app does when open (including the same sending of text to your AI provider, after the guardrail), and exits. Switching the setting off removes the task. You can also see and delete it in Task Scheduler.

## What the app does not do

- It does not send anything to the author or to any analytics or advertising service.
- It does not check for updates or download anything by itself.
- It does not contact any website you have not listed, and it does not follow links found inside a page.
- It does not read files outside the folder you chose, or inside any subfolder you marked with a `.doc2chatbot-ignore` file.
- It cannot send, delete or change email, change files, or place trades. The share-price tool only reads prices.

## What happens at the provider

Once text reaches OpenAI, Anthropic, Finnhub or another service, that service's own terms decide how long it is kept and what it is used for. The app cannot control or recall it. Read your provider's data policy before indexing anything sensitive.

If nothing may leave your computer at all, choose **This PC, with Ollama** on the setup screen, use models downloaded to your PC, and leave the share-price key and the website list empty. Ollama is a separate program from another publisher, with its own terms and its own settings; this statement covers only what doc2chatbot does.

## Other people's information

A folder often holds documents about other people: family tax papers, an employer's files, client contracts. You can agree to share your own information with a provider. You may not be able to agree on their behalf. Choose the folder with that in mind, and use `.doc2chatbot-ignore` to leave subfolders out.

## Removing everything

1. Close the app.
2. Delete the folder `%APPDATA%\doc2chatbot`. This removes the settings, the encrypted keys and the index.
3. Delete the folder you unzipped the app into.

Text already sent to a provider is not affected by this.

## Contact

Vijay Javvadi, vijay@vijayjavvadiresearch.ai
