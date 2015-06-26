The following diagram shows the W3C PROVenance Working Group's [Technical Reports](http://www.w3.org/TR/prov-overview/), how they link into the prov namespace, and how the prov namespace composes the six OWL definitions provided for each Technical Report. Clicking the image will get you to a [PDF version](https://raw.github.com/timrdf/prov-wg/master/namespace/doc/prov-ns.pdf). The diagram is available in several formats at [prov-ns.{graffle, pdf, png}](https://github.com/timrdf/prov-wg/tree/master/namespace/doc).

<a href="https://raw.github.com/timrdf/prov-wg/master/namespace/doc/prov-ns.pdf">
<img src="https://raw.github.com/timrdf/prov-wg/master/namespace/doc/prov-ns.png" 
     alt="diagram of W3C PROV-WG Technical Reports and links into the namespace"
     width="900"/>
</a>

### Background material

* We used [Solution 2.2](https://www.w3.org/2011/prov/wiki/ProvNamespaceManagement#Solution_2.2_Use_owl:import_and_return_full_merge_of_PROV-O_and_all_Notes) to organize the PROV namespace. These were the running notes while we were implementing it.
* The [PROV FAQ](https://www.w3.org/2001/sw/wiki/PROV-FAQ#The_PROV_URIs) outlines the six ontologies that are aggregated for the prov namespace. This description was a response to a public review comment during the final stages of the working group.
* [prov-ns.sh](https://dvcs.w3.org/hg/prov/file/tip/namespace/bin/prov-ns.sh) was used to combine the separate OWL files; it's now at [prov-ns.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh). See revised notes about the process at [[Post WG PROV namespace update process]].
