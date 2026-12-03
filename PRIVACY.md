# Privacy

This describes what the doc2chatbot Windows app does with your data. It is written from how the code works in version 0.6.4.

## The short version

- There is no doc2chatbot server and no account. The author of the app receives nothing: no files, no questions, no usage statistics, no crash reports.
- Your files and the index stay on your computer.
- To build the index and answer questions, text from your files is sent to the AI provider you choose, using your own key. That is the one place your content leaves your computer.

## What stays on your computer

Everything the app keeps is in your Windows profile, under `%APPDATA%\doc2chatbot`:

- **Settings**, including the folder you chose and the websites you listed.
- **Your keys**, encrypted with Windows' own data protection for your user account. The app never shows them again after you save them.
- **The index**: a database holding the names, paths, sizes and dates of your files, the text extracted from them, and the numbers used for search.

The index contains the text of your documents. Anyone who can read your Windows profile can read it, so treat it like the documents themselves. Deleting the `index` folder removes it.

Conversations are not saved. They are gone when you close the window.

## What is sent, and to whom

Nothing is sent until you save your settings.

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

## What the app does not do

- It does not send anything to the author or to any analytics or advertising service.
- It does not check for updates or download anything by itself.
- It does not contact any website you have not listed, and it does not follow links found inside a page.
- It does not read files outside the folder you chose, or inside any subfolder you marked with a `.doc2chatbot-ignore` file.
- It cannot send email, change files, or place trades. The share-price tool only reads prices.

## What happens at the provider

Once text reaches OpenAI, Anthropic, Finnhub or another service, that service's own terms decide how long it is kept and what it is used for. The app cannot control or recall it. Read your provider's data policy before indexing anything sensitive.

If nothing may leave your computer at all, this version of the app is not the right tool. A fully local mode, using a model that runs on your own machine, exists in the engine but is not yet offered on the app's setup screen.

## Other people's information

A folder often holds documents about other people: family tax papers, an employer's files, client contracts. You can agree to share your own information with a provider. You may not be able to agree on their behalf. Choose the folder with that in mind, and use `.doc2chatbot-ignore` to leave subfolders out.

## Removing everything

1. Close the app.
2. Delete the folder `%APPDATA%\doc2chatbot`. This removes the settings, the encrypted keys and the index.
3. Delete the folder you unzipped the app into.

Text already sent to a provider is not affected by this.

## Contact

Vijay Javvadi, vijay@vijayjavvadiresearch.ai
