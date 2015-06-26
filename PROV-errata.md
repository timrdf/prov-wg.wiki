The official errata document is at http://www.w3.org/2011/prov/errata.html

Our copy is at [prov-wg/errata.html](https://github.com/timrdf/prov-wg/blob/master/errata.html), which we send to Ivan to publish to the official location.

If enough errata justify it then, at some point, a short lived WG may be created to issue a revised version of the Recs, but that is of course not at this moment.

How to change http://www.w3.org/2011/prov/errata.html:

* `git clone git@github.com:timrdf/prov-wg.git`
* `cd prov-wg`
* Edit [errata.html](https://github.com/timrdf/prov-wg/blob/master/errata.html) (e.g. [like this](https://github.com/timrdf/prov-wg/commit/52683ab01c1900efc0053405f08986c46e531bf1))
* `git add errata.html`
* `git commit -m 'erratum entry addressing #2'` (where `#2` is the issue number in [here](https://github.com/timrdf/prov-wg/issues))