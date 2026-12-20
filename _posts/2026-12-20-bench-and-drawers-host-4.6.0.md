---
layout: post
title: "Bench and Drawers: PeerLLM Host 4.6.0 Lets You Pick the Engine Under Each Model"
date: 2026-12-20
author: Hassan Habib
categories: [PeerLLM, Hosts, LLooMA]
tags: [Hosts, Release Notes, Strata, ds4, llama.cpp, Qwen4, Mixture of Experts, Open Source]
description: "PeerLLM host 4.6.0 is out for the desktop app and the command-line host. Every model still runs on llama.cpp, and now the owner can switch a model, one at a time, to one of two more open source engines: Strata, which runs big mixture-of-experts models on modest graphics cards and downloads itself the first time it is needed, and ds4, which runs the newest frontier-class open models on Apple Silicon Macs and Linux CUDA machines, the DGX Spark included. Nothing switches on its own."
---

Walk into any serious workshop and look at where the tools are. The few that get picked up every minute sit on the bench, within reach. The rest live in drawers underneath. Nobody buys a bench wide enough to lay out every tool they own, because the bench is the expensive part and most tools are waiting most of the time. The skill is not in owning a bigger bench. It is in knowing what belongs on it right now, and reaching into a drawer for the rest without breaking stride.

Graphics memory is the bench. It is fast, it is small, and it is the reason most people cannot run the models they would like to. For as long as PeerLLM has existed, a host could only serve a model whose weights fit on the bench, more or less, with the rest of the machine's memory used as a slow and reluctant overflow. That rule was fine when the good open models were dense, meaning every weight is used for every token and all of them have to be close at hand. It is a bad rule for the models arriving now.

The models arriving now are mixtures of experts. A model like Qwen4-35B-A3B has thirty-five billion weights on paper and uses about three billion of them for any given token. Most of the model is waiting most of the time, exactly like the drawers. An engine built for that shape keeps the experts the model keeps reaching for on the bench, in graphics memory, and the rest in ordinary RAM, and swaps them as the conversation moves. The same card that could not hold the model at all suddenly runs it well. I call this release *Bench and Drawers*, because that is the whole idea: stop demanding a bench the size of the model, and let the host reach into the drawers.

Host 4.6.0 is out now for the desktop app and the command-line host, at the same version number as always. It is the release where a PeerLLM host stops being one engine and becomes three, and where you, the owner, decide which engine runs under which model. Here is what is new, what it means for you, and what you need to do.

## 0/ One Model, Three Engines

Until now, every model on every PeerLLM host ran on one engine, llama.cpp, through the excellent node-llama-cpp bindings. That has not changed, and I want to say so first. Every GGUF file you have downloaded still runs on llama.cpp, nothing in this release switches a model on its own, and a host whose owner never touches the new menu behaves exactly as it did yesterday. llama.cpp remains the default because it runs everything, on every GPU family the network supports, and it is the engine every check and payout on the network was built against.

What is new is a choice, made per model, in the place you already manage models. In the desktop app, open Available LLMs and look at the menu on a model's row. A model that can run on another engine now says so with a small tag, "Strata-ready" or "ds4-ready", and its menu gains one entry: "Run on Strata engine" or "Run on ds4 engine". Pick it, and from the model's next load it runs on that engine, with the tag changing to say which one. The same menu offers "Run on llama.cpp" to switch it back. In the command-line host the same choice is one command:

```
peerllm-host models engine Qwen4-35B-A3B-Q5_K_M strata
peerllm-host models engine Qwen4-35B-A3B-Q5_K_M llama.cpp
```

and `peerllm-host models list` marks which models can switch and which ones have. The switch itself asks nothing of you. It checks that an engine build exists for your machine, and if none does it refuses on the spot and says why, before anything is downloaded.

<img src="/assets/images/host-4.6.0-electron-llm-menu-strata.png" alt="Available LLMs in the desktop app: the Qwen4 35B A3B row carries a Strata-ready tag and its menu offers Run on Strata engine">

The switch is per model on purpose. A host that serves five models can keep four on llama.cpp and put the one big mixture of experts on the engine that was built for it. There is no global setting, because there is no engine that is right for every model on every machine.

Both new engines are other people's open source work, and I want to credit them by name before I describe what the host does with them.

## 1/ Strata: The Drawers

[Strata](https://github.com/Niko1221/Strata) is an engine written by Niko1221 and released under the MIT license, built for exactly the bench-and-drawers problem: large mixture-of-experts models on graphics cards that cannot hold them. It keeps a model's hot experts in graphics memory and the rest in RAM, and it is the reason a Qwen4-35B-A3B can now run on a card that would have refused it a month ago. It was boLT, a member of the PeerLLM community, who pointed me at it and asked whether hosts could use it. Thank you, boLT. This release exists because you asked, and that is exactly how I hope this network keeps getting built.

Strata is not a general GGUF runner. It runs models that have been prepared for it, through a pack that sits beside the model's GGUF and names the engine's arguments and the file to tokenize with. The host treats the presence of that pack as the signal: a model with its pack beside it is Strata-ready, and only such a model offers the Strata entry in its menu. In 4.6.0, a model in the PeerLLM catalog that has a prepared pack brings the pack with it. Download Qwen4-35B-A3B from the catalog and the host downloads the pack after the model file, checks its SHA-256, and unpacks it beside the model, so the model is Strata-ready the moment the download finishes. A pack that fails its check is reported and not kept, and the model stays on llama.cpp. Nothing half-verified is used.

<!-- SCREENSHOT: download center showing the Qwen4 pack downloading after the model file (Strata pack badge) -->
<!-- <img src="/assets/images/host-4.6.0-electron-pack-download.png" alt="The download center fetching the Strata pack beside the Qwen4-35B-A3B model file"> -->

The engine itself is also fetched for you. Strata ships one build per GPU family, with a checksum file, and in 4.5.0 you had to find the right one and point the host at it. In 4.6.0 the first time a model switched to Strata loads, the host reads your machine, picks the build it needs from Strata's pinned release, downloads it, checks it against the release's checksums, unpacks it under the host's data folder and starts it. The host knows the difference between an NVIDIA card whose driver can take CUDA 13 and one that needs CUDA 12, between the AMD generations that each get their own build, between an Intel card that takes the SYCL build and an Apple Silicon Mac that takes the Metal one. On my own machine, in the installed app, the engine download, the model load and the first correct answer took about half a minute from the moment I pressed send, with no hand step anywhere. The release the host fetches from is pinned inside the host, because Strata's protocol changes between engine versions and I want every host on a build that was tested on real machines before it shipped. Moving that pin is a host release of its own.

<img src="/assets/images/host-4.6.0-electron-chat-qwen4-strata.png" alt="The desktop app's LLM Chat answering a question with Qwen4 35B A3B running on the Strata engine.">

<img src="/assets/images/host-4.6.0-electron-logs-strata-fetch.png" alt="The Logs page of the desktop app showing the Strata engine being fetched for this machine, downloaded and started, then the model loading on Strata.">

<img src="/assets/images/host-4.6.0-electron-strata-engine-tag.png" alt="Available LLMs after the switch: the Qwen4 35B A3B row now carries a Strata engine tag">

If you built the engine yourself, a setting under Server > Advanced, or `strataEnginePath` in the command-line host, still lets you point at it.

A few honest limits. Strata ships no Vulkan build, no build for Intel Macs, and none for Linux on arm64, which includes the DGX Spark; such a machine is told so plainly when it tries. Under Strata the host does not apply grammars, refuses tool calls with a clear error, and reports the network's answer scoring as unsupported; those turns continue to go to llama.cpp, and the log says so. Strata is a young project that moves fast, which is the other reason the host pins a release instead of following the latest one.

## 2/ ds4: The Heavy Bench

The second engine is for the other end of the room. [ds4](https://github.com/antirez/ds4), also called DwarfStar, is written by antirez and released under the MIT license. It runs the newest generation of large open models: DeepSeek V4 and V4.1, GLM 5.2 and 5.3, Mistral 5, Qwen3.8 Flash Next and Qwen4-35B-A3B. These are models for machines with a lot of unified or graphics memory, the kind of thing a 64 or 128 gigabyte Apple Silicon Mac or a DGX Spark was built to do, and ds4 runs them on Apple Silicon Macs and on Linux GPUs, CUDA and ROCm, the DGX Spark included.

ds4 comes bundled. It runs inside the host's own engine worker, so there is nothing to download, install or point at. A model is ds4-ready when its GGUF's own header names one of ds4's architectures; the host reads the file, never its name, so a renamed file does not fool it. On a machine ds4 supports, such a model shows "ds4-ready" in Available LLMs and offers "Run on ds4 engine" in its menu. ds4 owns its own tokenizer and chat templates, keeps a reasoning model's thoughts apart from its answer, and reuses a conversation's prefix from turn to turn, which makes a long chat on a big model noticeably cheaper.

<img src="/assets/images/host-4.6.0-electron-llm-menu-ds4.png" alt="Available LLMs on a DGX Spark host: a Qwen4 35B A3B row marked ds4-ready with its menu offering Run on ds4 engine, and a second row already running on the ds4 engine.">

<img src="/assets/images/host-4.6.0-electron-chat-qwen4-ds4.png" alt="LLM Chat on a DGX Spark host answering a question with Qwen4 35B A3B running on the ds4 engine.">

On Windows and on Intel Macs ds4 is not available, and every model there keeps running on llama.cpp. I will come back to Windows. As with Strata, grammars, tool calls and answer scoring stay with llama.cpp for now.

## 3/ Two Small Libraries

Neither engine was built to be driven by a Node.js program, and the PeerLLM host is one. Strata runs as its own process and speaks a line protocol over standard input and output; ds4 is a C library with no bindings. Rather than wire either directly into the host, I wrote two small open source libraries that anyone can use, inside or outside PeerLLM: [`@hassanhabib/strata-node`](https://github.com/hassanhabib/strata-node), which supervises a Strata engine process, streams its tokens and verifies its release artifacts, and [`@hassanhabib/ds4-node`](https://github.com/hassanhabib/ds4-node), a native binding over ds4. Both are on npm under the MIT license, both are independent of the projects they wrap, and both are built to The Standard, test first, the way everything I ship is built. The host depends on them like any other package. If you want to drive Strata or ds4 from your own program, they are yours to use.

## 4/ Since Last Time

Two releases shipped between the last post and this one, and they matter for the same reason this one does. 4.4.0 changed how a host stores a conversation's working memory on the graphics card, from sixteen-bit numbers to eight-bit ones, which halves the space each context takes and lets the same card hold roughly twice the conversation. Generation speed is unchanged and the quality difference is below what I could measure. A setting restores the old behaviour if you want it. 4.4.0 also began teaching the host's llama.cpp builds the Qwen4 tokenizer, Linux first, and a Strata pack carries its own tokenizer, so Qwen4-35B-A3B runs on Strata wherever Strata runs. That is what made it the first model to get a pack in the catalog. 4.5.0 introduced the engine switch itself, with the engine placed by hand; 4.6.0 is where it stopped needing a hand.

## 5/ Standing Still

If you stay on an older version, nothing breaks. Hosts below 4.6.0 keep serving inference, storage and tools exactly as before, on llama.cpp, with the same checks and the same payouts. What you miss is the ability to serve the models that need the drawers, and the network needs those models served. A host that can run a Qwen4-class model on a modest card is a host with more work to do. As always, the network will raise its minimum version over coming releases and I will announce the date before it arrives.

## 6/ Moving Up

For the desktop app, sign in to the hosts portal and open the Downloads page at https://hosts.peerllm.com/downloads. Pick the 4.6.0 installer for your platform and run it over your current install. Your settings, your models and your storage stay where they are. For the command-line host, run:

```
npm install -g peerllm-host-cli@4.6.0
```

then restart the host, or the service if you run it as one.

After you upgrade, open Available LLMs. If you want to try Strata, download Qwen4-35B-A3B from the catalog, wait for the pack to finish beside it, and pick "Run on Strata engine" from its menu. The first load fetches the engine; every load after that is just a load. If you are on an Apple Silicon Mac or a Linux CUDA machine with one of ds4's models, pick "Run on ds4 engine" instead. If something does not fit your machine, the host will tell you why rather than fail quietly. And if you never open that menu, your host carries on exactly as before.

## 7/ The Future

A network of ordinary machines wins or loses on how much of the world's hardware it can put to work. Every time the rule was "the model must fit on the bench", a whole class of machines was shut out: the gaming PC with a good card and ordinary RAM, the laptop with unified memory, the workstation with yesterday's GPU. Bench and Drawers lets those machines in, for the models that matter most right now. That is the point of this release, and it is in service of the same thesis as every release before it: anyone, with fancy hardware or without it, should be able to join the network and earn from it.

Three things are next. The first is Windows for ds4, which needs a port of the engine that does not exist yet; I will get back to it, and I would rather say so than pretend. The second is more packs in the catalog, so that the engine choice becomes an ordinary part of adding a model rather than a feature of one. The third is making the choice disappear: a host should be able to tell you, before you download a model, which engine it would run on and how well, and eventually pick for you. 4.6.0 puts the choice in your hands. The releases after it should make it one you rarely have to think about.

Both engines in this release are open source, written by people who are not me, for problems they cared about, and given away. PeerLLM stands on that kind of work, and I try to add to it in the same spirit. The libraries I wrote to bring them in are open too, built in the open, and yours to use.

If you want to try it, here is the plain version. Being a host costs five dollars a month. The network is early and traffic is still slow, so there is no guarantee of profit at this stage. What you get today is a seat at the start of this, a machine that works for you instead of only for itself, and now a machine that can serve models it could not serve last month. If that trade sounds fair, [sign up as a host today](https://www.peerllm.com/join-as-host.html).

---

**Hassan**
