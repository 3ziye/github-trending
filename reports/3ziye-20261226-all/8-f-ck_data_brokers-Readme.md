# f*ck_data_brokers.py

![The man in the fedora gives the signal, a small shredder finds a data broker, buries him in letters and shreds the photos and IDs he collected](assets/banner.gif?raw=true)

[![Tests](https://img.shields.io/github/actions/workflow/status/gary23w/f-ck_data_brokers/tests.yml?branch=main&label=Tests&style=flat-square&labelColor=000000)](https://github.com/gary23w/f-ck_data_brokers/actions/workflows/tests.yml)
[![Stars](https://img.shields.io/github/stars/gary23w/f-ck_data_brokers?style=flat-square&labelColor=000000&color=2e2e2e)](https://github.com/gary23w/f-ck_data_brokers/stargazers)
[![Forks](https://img.shields.io/github/forks/gary23w/f-ck_data_brokers?style=flat-square&labelColor=000000&color=2e2e2e)](https://github.com/gary23w/f-ck_data_brokers/forks)
[![License](https://img.shields.io/github/license/gary23w/f-ck_data_brokers?style=flat-square&labelColor=000000&color=2e2e2e)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/gary23w/f-ck_data_brokers?style=flat-square&labelColor=000000&color=2e2e2e)](https://github.com/gary23w/f-ck_data_brokers/commits/main)

🌐 **[Language guides](https://github.com/gary23w/f-ck_data_brokers/wiki/Language-guides)**　[English](#use-it-without-ai) · [简体中文](https://github.com/gary23w/f-ck_data_brokers/wiki/Chinese-Simplified) · [繁體中文](https://github.com/gary23w/f-ck_data_brokers/wiki/Chinese-Traditional) · [Português](https://github.com/gary23w/f-ck_data_brokers/wiki/Portuguese) · [Español](https://github.com/gary23w/f-ck_data_brokers/wiki/Spanish) · [Français](https://github.com/gary23w/f-ck_data_brokers/wiki/French)

**[Opt out of all eligible brokers where you live](#opt-out-of-all-eligible-brokers)** · [Coverage by location](docs/batch-coverage.md) · [Broker-by-broker sources](docs/batch-sources.csv)

[Official website](https://databrokers.dev/) [Databrokers Myth Debunked](https://databrokers.dev/#myth)

[![Join the Agent Garrett Discord](https://img.shields.io/badge/Discord-Join%20Agent%20Garrett-2e2e2e?style=flat-square&labelColor=000000&logo=discord&logoColor=00ef72)](https://agent.garrettstimpson.ca/discord)

Are you a data broker? [Read this](https://garrettstimpson.ca/posts/2026/12/18/dear-data-brokers/)

> **Free and open source, for anyone to use. By using it you accept the [policy](policy.md):** you send the letters and you are responsible for them. The people who make this tool are not responsible for how anyone uses it.

I remove people's data from data brokers. It is one of my main part-time jobs, and it has been a wild ride.

All I want to do is help people. In the world of AI, that has become next to impossible. From where I sit, data brokers have ramped up production almost 1000x since GPT-4 came out. Every scraper got smarter, every profile got fatter, and every "people search" site got a hundred cousins.

Then it hit me: I do not have a trillion dollars. By my rough estimate that is what it would cost in compute to clean up everyone's data for them, properly and automatically. I cannot do it for everyone.

I am fed up with what everyone is put through. So here is my response:

**`f*ck_data_brokers.py`**

One Python file. No dependencies. Free. It runs on your computer, keeps your details on your computer, and makes data brokers delete you.

## Star this repository

Every star is one more person these companies have to answer. The more stars, the sooner they learn their lesson.

It costs you one click. It costs them a compliance department.

## The platinum option: let Agent Garrett do it

This tool is free and always will be. It is also work: nearly 900 companies, their excuses, their forms, their silence, and then next month they collect you again.

[Agent Garrett](https://agent.garrettstimpson.ca/remove) is the service I built to do all of it for you. Set it and forget it (you can do it for free with this tool if you cannot afford the subscription!).

**Persistence is the point.** Agent Garrett does not get bored and does not get tired. It sends every request, reads and answers what brokers write back, follows up when one goes quiet, and checks again every month.

## Who these people are

Data brokers are companies you have never heard of. They collect your name, your address, your phone number, your relatives and your habits, without asking. They sell all of it to anyone with a credit card. Then they write "we value your privacy" at the bottom of the page and expect you to keep a straight face.

More than 700 of them signed a government registry admitting, in writing, that selling people is their business. That makes them very easy to find.

## What this does to them

1. Gets the list of registered data brokers. All 600 and more.
2. Writes each one a real legal deletion and opt-out letter in your name, quoting the law where you live.
3. Sends the letters from your own free mailbox, or hands them to you ready to send.
4. Reads what they write back and tells you which excuse it is and what to answer.
5. Chases t