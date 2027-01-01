---
title: "localAI WebLLM: Run AI Locally, Right in Your Browser"
description: Run AI on your own machine through your browser, with nothing to install. Here's what that means if you use websites, and if you build them.
postDate: 2027-01-01
author: Sophie A
image: /assets/images/posts/localai-webllm.png
ogImage: /assets/images/posts/localai-webllm.png
---

You can run AI locally on your own machine, right in your browser, with nothing to install.\
The chat on this website does exactly that.

[localAI WebLLM](/tools/webllm/) launched in November, and was demoed at the [localAI 2026 EOY Show & Tell](/events/localai-show-and-tell-2026/).\
The demo showed it from two sides: for people who use websites, and for people who build them.

<p><a href="/tools/webllm/" class="btn btn-primary btn-lg">Try <span class="brand-name">localAI</span> WebLLM<i class="bi bi-arrow-right ms-2"></i></a></p>

## If you use websites

Running AI on your own computer usually means installing an app, choosing a model and working out the settings.

For a website to use your local AI, the website has to support it.\
There are two ways it can do that:

- **Connect your own.** Some websites let you add a local endpoint, which is the address of the AI already running on your computer.
- **WebLLM built in.** Some websites run the model right on the page, so there's nothing to install or connect.

A website can offer both.

This website has WebLLM built in, and here's what that's like to use:

- **It recommends a model.** It looks at your device and picks one that should run well. You can choose a different one.
- **You download it once.** Models are about 300 MB to 5 GB. Next time, it starts almost straight away.
- **It works offline.** Turn off your internet after the download, and it still answers.
- **You can delete it any time.** Delete it in the chat, or clear the website's data in your browser and it goes too.
- **It's private.** What you type stays on your device.

<figure class="post-shot">
<a href="/assets/images/posts/localai-webllm/choose-a-model.webp"><img src="/assets/images/posts/localai-webllm/choose-a-model.webp" alt="The model list, with Qwen3.5 2B marked Best fit, and a Delete link next to the saved model" width="1880" height="1227" loading="lazy"></a>
<figcaption>The model that suits your device is marked "Best fit". Anything you've saved can be deleted at the top.</figcaption>
</figure>

## If you build websites

Adding AI to a website usually means paying for an API.\
Every question goes to someone else's server, and every answer costs you tokens.

With WebLLM, the model runs on your visitor's device, so you don't pay for tokens.

## What it's good for

### A better way to search

Think of a website with a lot of information, like a wiki.\
Most have a search box, but it's much easier to ask a question in your own words, or ask for something to be explained.

The usual way is to take the information off the website, send it to an AI company, pay for the answer and bring it back.

With WebLLM, the model is already on the page, and so is the information.\
You make a tool that lets the model read from your website, and nothing has to leave.

<figure class="post-shot">
<a href="/assets/images/posts/localai-webllm/ask-a-question.webp"><img src="/assets/images/posts/localai-webllm/ask-a-question.webp" alt="Someone asks what LM Studio is good for, and the chat explains it with a link to a page on the website" width="1880" height="907" loading="lazy"></a>
<figcaption>A question in your own words. The answer comes from the localAI guides, with a link to the page.</figcaption>
</figure>

### How localAI WebLLM does it

Small models don't know anything about localAI, and they can make things up.\
So localAI WebLLM checks the website first.

Ask "What's on next?" and it looks up the events.\
Ask "How do I join the group chat?" and it gets the real links.

<figure class="post-shot">
<a href="/assets/images/posts/localai-webllm/site-tools.webp"><img src="/assets/images/posts/localai-webllm/site-tools.webp" alt="Someone asks how to join the group chat, and the chat replies with links to Matrix, Telegram, Discord and Signal" width="1880" height="907" loading="lazy"></a>
<figcaption>"Got the community links" shows that it used one of the website's tools.</figcaption>
</figure>

## Is it secure?

It's as secure as your browser.

WebLLM runs inside the browser, with the same limits as any other website.\
If it tried to download a file, your browser would handle it the same way as any other download.

That doesn't make every website that uses it safe.\
A bad website can still try to trick you, with or without AI, so you still need to trust whoever made it.

## What it can't do

These are small models, so they won't match the big cloud services, and they do make mistakes.

For example, when asked what people talked about at the Canberra catchup, it said there were no events coming up.\
The answer is on this website, but it looked in the wrong place, so check anything important.

It can be slow on older devices, and it needs a browser that supports WebGPU, like a recent version of Chrome, Edge or Safari.

## What's next

The demo showed something to fix.\
The chat has tools, but nothing on the page tells you what they are.\
For now, you can ask it "What tools do you have?"

People also had some great questions:

- Could it do speech to text, so you can talk instead of type?
- Could a company train a model on its own support guides?
- Who's responsible if the model gets something wrong?

Not all of these have answers yet.\
If you have ideas, come and talk about them in the [group chat](/community/).

## Links

- [localAI WebLLM](/tools/webllm/): try it on this website
- [WebLLM](https://webllm.mlc.ai/): the open source project that makes it work
- [Hardware Calculator](/tools/hardware-calculator/): see which bigger models your computer can run
- [Where to Start](/resources/getting-started/): run AI in an app instead
