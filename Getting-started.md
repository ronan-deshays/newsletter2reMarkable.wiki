Welcome to the newsletter2reMarkable wiki! This repo contains Power Automate Desktop (PAD) code, which automates the process (a.k.a flow in PAD) of sending articles contained in a newsletter to a reMarkable tablet. This wiki page contains all information to get started with PAD and this flow.

# 1. Requirements

## :bulb: Legend
- [x] Mandatory
- [ ] Optionnal : see Alternatives section below to learn what it implies

## Hardware

- [x] [reMarkable tablet](https://remarkable.com/)
- [x] Microsoft Windows 10 (or higher) compatible computer

## Account

- [x] [reMarkable account](https://my.remarkable.com/) with [connect plan](https://my.remarkable.com/subscriptions) (or any equivalent plan which includes *read on remarkable* service)
- [x] Microsoft account (personnal, school or entreprise)
- [ ] Office 365 Subscription
- [ ] LeMonde Abonnés (paid subscription)

## Desktop app

- [x] Microsoft Power Automate Desktop (free / basic version, noted PAD in this doc) : [Microsoft Store](https://www.microsoft.com/p/power-automate/9nftch6j7fhv) [Standalone installer](https://www.microsoft.com/store/productId/9NFTCH6J7FHV)
- [x] Web browser compatible with all addons below. :warning: UWP Mozilla Firefox not working
- [ ] Outlook 2019 (or 365 or higher) Desktop app, 
 
## Web browser addon

- [x] Power Automate (automatically installed on Edge when PAD is installed) : [Mozilla Firefox](https://addons.mozilla.org/firefox/addon/power-automate-desktop/), [Microsoft Edge]
- [x] Read on reMarkable : [Firefox](https://addons.mozilla.org/firefox/addon/unofficial-remarkable) 1. 2.,  [Edge and Chrome](https://chrome.google.com/webstore/detail/read-on-remarkable/bfhkfdnddlhfippjbflipboognpdpoeh) 3.

1. :warning: Unofficial version, source code available on [GitHub](https://github.com/jelleschutter/remarkable-firefox)
2. :warning: Firefox from Microsoft Store is **not** detected by PAD, including when addon is installed. Use instead [legacy Firefox installer](https://www.mozilla.org/firefox/new/)
3. 💡 This Chrome plugin is compatible with the chromium version of Edge

# 2. How to use

*Please make sure to satisfy all mandatory requirements before following the steps below.*

1. Create a new PAD project
2. A Main (empty) flow is automatically created, create following subflows (one subflow for each .txt file in flow_and_subflow folder, except Main.txt) :
    - article_url2reMarkable
    - html_url2articles_url
    - LeMonde
3. Copy-paste text contained in each .txt file, in flow or subflow which has the same name, see [this video](https://youtu.be/M-VEP2eAih0?t=443) or [this article](https://mspowerautomate.com/how-to-share-your-desktop-flows-microsoft-power-automate-desktop/#copypasteactions) for further explanations
4. Replace "*_here" parameter's values with the ones suitable with your credentials for the differents account mentionned upper

🎥 A successful full run of the flow is given as an example on this [Youtube video](https://youtu.be/LXJ97C3QhLk).

# Alternatives

## Without Outlook and Office 365

PAD contains IMAP blocs, replace Outlook blocs with IMAP blocs and connect them to your mail service.

## Without LeMonde Abonnés

You will get only partial access to articles, but the flow will still work.