# Frequently Asked Questions

### Do you oppose all advertising or only advertising you believe is abusive (e.g., tracking)?

We do not oppose online advertising categorically. We are bringing to light a system that has taken over the web, whereby ads are just the tip of the iceberg and serve as a delivery system for the massive back-end surveillance architecture that tracks us from site to site. To reiterate, it is not advertising we are protesting, but advertising insofar as it represents a dominant means of tracking.

###  What must advertisers do to win the trust of Internet users?
There are various ways the status quo could be improved without damaging the Web ecosystem, e.g.: contextual advertising, genuine adoption of a meaningful Do Not Track standard (i.e. not merely Do Not Target), and client-side ad profiling (see Adnostic: http://crypto.stanford.edu/adnostic/). 

### What made you choose data obfuscation as the strategy here?

We believe obfuscation is an important form of resistance to data tyranny. It can frustrate surveillance, help users to express their discontent, and act as a communal, rather than merely individual, practice.  (For further discussion, see References [coming soon])

### This is interesting, do you know of other similar obfuscation initiatives along these lines?
There are many such instance, both in digital media and beyond. Please see this [paper](http://firstmonday.org/article/view/3493/2955]) for some examples.

### Are you also tracking my clicks on your own servers?
No, we do not collect any information on users whatsoever.

### Who can tell that I’m using AdNauseam?

Various parties may be able to detect AdNauseam, including websites (with ads) that you visit, advertisers, and and ad-networks (there may be additional parties behind the scenes of which we are not aware.) If they detect enough users, we hope they will get the message. AdNauseam and systems like it allow users to communicate their dissatisfaction directly, unmediated by vested interests who might claim to speak on our behalf.

### Does AdNauseam's automatic ad clicking create billable events for advertisers?

It depends on the advertising business model and the degree of effort they are willing to filter Some might, others would not. 

### How does what the AdNauseam's clicking differ from 'click-fraud'?

We understand what click-fraud is and do not believe we are engaging in it (nor do the lawyers we have consulted). Turning the tables, we would like to hear why someone holds that AdNauseam _does_ commit click fraud. Would they say the same of anyone who clicks on an ad in which they are not really interested?

Click-Fraud:  "The practice of repeatedly clicking on an advertisement hosted on a website with the intention of generating revenue for the host site or draining revenue from the advertiser." (from http://clickfraud.org)


### How does AdNauseam click on ads? 

AdNauseam loads detected ads in a sandboxed, invisible tab of the browser (via the [page-worker API](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/page-worker) in FireFox). By default, the outgoing request is stripped of all cookies and the 'referer' header is removed (these defaults can be adjusted in the 'Settings' menu). Though the returned page is loaded, it is restricted in a number of ways: popups, scripts (including JavaScript), Flash and other plugins are all disallowed, and all incoming cookies are ignored. The page does not show up in history or otherwise affect the browsing session.

### What is the "end goal" of AdNauseam? Confusing data so it becomes useless for advertisers and force them to react?

Yes, a primary goal is to protecting user from privacy violations and other harms that might follow directly or indirectly from tracking to which they have not consented. Another goal is to provide a means for users to let advertisers know that they don’t think such a system is ok. So yes, we would love to advertisers to respond with constructive alternatives which respect the values and preferences of users, but we are not holding our breath -- it may be that very different ways of supporting online content will need to be developed. Thus the real end goal of AdNauseam is to make software like AdNauseam unnecessary.

### Is there a business model behind AdNauseam? Do you consider yourself as a business, like Eyeo, or is it something used to make a political statement about the state of web advertising?

There is no business model behind AdNauseam. It is simply an attempt by concerned individuals to address abuses against users by powerful corporate entities. The software is and will remain free and open-source and will never surreptitiously collect data on users.

### Are you concerned that ad-blocking technology is part of the reason companies like Facebook are so keen to deploy "native advertising" -- ads that masquerade as editorial content?

We can't answer for Facebook's decisions to insert advertising material inadvertently into other content, Media companies have utilized this approach before and will likely continue to attempt to confuse individuals into paying attention with new techniques, once resistance has developed to entrenched methods. In print media, some governments have found the practice sufficiently unethical to require publishers clearly to distinguish advertising from editorial content.



