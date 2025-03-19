***
**This page is being deprecated in favor of our [new bounties page](https://guides.getalby.com/developer-guide/bounties/alby-browser-extension-bounties) where you find all active and successfully claimed bounties.**

***


# Active Bounties 🛠 💰
Alby is offering bounties for the challenges listed below. We have bounties for coding and non-coding related topics.
Relevant contributions will be reviewed and accepted by active contributors. 

If you want to:
* start working on a bounty 
* ask about the status of a bounty
* propose a new bounty
* or if you need help

please reach out to hello@getalby.com or join our #alby channel on [Bitcoin Design discord](https://discord.gg/EdBxB4wd) and let us know.

Before tackling technically more complex bounties please have a look at [our contribution guidelines](https://github.com/getAlby/lightning-browser-extension#-contributing) and make sure to talk to us first so we can support you.\
Think about creating a concept first. A concept can help to align before any development is done and _time wasted_.

### Currently active bounties
* [Create a WebLN boost widget](https://github.com/getAlby/lightning-browser-extension/wiki/Bounties#create-a-webln-boost-widget)
* [Integrate Lightning payments in a music player](https://github.com/getAlby/lightning-browser-extension/wiki/Bounties#integrate-lightning-payments-in-a-music-player)
* [Add Value 4 Value to a RSS Reader](https://github.com/getAlby/lightning-browser-extension/wiki/Bounties#add-value-4-value-to-a-rss-reader)
* [Support keysend payments for tipping options](#support-keysend-payments-for-tipping-options)
* [Add tipping support on Mastodon instances](#add-tipping-support-for-mastodon-instances)
* [Developer Guides and Videos](#developer-guides-and-videos)
* [Guides and Videos for users](#guides-and-video-guides)




## Create a WebLN boost widget

Description: Extract the makers.bolt.fun voting button (e.g. see the [story page](https://makers.bolt.fun/blog/post/story/99/sign-in-with-lightning) in a reusable widget that can be embedded in to any website. 
Similar to [Rene's widget](https://widgets.twentyuno.net/). This can be a Boost button that counts up the longer the user presses the button and then sends sats using WebLN. 

Payout: 56k sats


## Integrate Lightning payments in a music player

Use the [Alby OAuth Wallet API](https://guides.getalby.com/alby-wallet-api/reference/getting-started) to allow users to stream payments from one of the open source music players to the artists.

This bounty needs some research first and we need to check what is possible and then integrate the Alby OAuth API into the players. 
For example: an idea is to extract lightning payment details (as Alby currently already does) from YouTube channels and videos and allow the [YouTube-Music player app](https://github.com/steve228uk/YouTube-Music) or [Nuclear player](https://nuclear.js.org/)
 (or some other player) to send payments/boosts to the artists while listening to the tracks.

Also an option could be to add WebLN to a web player like [amplitudejs](https://521dimensions.com/open-source/amplitudejs)

This first needs some research on what is possible, but we're pretty excited about this and you'll get detailed support from the Alby team.

Payout: 260k sats


## Add Value 4 Value to a RSS Reader

[Feedbin](https://github.com/feedbin) is a popular hosted and open source RSS reader. Similar to podcast players we can integrate lightning Value 4 Valye payments into an RSS reader. The reader extracts the lightning details (e.g. the keysend information similar to the podcast:value tag) and allows the user to send lightning payments to the author directly from the reader. 
Integrate WebLN or the Alby OAuth API to make this possible.

Payout: 335k sats

## Support keysend payments for tipping options

Description: Alby allows users to tip creators on various platforms like YouTube, Twitter, BitcoinTV, GitHub, etc. Currently this works by sending sats to a lightning address (LNURL). (see [this example](https://twitter.com/Bumi/status/1514292056591675395))
Additionally to LNURL we should also support keysend payments. Keysend payments are already supported in Alby so the tipping only has to be adjusted to use the node pubkey additionally to a lightning address/lnurl string. 

Issue: [#792](https://github.com/getAlby/lightning-browser-extension/issues/792) 

Payout: 185k sats

**Bounty patrons**: anonymous

## Add tipping support for Mastodon instances

Description: Mastodon is a free and open sources, federated microblogging service similar to Twitter. There are active Bitcoin related instances, for example: [bitcoinhackers.org](https://bitcoinhackers.org/)
Similar to the [tipping feature on Twitter and Vimeo](https://github.com/getAlby/lightning-browser-extension/blob/master/src/extension/content-script/batteries/VimeoVideo.ts) Alby should support tipping of profiles on Mastodon instances. 

Issue: #[476](https://github.com/getAlby/lightning-browser-extension/issues/476)

Payout: 30k sats

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (40k sats).


## Contribute to the translation of Alby

Description: Contribute to the translation of Alby into your language. See [here for details](https://github.com/getAlby/lightning-browser-extension/blob/master/doc/CONTRIBUTION.md#translations) 

We pay out this bounty based on the number of strings translated. Please send a screenshot from Weblate of that number with hello@getalby.com. 

Payout: 60k sats for the translation of all strings into one language.

## Developer guides and videos
Description: Alby has useful tools to integrate bitcoin lightning payments into web and mobile apps. Let's write use case specific guides for developers to make it even easier to get started.  
This bounty is for any guide contributions of any form. This can be for example written or as a video.
- How to accept lightning payments for my e-commerce website using an Alby lightning address to request a lightning invoice and [Alby tools](https://github.com/getAlby/alby-tools) to verify payments

Payout: 60k sats 

## Guides and video guides for users

Description: Our goal should be to make it as easy as possible for new users to get onboarded and learn how to setup and use Alby. For this Alby needs better user guides. 
This bounty is for any guide contributions of any form. This can be for example written or as a video.
Here are a few ideas: 

* How to connect Alby to your LND node
* How to receiving sats for YouTube (or Soundcloud, or ...) channels and videos
* How to setup your WordPress website to receive lightning payments (paywall or tips)
* How do podcasting 2.0 Value 4 Value payments work and how are they set up
* How to enable Value 4 Value payments for your website

Payout: 30k sats 

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (160k sats).


# Contribute to Alby's bounty program

**If you want to support Alby's bounty program, please [donate here](https://getalby.com/p/bounties).**

We would appreciate your contribution a lot! 🙏

# Past, claimed bounties

## Create a Liquid Network web wallet

Building a [Liquid Network](https://blockstream.com/liquid/) web wallet that could be used with the Alby Extension and its [APIs](https://guides.getalby.com/developer-guide/v/alby-browser-extension-apis/window.liquid). It can be a new wallet or it can be build upon [louisinger's web wallet](https://github.com/louisinger/alby-liquid-wallet), which is open-source. 

**Requirements:**
- Submitted wallet should be a fully functioning Liquid Network wallet working in a browser
- Wallet should allow to manage both bitcoin and assets issued on Liquid
- Wallet should bee characterised with smooth UX that can be easily used by a variety of users
- Wallet should have a state of the art UI comparable to other web wallets in order to be attractive to users

**Nice to have:**
- Assets prices displayed in the wallet
- Assets logos displayed in the wallet
- Wallet is a Progressive Web App
- Management of [Bitcoin layer 1 on-chain funds as well](https://balls.dev/webbtc/addresses/getAddress/)

Payout: 2.1 mln sats

**Bounty patrons**: [Blockstream](https://blockstream.com/) (1.05 mln sats)

## Value 4 Value web-player with boost and sats streaming option

Description: [Many podcasts](https://podcastindex.org/podcast/value4value) integrate lightning based Value 4 Value payments that allow listeners (with a player that supports it) to stream payments and send [boostagrams](https://github.com/lightning/blips/blob/master/blip-0010.md) to the podcaster. All this based on  open standards. This bounty is to integrate the [WebLN](https://www.webln.guide) JavaScript interface into a web audio player that allows podcasters to embed their episodes on their websites and listeners to send boosts from the web.
See for example the player on [nodesignal.space](https://nodesignal.space/2022/09/11/nodesignal-talk-e46-starbackr-mit-egge/). 
As player could be used: [shikwasa](https://shikwasa.js.org/) or [amplitudejs](https://521dimensions.com/open-source/amplitudejs) or [howlerjs](https://howlerjs.com/) for example.

Payout: 175k sats

## Create a Bitcoin Lightning monetization plugin for peer-tube

Description: PeerTube is a free and open-source, decentralized, federated video platform. For example [BitcoinTV](https://bitcointv.com/) uses peer-tube to provide their great service. Alby already supports tipping to Lightning Addresses on Twitter, YouTube and BitcoinTV. But a native integration of Lightning payments into peer-tube instances would allow much more functionalities for visitors and creators. You can think of a Wordpress widget for accepting Lightning payments but for video platforms running on peer-tube.

Payout: 400k sats

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (300k sats) - anonymous (100k sats)

## Add value4value payments to [podcastindex.org](https://podcastindex.org/)

Description: Alby now supports keysend payments and this means we can now support podcast value4value payments. The [podcastindex.org](https://podcastindex.org/) has a nice web app and player to show podcast details and play the episodes. Example page: [Einundzwanzig](https://podcastindex.org/podcast/185230)
We could add "boost" buttons to allow users to send payments while listening to the episode or simple to send sats to each of the listed recipients. This should be simple [keysend payments](https://github.com/joule-labs/webln/pull/42) to the node keys that the podcastindex already shows.

Payout: 200k sats

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (100k sats) - anonymous (100k sats)

### Add tipping support for Reddit profiles

Description: Similar to the [tipping feature on Twitter or Vimeo](https://github.com/getAlby/lightning-browser-extension/blob/master/src/extension/content-script/batteries/VimeoVideo.ts) Alby should support tipping of profiles on Reddit. Alby can extract lightning address details from the user profile (e.g. [/user/derbumi](https://www.reddit.com/user/derbumi)) 

Issue: #[596](https://github.com/getAlby/lightning-browser-extension/issues/596)

Payout: 40k sats

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (40k sats).


### Add tipping support for Medium profiles and articles

Description: "[Medium](https://medium.com/) is a place to write, read, and connect". Similar to the [tipping feature on Twitter or Vimeo](https://github.com/getAlby/lightning-browser-extension/blob/master/src/extension/content-script/batteries/VimeoVideo.ts) Alby should support tipping of articles and profiles on [Medium.com](https://medium.com/). Alby can extract lightning address details from the article and author profile

Payout: 40k sats

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (40k sats).

### Add support to display amounts in fiat currencies

Description: Alby currently is hyperbitcoinized and only displays amounts in Satoshis. For the user that are not yet hyper-bitcoinized we should provide an option to convert the Satoshi amount to fiat amounts. The user should be able to configure the preferred currency and all amounts should be additionally converted to fiat.

Issue: [#597](https://github.com/getAlby/lightning-browser-extension/issues/597)

Payout: 300k sats

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (250k sats) - anonymous (50k sats)


## Linux installer for the Alby companion app

Currently worked on. PR: https://github.com/getAlby/alby-installer-linux/pull/4

Description: To connect to nodes behind Tor Alby uses a so called [native companion app](https://github.com/getAlby/alby-companion-rs). For [Windows](https://github.com/getAlby/alby-installer-windows) and for [MacOS](https://github.com/getAlby/alby-installer-macos) we have installers to copy the executable and configure the browser to use the companion app. This is missing for Linux. 
This is basically a simple app that copies some files and generates a browser specific JSON file.

Issue: ping us if you're interested in working on this.

Payout: 250k sats