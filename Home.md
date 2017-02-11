## SoFee - [So]cialMedia [Fee]d

SocialMedia Feed:[sofee][] is an attempt to get control over your feed
instead of leaving it upto default algorithms being used by native
platforms. For start we are listing the feeds chronologically based on
time they are shared. Eventually we will try to get some templates
using [gensim][] and [scikit][] to arrange feeds based around their
textual content(of the links being shared in the feed).

[sofee]: https://sofee.muse-amuse.in/ "SoFee"
[gensim]: https://github.com/RaRe-Technologies/gensim "Gensim"
[scikit]: http://scikit-learn.org/ "Scikit Learn"

We would also convert this feed into personal archive+referral system
where links are saved to prevent [link-rot][] which is reported to be
around [5%][] every year! 

[link-rot]: https://en.wikipedia.org/wiki/Link_rot "Link rot"
[5%]: http://idlewords.com/talks/web_design_first_100_years.htm "5% link rot per year"

## Future Release Features

* Store the link content in [warc][] format
* Making archived lines accessible, in lines of [wayback][].
* Extract content of link and adding them to Atom Feed.
* View to compare default platform(twitter, fb etc) feed and this feed.
* Topic Modelling and Clustering based on the contents of link.
  + Provide different feeds of clusters.
  + Experiment with Dataset, using [newsgroup][], possibly create dataset manually. 
* Indexing archived content and making it search-able.

[warc]: http://www.digitalpreservation.gov/formats/fdd/fdd000236.shtml "WARC, Web ARChive file format"
[wayback]: https://archive.org/web/ "WayBack Machine"
[newsgroup]: https://archive.ics.uci.edu/ml/datasets/Twenty+Newsgroups "20 Newsgroup Dataset"
