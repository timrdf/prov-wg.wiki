### What is first

* http://lists.w3.org lists all of W3C's email lists

### What we will cover

This page describes how we analyzed the messages on http://lists.w3.org/Archives/Public/public-prov-wg/

### Let's get to it!

We use a few SADI services that live [in DataFAQs](https://github.com/timrdf/DataFAQs/tree/master/services/sadi/faqt/discuss/via-hypermail).

#### [groups.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/discuss/via-hypermail/groups.py)

Takes a sioc:Site:

```
@prefix sioc: <http://rdfs.org/sioc/ns#> .
<http://lists.w3.org/> a sioc:Site .
```

Returns the list of its sioc:Spaces:

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix sioc: <http://rdfs.org/sioc/ns#> .

<http://lists.w3.org/>
    dcterms:hasPart
        <http://lists.w3.org/Archives/Public/copras-public>,
        <http://lists.w3.org/Archives/Public/html-future>,
...

<http://lists.w3.org/Archives/Public/copras-public> a sioc:Space ;
    dcterms:identifier "copras-public" .

<http://lists.w3.org/Archives/Public/html-future> a sioc:Space ;
    dcterms:identifier "html-future" .
```