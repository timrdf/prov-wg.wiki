[Steps taken for REC](http://www.w3.org/2011/prov/wiki/PIL_OWL_Ontology#Steps_taken_for_REC) outlines the steps used to publish the PROV TR/OWL during the WG, which was able to use the [W3C mercurial repo](https://dvcs.w3.org/hg/prov).

After the WG disbanded, the repository was frozen. This requires an analogous workflow to make any updates to the PROV namespace documents. This page describes that newer process, developed after the WG and without access to their repository.

#### Establishing the authoritative baseline

We need to make sure that any changes that we propose are minimal. This is easiest to verify by diff'ing the current representations served by W3C to those that we propose to replace them.

#### How the aggregate OWL file is generated

[namespace/prov.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov.owl) is the "header" of what will become the full namespace concatenation. Compare it to what comes back from `curl -H "Accept: application/rdf+xml" -L http://www.w3.org/ns/prov`.
* To generate the `rdf+xml` representation, [prov-ns.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L36) invokes [prov-ns.xsl](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.xsl#L48) to insert each component ontology at the end of the `rdf:RDF` element in [namespace/prov.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov.owl#L36).
    * Note that the URLs that `prov-ns.xsl` uses to access the 6 namespace components are set in the [<xsl:variable name="namespace"](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.xsl#L12); those URLs MUST stay in sync with those provided to the [materialize_import](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L63) bash function so that the `rdf+xml` representation aligns with the `text/turtle` representation. The URLs between `prov-ns.xsl` and `prov-ns.sh` differ in their extension (`.owl` vs. `.ttl`).
    * For the 20130430 version, the components were pulled from `https://dvcs.w3.org/hg/prov/raw-file/tip/namespace/{prov-aq.ttl, prov-dictionary.ttl}`, which were staged there from their respective development areas https://dvcs.w3.org/hg/prov/file/tip/paq, https://dvcs.w3.org/hg/prov/file/tip/dictionary, etc. It does not seem worthwhile to update at those source locations and propagate the changes into the `namespace/` directory, so we'll just updating starting at `namespace/`. We could also hard link the correspondence so that changes to those in `namespace/` are also reflected in their original locations.
* To generate the `text/turtle` representation, [prov-ns.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L47) also uses [namespace/prov.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov.owl) to create the `text/turtle` representation, and then [inserts the 6 components](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L63).

#### Verifying and communicating the minimal change(s)

[namespace/bin/test-w3org.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/test-w3org.sh) was used during 20130430.