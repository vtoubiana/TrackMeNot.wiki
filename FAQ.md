## Frequently Asked Questions


* [How do I install TrackMeNot?](#how-do-i-install-trackmenot)
* [How do I upgrade to the current version of version of TrackMeNot?](#how-do-i-upgrade-to-the-current-version-of-version-of-trackmenot)
* [How do I remove TrackMeNot?](#how-do-i-remove-trackmenot)
* [Can you help me understand all the different TMN Options?](#can-you-help-me-understand-all-the-different-tmn-options)
* [Can you help me understand the new TMN features in version 'X'?](#can-you-help-me-understand-the-new-tmn-features-in-version-x)
* [Can I control the rate at which TMN sends queries?](#can-i-control-the-rate-at-which-tmn-sends-queries)
* [Can I choose the search engines that TMN queries?](#can-i-choose-the-search-engines-that-tmn-queries)
* [Can I control the search terms that TMN uses?](#can-i-control-the-search-terms-that-tmn-uses)
* [Isn't it easy for search companies (or third parties) to filter out TMN queries?](#isnt-it-easy-for-search-companies-or-third-parties-to-filter-out-tmn-queries)
* [Can effectively TMN hide my identity?](#can-effectively-tmn-hide-my-identity)
* [Can TMN prevent mining and profiling of my searches?](#can-tmn-prevent-mining-and-profiling-of-my-searches)
* [Isn't it a good thing that search companies keep track of my search history?](#isnt-it-a-good-thing-that-search-companies-keep-track-of-my-search-history)
* [Why is TMN so concerned with keeping control in the hands of individual users; as opposed to other strategies which use 3rd party servers/proxies?](#why-is-tmn-so-concerned-with-keeping-control-in-the-hands-of-individual-users-as-opposed-to-other-strategies-which-use-3rd-party-serversproxies)
* [Won't software like this make it harder for the government to catch real criminals (or terrorists) who might be using the web for nefarious purposes?](#wont-software-like-this-make-it-harder-for-the-government-to-catch-real-criminals-or-terrorists-who-might-be-using-the-web-for-nefarious-purposes)
* [Will widespread deployment of TMN eventually 'clog' the search engines it queries?](#will-widespread-deployment-of-tmn-eventually-clog-the-search-engines-it-queries)
* [Does TMN ever simulate click-throughs on links that come up from "fake" searches. If not, why not? Further, couldn't a search engine just look at any searches for which a result is clicked on and know that these are the 'real' searches?](#does-tmn-ever-simulate-click-throughs-on-links-that-come-up-from-fake-searches-if-not-why-not-further-couldnt-a-search-engine-just-look-at-any-searches-for-which-a-result-is-clicked-on-and-know-that-these-are-the-real-searches)
* [What kind of guarantees can TMN make regarding its effectiveness at protecting my privacy?](#what-kind-of-guarantees-can-tmn-make-regarding-its-effectiveness-at-protecting-my-privacy)
* [If one of the search engines were to come up with a new technical mechanism that could defeat TMN, how would you even know?](#if-one-of-the-search-engines-were-to-come-up-with-a-new-technical-mechanism-that-could-defeat-tmn-how-would-you-even know)
* [How random is TMN's random timing mechanism. Isn't it likely that a search engine (using the massive amount of user data they've already collected) could distinguish 'any' random mechanism from real user search behavior?](#how-random-is-tmns-random-timing-mechanism-isnt-it-likely-that-a-search-engine-using-the-massive-amount-of-user-data-theyve-already-collected-could-distinguish-any-random-mechanism-from-real-user-search-behavior)
* [How is this different than a (Distributed) Denial of Service attack or spamware?](#how-is-this-different-than-a-distributed-denial-of-service-attack-or-spamware)
* [Does the selective click-through feature contribute to advertising "click-fraud"?](#does-the-selective-click-through-feature-contribute-to-advertising-clickfraud)
* [How have the search engine companies responded to this project?](#how-have-the-search-engine-companies-responded-to-this-project)
* [I read Bruce Schneier's review that said TrackMeNot doesn't work; is he right?](#i-read-bruce-schneiers-review-that-said-trackmenot-doesnt-work-is-he-right)
* [I would love to use TrackMeNot; why doesn't it work with browsers other than Firefox?](#i-would-love-to-use-trackmenot-why-doesnt-it-work-with-browsers-other-than-firefox)
* [I would love to use TrackMeNot; why doesn't it work for languages  besides English?](#i-would-love-to-use-trackmenot-why-doesnt-it-work-for-languages-besides-english)
* [There are several projects that claim to protect privacy in web search (e.g., Tor, Anonymizer, etc.) Which is most effective -- should I use TMN instead of these others?](#there-are-several-projects-that-claim-to-protect-privacy-in-web-search-eg-tor-anonymizer-etc-which-is-most-effective-should-i-use-tmn-instead-of-these-others)
* [Google sends me to a 'sorry' page and tells me that it suspects my machine of being infected with spyware or a virus, and even prompts me for a captcha when I try to search. Did the search engine detect](#google-sends-me-to-a-sorry-page-and-tells-me-that-it-suspects-my-machine-of-being-infected-with-spyware-or-a-virus-and-even-prompts-me-for-a-captcha-when-i-try-to-search-did-the-search-engine-detect)
* [Where does TrackMeNot get its queries from?](#where-does-trackmenot-get-its-queries-from)
* [What is the difference between stealth and tab modes?](#what-is-the-difference-between-stealth-and-tab-modes)
* [What is burst mode?](#what-is-burst-mode)
* [How does the query set 'evolve' over time?](#how-does-the-query-set-evolve-over-time)
* [How do I add a new search engine?](#how-do-i-add-a-new-search-engine)
* [what does 'keywords monitored by DHS' mean?](#what-does-keywords-monitored-by-DHS-mean)
* [What is the blacklist?](#what-is-the-blacklist)

































#### How do I install TrackMeNot?
* [Install or upgrade Firefox](https://www.mozilla.org/en-US/firefox/) if necessary - TMN runs in version 1.5 or greater.
* Click the 'Install TrackMeNot' link
* Click 'Install' in the dialog, (you may need to instruct Firefox to accept downloads from mrl.nyu.edu; then Restart Firefox.
* You should now see the TMN icon in the status bar (bottom right-hand corner of the browser window). It will indicate "Off".
* To start TMN, click 'TrackMeNot' in the Firefox 'Tools' menu. This will change TMN's status to "On". After a few seconds you will see queries start to appear in the status bar.
[Note: TMN requests are sent to search engines just like 'real' requests, and so will end up in any history kept by the site, e.g., Google's 'search-history' function]
* To disable display of queries in the status bar, view the query log, or to adjust other options, select 'TrackMeNot->Options' in the Firefox 'Tools' menu.
* To turn TMN off, locate 'TrackMeNot->Enabled' in the Firefox 'Tools' menu & uncheck it.

#### How do I upgrade to the current version of version of TrackMeNot?
* Firefox's extension manager will alert you when TrackMeNot is updated, and prompt you to install the upgrade.
* If you've disabled this function or want to do a manual upgrade, simply follow the install instructions above.

#### How do I remove TrackMeNot?
* To remove TrackMeNot from your system, click 'Tools->Extensions' in the Firefox menu and launch the extension manager.
* Select TrackMeNot from the list of installed extensions, then click the 'Uninstall' button.
* Restart Firefox to complete the uninstall.

#### Can you help me understand all the different TMN Options?
* Burst-Mode

  Rather than sending queries only at randomized intervals, TMN (in burst-mode) recognizes when the user performs a search, then sends a 'burst' of queries over the next few moments to simulate actual user behavior. As of version 0.6.x, burst-mode further mimics user behavior by selecting longer queries and permuting them to form a number of smaller "thematic" queries.

* Current Queries

  This button allows the user to view the current state of TMN's evolving query-list (see above for description).

* RSS-feeds

  TMN parses RSS feeds in two cases: a) to generate some portion of its initial query set and, b) to occasionally make substitutions in this list with new RSS data. While a default set of RSS feeds is provided (for each supported language), TMN users can edit and/or add new feeds in the options panel. To do so, change the text in the RSS text field (in the options panel), then click the 'Validate' button. To revert back to the default set of feeds, click the 'Use Defaults' button in the options panel.

* Logging Options

  TMN offers 3 modes for logging: 1) 'disabled' - no logs are written, 2) 'normal' (no options checked) - logs are kept for each session and then deleted when Firefox is closed, and 3) 'persistent' - each session is appended to the log which remains indefinately (Note: although TMN logs are not large, the user might want to occasionally clear them (via te 'Clear Log' button when using this mode).

* Show/Clear Log

  The 'Show Log' button allows the user to view a snapshot of TMN's log state (refreshing the browser window will keep this view current); The 'Clear Log' button, will (as expected) clear and re-initialize TMN's log.

* Logging Options

  TMN offers 3 modes for logging: 1) 'disabled' - no logs are written, 2) 'normal' (no options checked) - logs are kept for each session and then deleted when Firefox is closed, and 3) 'persistent' - each session is appended to the log which remains indefinitely (Note: although TMN logs are not large, the user is responsible for occasionally clearing them in this mode).

* Show Status/Queries

  These checkboxes control TMN's status bar -- if 'Show Queries' is unchecked, TMN queries are not displayed as they are sent; if 'Show Status' is unchecked, no messages are displayed in the status bar at all.

#### Can you help me understand the new TMN features in version 'X'?
Yes. Go to 'Tools->TrackMeNot->Search-Engines' and select one or more search-engines to query.

#### Can I control the rate at which TMN sends queries?
Yes. Go to 'Tools->TrackMeNot->Options' and select an average frequency.

#### Can I choose the search engines that TMN queries?
Yes. Go to 'Tools->TrackMeNot->Search-Engines' and select one or more search-engines to query.

#### Can I control the search terms that TMN uses?
Yes, but not directly. TMN currently uses RSS feeds to generate its initial set of queries. This listed can be edited, in the options panel ('Tools->Options->RSS Feeds'), by typing or pasting in the new (comma-delimited) list, then pushing the validate button.

#### Isn't it easy for search companies (or third parties) to filter out TMN queries?
The answer here is not straightforward; even with dynamically evolving query sets and burst-mode timing, there are data-mining and machine-learning techniques which may well be able to filter some TMN queries based on data patterns obtained from actual users. However, with the combination of randomized scheduling and query lengths, inclusion of changing terms from RSS feeds, and evolving query sets, we believe the difficulty for 3rd parties wishing to aggregate such data into accurate or identifying profiles is significantly increased.

#### Can effectively TMN hide my identity?
To the extent that a third-party tries to identify you through searches alone, TMN can potentially make this a lot more difficult. Much depends on the search query terms included in future versions of TMN. If third-parties are using other means to identify you, e.g. through IP addresses and information from your ISP, TMN will be of little use.

#### Can TMN prevent mining and profiling of my searches?
This is a potentially promising application of TMN, particularly with version 0.4.x's use of dynamically evolving query terms.

#### Isn't it a good thing that search companies keep track of my search history?
In a perfect world, where search companies and other third parties could be trusted, such histories would serve all of us well and promise greater functionality to both the companies and individual searchers. As long as search companies and other information collectors unilaterally develop and pursue policies that don't take seriously the interests of individuals, society, and standing political and social values, individuals will have to make a choice between convenience and privacy.

#### Why is TMN so concerned with keeping control in the hands of individual users; as opposed to other strategies which use 3rd party servers/proxies?
The larger intention of TMN is to challenge the current practice of search companies, and other third-parties, of unilaterally setting policies on the collection and use of personal information. We think users should have a say; we think search companies should listen. To level the playing field, we have sought to create a mechanism that places some degree of control back in the hands of users and, at every point in the design where this has been feasible, we have sought to do so.

#### Won't software like this make it harder for the government to catch real criminals (or terrorists) who might be using the web for nefarious purposes?
We are unaware of any instances in which the analysis of search queries has helped law enforcement or security agencies deter or prosecute criminals or terrorists. Constitutional principles, however, place limits on what the government can and cannot do in such investigations. A targeted search on a particular individual's online activities (once probable cause has been demonstrated) is unlikely to be affected. TMN may, however, make unconstitutional 'fishing expeditions' more difficult, which is consistent with the values of a free society.

#### Will widespread deployment of TMN eventually 'clog' the search engines it queries?
TMN no doubt places some additional load on search engines (though TMN requests are tiny compared with other types of web-traffic -- e.g. images, animations, music, video, etc.). How much and how serious the impact will depend on the number of users and their use patterns. Our intention (and expectation) with TMN is that its effect on search engines be minimal. Further, universal deployment of TMN is not a goal of the project. Rather, we hope to offer a level of protection to individuals who may feel threatened by the practices of search engines, and perhaps even to afford such users a small voice in the emerging debate on such practices.

#### Does TMN ever simulate click-throughs on links that come up from "fake" searches. If not, why not? Further, couldn't a search engine just look at any searches for which a result is clicked on and know that these are the 'real' searches?
TMN now selectively "clicks-through" on links available in simulated searches. The click-through algorithm is designed to minimize the possibility of clicking on revenue-generating ads to avoid impacting ad-based business practices.

#### What kind of guarantees can TMN make regarding its effectiveness at protecting my privacy?
We can make no guarantees without further evaluation measures, however, we believe that search companies may need to go to considerable trouble to separate user-generated from TMN-generated searches. Further, any such filtering efforts are likely to contain some number of 'false-positives'.

#### If one of the search engines were to come up with a new technical mechanism that could defeat TMN, how would you even know?
There have been changes to which we have been able to respond, but there may be current or future mechanisms of which we are unaware and hence not able to respond to.

#### How random is TMN's random timing mechanism. Isn't it likely that a search engine (using the massive amount of user data they've already collected) could distinguish 'any' random mechanism from real user search behavior?
With sufficient time and resources, search companies could likely detect a majority of TMN searches with some certainty. We are continuously improving TMNs timing mechanism to mimic, more closely, real usage patterns. New releases of TMN (> v05) contain a 'burst' mechanism which schedules TMN queries primarily when users are actually searching, thus avoiding 'patterns' in TMN's randomness.

#### How is this different than a (Distributed) Denial of Service attack or spamware?
In providing a way for individual users to assert their privacy rights in web-search, we believe TMN is a legitimate use of network and computing resources. Although we understand that critics may use such rhetoric to cast doubt on our efforts and intentions, we are confident that by all common understandings, TMN is neither DOSware nor spamware. Here are definitions from Wikipedia.
"a denial-of-service attack (DoS attack) is an attempt to make a computer resource unavailable to its intended users. Typically the targets are high-profile web servers, and the attack attempts to make the hosted web pages unavailable on the Internet." (Wikipedia, March 29 2007)

"Spamming is the abuse of electronic messaging systems to send unsolicited bulk messages, which are generally undesired." (Wikipedia, March 29 2007)

"Spamdexing is any of various methods to manipulate the relevancy or prominence of resources indexed by a search engine, usually in a manner inconsistent with the purpose of the indexing system." (Wikipedia, March 29 2007)

#### Does the selective click-through feature contribute to advertising "click-fraud"?
The selective click-through system is designed to minimize the probability of clicking on revenue-generating ads. Search engines currently format ad-related links in a relatively consistent manner and TMN's current ad-avoiding techniques appear to be adequate for the time being.

#### How have the search engine companies responded to this project?
They haven't.

#### I read Bruce Schneier's review that said TrackMeNot doesn't work; is he right?
No. First, his comments targetted the initial alpha release of TMN which is significantly different from the current version. Second, he misconstrues the goals of TMN.

#### I would love to use TrackMeNot; why doesn't it work with browsers other than Firefox?
Our resources are limited but we would be happy to collaborate with others who would like to develop TMN for other browsers.

#### I would love to use TrackMeNot; why doesn't it work for languages  besides English?
We have been working extensively to make TMN easily translatable into more languages. There are currently versions in Danish, German, French, Croatian, Dutch, Portuguese and Chinese. We would be happy to collaborate with anyone wishing to extend TMN to their language!

#### There are several projects that claim to protect privacy in web search (e.g., Tor, Anonymizer, etc.) Which is most effective -- should I use TMN instead of these others?
The use of TMN does not preclude the use of any of these other technologies and the highest degree of protection will likely be obtained with some combination of approaches; i.e., Tor, TMN and manual cookie-management.


#### Google sends me to a 'sorry' page and tells me that it suspects my machine of being infected with spyware or a virus, and even prompts me for a captcha when I try to search. Did the search engine detect?
This is not a response to TMN in particular. However, some search engines have begun to block (and/or request CAPTCHAs) from IP addresses that issue a high number of queries. If you experience this behavior, we recommend that you configure TrackMeNot with a lower query rate (10 queries per hour appears to work well) and enable 'burst-mode.' This not only alleviates the strain on search engines that TMN might be causing, and allows you to avoid the CAPTCHAs, but also better mimics real human activity.

#### Where does TrackMeNot get its queries from?
The queries that TrackMeNot uses are compiled from the top searches listed on Google Zeitgeist, Lycos 50, and other services. On the option page, by clicking "Show Queries" you can see the queries.

#### What is the difference between stealth and tab modes?
Stealth mode runs the queries in the background of your browser at the given rate you select. You will not see these queries being made unless you click the "Show logs" which will display the background queries.

#### What is burst mode?
Burst mode sends out searches while you are actively searching yourself. This mode helps to further reduce the patterns that form when TMN is working so that search engines do not pick up on TMNs standard query timing.

#### How does the query set 'evolve' over time?

MN's static word list has been replaced with a dynamic query mechanism which 'evolves' each client (uniquely) over time, parsing the results of its searches for 'logical' future query terms with which to replace those already used.

#### How do I add a new search engine?
* To add a search engine, go to the website of the search engine you want add.
* Then search "TrackMeNot" in the search box.
* When the search is loaded, copy the link that in your browser.
* Then go back to the TrackMeNot option's page find the "Search Engines" section.
* Click the "+" icon
* And, paste in the URL you have copied from your preferred search engine and TMN will validate it.

#### What does 'keywords monitored by DHS' mean?
The Department of Homeland Security provided a list of keywords and phrases that they follow as potential signs of terrorist or other threats against the U.S.

#### What is the blacklist?

The blacklist is a list of words that a user can choose or choose not to leave out of the queries that TMN uses.

* To add to the blacklist, simply add a comma separating every word you want to add to the list.
