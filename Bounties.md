# Active Bounties 🛠 💰
Alby is offering bounties for the challenges listed below. We have bounties for coding and non-coding related topics.
Relevant contributions will be reviewed and accepted by active contributors. 

If you want to:
* start working on a bounty 
* ask about the status of a bounty
* propose a new bounty
* or if you need help

please reach out to hello@getalby.com or join our [Community Slack Channel](https://bitcoindesign.slack.com/archives/C02591ADXM2) and let us know.

Before tackling technically more complex bounties please have a look at [our contribution guidelines](https://github.com/getAlby/lightning-browser-extension#-contributing) and make sure to talk to us first so we can support you.\
Think about creating a concept first. A concept can help to align before any development is done and _time wasted_.

### Currently active bounties
* [Create a Bitcoin Lightning monetization plugin for peer-tube](#create-a-lightning-monetization-plugin-for-peer-tube)
* [Support keysend payments for tipping options](#support-keysend-payments-for-tipping-options)
* [Linux installer for the Alby companion app](#linux-installer-for-the-alby-companion-app)
* [Add tipping support on Mastodon instances](#add-tipping-support-for-mastodon-instances)
* [Add support to parse lndconnect strings](#add-support-to-parse-lndconnect-strings)
* [Guides and Video guides](#guides-and-video-guides)


## Create a Bitcoin Lightning monetization plugin for peer-tube

Description: PeerTube is a free and open-source, decentralized, federated video platform. For example [BitcoinTV](https://bitcointv.com/) uses peer-tube to provide their great service. Alby already supports tipping to Lightning Addresses on Twitter, YouTube and BitcoinTV. But a native integration of Lightning payments into peer-tube instances would allow much more functionalities for visitors and creators. You can think of a Wordpress widget for accepting Lightning payments but for video platforms running on peer-tube.

Payout: 350k sat

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (250k sat) - anonymous (100k sat)


## Add value4value payments to [podcastindex.org](https://podcastindex.org/)

Description: Alby now supports keysend payments and this means we can now support podcast value4value payments. The [podcastindex.org](https://podcastindex.org/) has a nice web app and player to show podcast details and play the episodes. Example page: [Einundzwanzig](https://podcastindex.org/podcast/185230)
We could add "boost" buttons to allow users to send payments while listening to the episode or simple to send sats to each of the listed recipients. This should be simple [keysend payments](https://github.com/joule-labs/webln/pull/42) to the node keys that the podcastindex already shows.

Payout: 200k sat

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (100k sat) - anonymous (100k sat)

## Support keysend payments for tipping options

Description: Alby allows users to tip creators on various platforms like YouTube, Twitter, BitcoinTV, GitHub, etc. Currently this works by sending sats to a lightning address (LNURL). (see [this example](https://twitter.com/Bumi/status/1514292056591675395))
Additionally to LNURL we should also support keysend payments. Keysend payments are already supported in Alby so the tipping only has to be adjusted to use the node pubkey additionally to a lightning address/lnurl string. 

Issue: [#792](https://github.com/getAlby/lightning-browser-extension/issues/792) 

Payout: 250k sat

**Bounty patrons**: anonymous

## Linux installer for the Alby companion app

Description: To connect to nodes behind Tor Alby uses a so called [native companion app](https://github.com/getAlby/alby-companion-rs). For [Windows](https://github.com/getAlby/alby-installer-windows) and for [MacOS](https://github.com/getAlby/alby-installer-macos) we have installers to copy the executable and configure the browser to use the companion app. This is missing for Linux. 
This is basically a simple app that copies some files and generates a browser specific JSON file.

Issue: ping us if you're interested in working on this.

Payout: 250k sat

**Bounty patrons**: anonymous

## Add tipping support for Mastodon instances

Description: Mastodon is a free and open sources, federated microblogging service similar to Twitter. There are active Bitcoin related instances, for example: [bitcoinhackers.org](https://bitcoinhackers.org/)
Similar to the [tipping feature on Twitter and Vimeo](https://github.com/getAlby/lightning-browser-extension/blob/master/src/extension/content-script/batteries/VimeoVideo.ts) Alby should support tipping of profiles on Mastodon instances. 

Issue: #[476](https://github.com/getAlby/lightning-browser-extension/issues/476)

Payout: 40k sat

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (40k sat).


## Add support to parse lndconnect strings

Description: [lndconnect](https://github.com/LN-Zap/lndconnect) describes a URL that contains all need information to connect to an lnd node. 
Alby should support loading the LND connection details from a lndconnect string. This makes adding LND connections from nodes like umbrel or raspiblitz easier. 

Issue: #[261](https://github.com/getAlby/lightning-browser-extension/issues/261) 

Payout: 25k sat

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (25k sat).


## Guides and video guides

Description: Our goal should be to make it as easy as possible for new users to get onboarded and learn how to setup and use Alby. For this Alby needs better user guides. 
This bounty is for any guide contributions of any form. This can be for example written or as a video.
Here are a few ideas: How to connect Alby to your LND node? How to use your BlueWallet lightning account with Alby? What are website budgets and how to use it?

Payout: 40k sat 

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (160k sat).


# Contribute to Alby's bounty program

**If you want to support Alby's bounty program, please [donate here](https://getalby.com/bounties).**

We would appreciate your contribution a lot! 🙏

# Past, claimed bounties

* [Add tipping support for Reddit profiles](#add-tipping-support-for-reddit-profiles)
* [Add tipping support for Medium.com](#add-tipping-support-for-medium-profiles-and-articles)
* [Add support to display amounts in fiat currencies](#add-support-to-display-amounts-in-fiat-currencies)

### Add tipping support for Reddit profiles

Description: Similar to the [tipping feature on Twitter or Vimeo](https://github.com/getAlby/lightning-browser-extension/blob/master/src/extension/content-script/batteries/VimeoVideo.ts) Alby should support tipping of profiles on Reddit. Alby can extract lightning address details from the user profile (e.g. [/user/derbumi](https://www.reddit.com/user/derbumi)) 

Issue: #[596](https://github.com/getAlby/lightning-browser-extension/issues/596)

Payout: 40k sat

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (40k sat).


### Add tipping support for Medium profiles and articles

Description: "[Medium](https://medium.com/) is a place to write, read, and connect". Similar to the [tipping feature on Twitter or Vimeo](https://github.com/getAlby/lightning-browser-extension/blob/master/src/extension/content-script/batteries/VimeoVideo.ts) Alby should support tipping of articles and profiles on [Medium.com](https://medium.com/). Alby can extract lightning address details from the article and author profile

Payout: 40k sat


**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (40k sat).

### Add support to display amounts in fiat currencies

Description: Alby currently is hyperbitcoinized and only displays amounts in Satoshis. For the user that are not yet hyper-bitcoinized we should provide an option to convert the Satoshi amount to fiat amounts. The user should be able to configure the preferred currency and all amounts should be additionally converted to fiat.

Issue: [#597](https://github.com/getAlby/lightning-browser-extension/issues/597)

Payout: 300k sat

**Bounty patrons**: [Einundzwanzig Community](https://einundzwanzig.space/) (250k sat) - anonymous (50k sat)
