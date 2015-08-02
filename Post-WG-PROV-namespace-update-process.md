[Steps taken for REC](http://www.w3.org/2011/prov/wiki/PIL_OWL_Ontology#Steps_taken_for_REC) outlines the steps used to publish the PROV TR/OWL during the WG, which was able to use the [W3C mercurial repo](https://dvcs.w3.org/hg/prov).

After the WG disbanded, the repository was frozen. An analogous workflow was needed to make any updates to the PROV namespace documents. This page describes that newer process, developed after the WG and without access to their repository.

#### Establishing the authoritative baseline

We need to make sure that any changes that we propose are minimal. This is easiest to verify by diff'ing the current representations served by W3C to those that we propose to replace them.

#### How the aggregate OWL file is generated

[namespace/prov.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov.owl) is the "header" of what can become a full namespace concatenation. To gain confidence in this file being the starting point, compare it to the top of what comes back from `curl -H "Accept: application/rdf+xml" -L http://www.w3.org/ns/prov`.
* To generate the `rdf+xml` representation, [prov-ns.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L36) invokes [prov-ns.xsl](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.xsl#L48) to insert each component ontology at the end of the `rdf:RDF` element that already exists in [namespace/prov.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov.owl#L36).
    * Note that the URLs `prov-ns.xsl` uses to access the 6 namespace components are set in the [<xsl:variable name="namespace"](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.xsl#L12); those URLs are accessed again later by `prov-ns.sh` to generate the `text/turtle` representation (by finding them with the [representation_for](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L36) bash function and providing them to the [materialize_import](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L51) bash function).
    * For the **20130430** version, the [components were pulled](https://github.com/timrdf/prov-wg/blob/841d6fbe4a88c35c911d4d0f46cd4a894ba2a006/namespace/bin/prov-ns.xsl#L14) from `https://dvcs.w3.org/hg/prov/raw-file/tip/namespace/{prov-aq.ttl, prov-dictionary.ttl}`, which were staged there from their respective development areas https://dvcs.w3.org/hg/prov/file/tip/paq, https://dvcs.w3.org/hg/prov/file/tip/dictionary, etc. Because the upstream locations are no longer being developed, it does not seem worthwhile to update at those source locations and propagate the changes into the `namespace/` directory, so we have hard linked the corresponding files within our local working copies so that changes to the components within `namespace/` are also reflected in their original upstream locations.
* To generate the `text/turtle` representation, [prov-ns.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L47) Turtle-ifies [namespace/prov.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov.owl), and then [inserts the 6 Turtle-represented components](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/prov-ns.sh#L63).
* `bin/prov-ns.sh prov-20130312 prov-20130430`
* `bin/prov-ns.sh prov-20130430 prov-20150701`

#### Which serialization for component X is more authoritative?

Because we want to support content negotiation, we need to maintain parallel serializations of the same RDF/OWL model. When we need to make changes, it is important to know which serialization is more authoritative (and thus should be changed). The less authoritative serialization is simply cast via an automated tool (rapper).

This list shows the prior derivations, and can be used to indicate which serialization to modify and which to re-serialize to.

* [prov-o.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-o.ttl) is derived from [prov-o.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-o.owl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-o.ttl.prov)).
    * [prov-o-inverses.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-o-inverses.owl) is derived from [prov-o-inverses.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-o-inverses.ttl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-o-inverses.owl.prov)).
* [prov-aq.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-aq.owl) is derived from [prov-aq.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-aq.ttl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-aq.owl.prov)).
* [prov-dc.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc.owl) is derived from [prov-dc.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc.ttl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc.owl.prov))
    * [prov-dc-refinements.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-directmappings.owl) is derived from [prov-dc-directmappings.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-refinements.ttl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-refinements.owl.prov))
    * [prov-dc-directmappings.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-directmappings.owl) is derived from [prov-dc-directmappings.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-directmappings.ttl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-directmappings.owl.prov))
* [prov-dictionary.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dictionary.ttl) is derived from [prov-dictionary.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dictionary.owl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dictionary.ttl.prov))
* [prov-links.owl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-directmappings.owl) is derived from [prov-links.ttl](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-dc-refinements.ttl) ([as per](https://github.com/timrdf/prov-wg/blob/master/namespace/prov-links.owl.prov))

#### Verifying and communicating the minimal change(s)

[namespace/bin/test-w3org.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/test-w3org.sh) was used during 20130430 to make sure that the files we asked W3C to publish actually got published. It content-negotiates against URIs within http://www.w3.org/ns/ and caches them locally at [namespace/w3c.org](https://github.com/timrdf/prov-wg/tree/master/namespace/w3c.org). The files within [namespace/w3c.org](https://github.com/timrdf/prov-wg/tree/master/namespace/w3c.org) are `diff`'d against those in [namespace](https://github.com/timrdf/prov-wg/tree/master/namespace), which are the files that we point W3C to. 

##### Jun 2015

The Jun 2015 run of [test-w3org.sh](https://github.com/timrdf/prov-wg/blob/master/namespace/bin/test-w3org.sh) as some less-than-desirable results as shown below.

```
bash-3.2$ cd namespace; bin/test-w3org.sh 
pass: text/turtle          from http://www.w3.org/ns/prov matches releases/prov-20130430/prov.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov matches releases/prov-20130430/prov.owl
pass: application/xml      from http://www.w3.org/ns/prov matches prov.xsd

FAIL: text/turtle          from http://www.w3.org/ns/prov-o does not match prov-o.ttl (diff prov-o.ttl test/prov-o.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-o does not match prov-o.owl (diff prov-o.owl test/prov-o.rdf)

pass: text/turtle          from http://www.w3.org/ns/prov-o-inverses matches prov-o-inverses.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-o-inverses matches prov-o-inverses.owl

FAIL: text/turtle          from http://www.w3.org/ns/prov-links does not match prov-links.ttl (diff prov-links.ttl test/prov-links.ttl)
pass: application/rdf+xml  from http://www.w3.org/ns/prov-links matches prov-links.owl
pass: application/xml      from http://www.w3.org/ns/prov-links matches prov-links.xsd

diff: ../provenance/prov-o.ttl: No such file or directory
pass: text/turtle          from http://www.w3.org/2011/prov/provenance/prov-o matches ../provenance/prov-o.ttl
diff: ../provenance/prov-o.rdf: No such file or directory
pass: application/rdf+xml  from http://www.w3.org/2011/prov/provenance/prov-o matches ../provenance/prov-o.rdf
```

##### 28 Jul 2015

As of 28 Jul 2015, the changes to the PROV-DC components still need to be published at W3C:

```
bash-3.2$ bin/test-w3org.sh 
pass: text/html            from http://www.w3.org/2011/prov/errata matches ../errata.html

pass: text/turtle          from http://www.w3.org/ns/prov matches releases/prov-20130430/prov.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov matches releases/prov-20130430/prov.owl
pass: application/xml      from http://www.w3.org/ns/prov matches prov.xsd

pass: text/turtle          from http://www.w3.org/ns/prov-o matches prov-o.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-o matches prov-o.owl

pass: text/turtle          from http://www.w3.org/ns/prov-o-inverses matches prov-o-inverses.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-o-inverses matches prov-o-inverses.owl

pass: text/turtle          from http://www.w3.org/ns/prov-aq matches prov-aq.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-aq matches prov-aq.owl

pass: text/turtle          from http://www.w3.org/ns/prov-dictionary matches prov-dictionary.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-dictionary matches prov-dictionary.owl

pass: text/turtle          from http://www.w3.org/ns/prov-links matches prov-links.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-links matches prov-links.owl
pass: application/xml      from http://www.w3.org/ns/prov-links matches prov-links.xsd

FAIL: text/turtle          from http://www.w3.org/ns/prov-dc does not match prov-dc.ttl (diff prov-dc.ttl w3c.org/prov-dc.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-dc does not match prov-dc.owl (diff prov-dc.owl w3c.org/prov-dc.rdf)

FAIL: text/turtle          from http://www.w3.org/ns/prov-dc-refinements does not match prov-dc-refinements.ttl (diff prov-dc-refinements.ttl w3c.org/prov-dc-refinements.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-dc-refinements does not match prov-dc-refinements.owl (diff prov-dc-refinements.owl w3c.org/prov-dc-refinements.rdf)

FAIL: text/turtle          from http://www.w3.org/ns/prov-dc-directmappings does not match prov-dc-directmappings.ttl (diff prov-dc-directmappings.ttl w3c.org/prov-dc-directmappings.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-dc-directmappings does not match prov-dc-directmappings.owl (diff prov-dc-directmappings.owl w3c.org/prov-dc-directmappings.rdf)

pass: text/turtle          from http://www.w3.org/2011/prov/provenance/prov-o matches ../provenance/prov-o.ttl
pass: application/rdf+xml  from http://www.w3.org/2011/prov/provenance/prov-o matches ../provenance/prov-o.rdf
```

#### 31 July 2015

```
bash-3.2$ bin/test-w3org.sh 
pass: text/html            from http://www.w3.org/2011/prov/errata matches ../errata.html

pass: text/turtle          from http://www.w3.org/ns/prov matches releases/prov-20130430/prov.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov matches releases/prov-20130430/prov.owl
pass: application/xml      from http://www.w3.org/ns/prov matches prov.xsd

pass: text/turtle          from http://www.w3.org/ns/prov-o matches prov-o.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-o matches prov-o.owl

pass: text/turtle          from http://www.w3.org/ns/prov-o-inverses matches prov-o-inverses.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-o-inverses matches prov-o-inverses.owl

FAIL: text/turtle          from http://www.w3.org/ns/prov-aq does not match prov-aq.ttl (diff prov-aq.ttl w3c.org/prov-aq.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-aq does not match prov-aq.owl (diff prov-aq.owl w3c.org/prov-aq.rdf)

pass: text/turtle          from http://www.w3.org/ns/prov-dictionary matches prov-dictionary.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-dictionary matches prov-dictionary.owl

pass: text/turtle          from http://www.w3.org/ns/prov-links matches prov-links.ttl
pass: application/rdf+xml  from http://www.w3.org/ns/prov-links matches prov-links.owl
pass: application/xml      from http://www.w3.org/ns/prov-links matches prov-links.xsd

FAIL: text/turtle          from http://www.w3.org/ns/prov-dc does not match prov-dc.ttl (diff prov-dc.ttl w3c.org/prov-dc.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-dc does not match prov-dc.owl (diff prov-dc.owl w3c.org/prov-dc.rdf)

FAIL: text/turtle          from http://www.w3.org/ns/prov-dc-refinements does not match prov-dc-refinements.ttl (diff prov-dc-refinements.ttl w3c.org/prov-dc-refinements.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-dc-refinements does not match prov-dc-refinements.owl (diff prov-dc-refinements.owl w3c.org/prov-dc-refinements.rdf)

FAIL: text/turtle          from http://www.w3.org/ns/prov-dc-directmappings does not match prov-dc-directmappings.ttl (diff prov-dc-directmappings.ttl w3c.org/prov-dc-directmappings.ttl)
FAIL: application/rdf+xml  from http://www.w3.org/ns/prov-dc-directmappings does not match prov-dc-directmappings.owl (diff prov-dc-directmappings.owl w3c.org/prov-dc-directmappings.rdf)

pass: text/turtle          from http://www.w3.org/2011/prov/provenance/prov-o matches ../provenance/prov-o.ttl
pass: application/rdf+xml  from http://www.w3.org/2011/prov/provenance/prov-o matches ../provenance/prov-o.rdf
```

### Publish update requests

We ask W3C to publish updates to the Errata and the OWL definitions by emailing Ivan and cc'ing [public-prov-comments@w3.org](https://lists.w3.org/Archives/Public/public-prov-comments).

* 2015 Aug 01, [Publish update request for http://www.w3.org/ns/prov-aq](https://lists.w3.org/Archives/Public/public-prov-comments/2015Aug/0002) for [#8](https://github.com/timrdf/prov-wg/issues/8)
* 2015 Jul 31, [Publish update request for http://www.w3.org/ns/prov-dc[refinements, directmappings]](https://lists.w3.org/Archives/Public/public-prov-comments/2015Jul/0012) for [#15](https://github.com/timrdf/prov-wg/issues/15), [#17](https://github.com/timrdf/prov-wg/issues/17)
* 2015 Jul 01, [New PROV Errata entry](https://lists.w3.org/Archives/Public/public-prov-comments/2015Jul/0002.html) for [#4](https://github.com/timrdf/prov-wg/issues/4).
* 2015 Jun 30, [Publish update request for http://www.w3.org/ns/prov-o-inverses](https://lists.w3.org/Archives/Public/public-prov-comments/2015Jun/0015.html) for [#14](https://github.com/timrdf/prov-wg/issues/14), [#16](https://github.com/timrdf/prov-wg/issues/16).
* 2015 Jun 30, [Publish update request for http://www.w3.org/ns/prov-aq.ttl](https://lists.w3.org/Archives/Public/public-prov-comments/2015Jun/0014.html) for [#9](https://github.com/timrdf/prov-wg/issues/9).
* 2015 Jun 29, [Publish update request for http://www.w3.org/ns/prov-links](https://lists.w3.org/Archives/Public/public-prov-comments/2015Jun/0011.html) for [#11](https://github.com/timrdf/prov-wg/issues/11).