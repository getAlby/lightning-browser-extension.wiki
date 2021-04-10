
## Epics

The current state of the extension is experimental and under heavy development. 
We focus on the basic payment functionality and basic UI with the goal to show the amazing possibilities that the Lightning network offers for the web. 


### Welcome/Onboarding process
The onboarding process allows new users to connect (or later create) a lightning wallet. The user is guided through all necessary configurations to use the extension and usage explanations.

issue: https://github.com/bumi/lightning-browser-extension/issues/3
figma screens: https://www.figma.com/file/xEPJFGFdc3HD0JS1ax2IpH/Lightning-Browser-Extension

### Extension Popup
issue: https://github.com/bumi/lightning-browser-extension/issues/1

### Enable Prompt
issue: https://github.com/bumi/lightning-browser-extension/issues/5

### Payment Prompt
issue: https://github.com/bumi/lightning-browser-extension/issues/4

### Options Page
* Manage configured lightning accounts (add/remove/choose accounts)
* General options
* Allowances

### Allowances
* Allowance page showing all the configured allowance budget and their current status
* Details for each website (transaction history, current budget usage, etc.)
Figma: https://www.figma.com/file/xEPJFGFdc3HD0JS1ax2IpH/Lightning-Browser-Extension?node-id=1%3A22152


## UX/UI

Thanks to [@johnsBeharry](https://github.com/johnsBeharry) and the [bitcoin.design](https://bitcoin.design/) community we got some great UX/UI input and kickstart.

These ideas and documents have been created during the [Fulmo Lightning Hacksprint in March 2021](https://wiki.fulmo.org/wiki/Lightning_HackSprint_March_2021):

* https://www.figma.com/file/xEPJFGFdc3HD0JS1ax2IpH/Lightning-Browser-Extension?node-id=1%3A22152
* https://miro.com/app/board/o9J_lNcZtrY=/


## Coding Conventions

* We are following the [BEM](http://getbem.com/) methodology in the CSS to create UI components.