---
title: How does zero data retention work in GitLaw?
slug: how-zero-data-retention-works
category: frequently-asked-questions-faqs
excerpt: "Which of GitLaw's AI providers keep nothing after processing your request, which do not, and what GitLaw itself stores."
updated: '2026-12-21'
---

Zero data retention (ZDR) means an AI provider keeps no copy of your content once it has answered a request. Anthropic, OpenAI, xAI and Mistral AI work this way for GitLaw. Voyage AI deletes content once it is processed. Google and Cloudflare are not covered: Google keeps request data for a limited time to monitor abuse. None of them use your content to train their models.

## What zero data retention means

When you use an AI feature, GitLaw sends the content needed for that task to an AI provider. By default, most providers keep a copy of each request for a period - often up to 30 days - to check for abuse.

Under zero data retention, the provider skips that step. It processes the request, returns the answer, and stores neither.

## Which providers it covers

| Provider            | What it does in GitLaw                                               | What it keeps after processing                                                      |
| ------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Anthropic           | The AI assistant's main model: chat, drafting, review and edits      | Nothing - zero data retention                                                       |
| OpenAI              | Finding templates and checking the quality of AI answers             | Nothing - zero data retention                                                       |
| xAI                 | Drafting new documents and web search                                | Nothing - zero data retention                                                       |
| Mistral AI          | Reading the text of PDF files                                        | Nothing - zero data retention                                                       |
| Voyage AI           | Indexing your saved documents for search                             | Nothing - it deletes content once processed                                         |
| Google (Gemini API) | Analysing files, playbook checks and finding signature fields        | Request data, for a limited time, for abuse monitoring only. No zero data retention |
| Cloudflare          | Opening web pages you link in a chat, so the assistant can read them | No zero data retention agreement                                                    |

The full list of providers that process your data is in [GitLaw Subprocessors](/knowledge-base/gitlaw-subprocessors).

## Do I need to switch it on?

No. For each provider marked zero data retention in the table, it is set on GitLaw's account with that provider, so it applies to every user on every plan. There is no setting to change.

## What zero data retention does not cover

It covers what AI providers keep. It does not change what GitLaw stores for you:

- **Your documents** stay in your account until you delete them.
- **Your AI chats** are saved so you can come back to them, until you delete them.
- **A record of AI requests** is kept on GitLaw's own infrastructure, so GitLaw can fix problems and check the quality of answers. The quality checks send parts of it to OpenAI, under zero data retention. Only a small number of team members who need it for their role can see it.

## Is my data used to train AI models?

No - not by GitLaw, and not by any provider in the table, Google included. See [Is my data used to train AI models?](/knowledge-base/is-my-data-used-to-train-ai)

## I need this for a security review

Email [privacy@git.law](mailto:privacy@git.law) and we will answer your questionnaire or due diligence questions.

## Further reading

- [How GitLaw Protects Your Data and Personal Information](/knowledge-base/how-gitlaw-protects-your-data-and-personal-information) - encryption, access controls and AI processing
- [Where We Store Data](/knowledge-base/where-we-store-data) - storage locations and infrastructure
- [GitLaw Subprocessors](/knowledge-base/gitlaw-subprocessors) - authorised third-party processors
- [Privacy Policy](/privacy-policy) - how GitLaw handles Personal Data
