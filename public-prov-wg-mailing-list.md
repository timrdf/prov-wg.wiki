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

### [per-group.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/discuss/via-hypermail/per-group.py)

Takes the main page of a list:

```
@prefix sioc: <http://rdfs.org/sioc/ns#> .

<http://lists.w3.org/Archives/Public/public-prov-wg> a sioc:Space .
```

and gives the number of emails in each month:

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix sioc: <http://rdfs.org/sioc/ns#> .

<http://lists.w3.org/Archives/Public/public-prov-wg/2011Apr> a sioc:Container ;
    dcterms:date "April 2011" ;
    sioc:has_space <http://lists.w3.org/Archives/Public/public-prov-wg> ;
    sioc:num_items 13 .

<http://lists.w3.org/Archives/Public/public-prov-wg/2011Aug> a sioc:Container ;
    dcterms:date "August 2011" ;
    sioc:has_space <http://lists.w3.org/Archives/Public/public-prov-wg> ;
    sioc:num_items 422 .

<http://lists.w3.org/Archives/Public/public-prov-wg/2011Dec> a sioc:Container ;
    dcterms:date "December 2011" ;
    sioc:has_space <http://lists.w3.org/Archives/Public/public-prov-wg> ;
    sioc:num_items 266 .
```

### [per-month.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/discuss/via-hypermail/per-month.py)

Takes a list's monthly listing:

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix sioc: <http://rdfs.org/sioc/ns#> .

<http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun> a sioc:Container ;
    dcterms:date "June 2013" ;
    sioc:has_space <http://lists.w3.org/Archives/Public/public-prov-wg> ;
    sioc:num_items 11 .
```

and gives a list of emails, their authors, and date.

```
@prefix datafaqs: <http://purl.org/twc/vocab/datafaqs#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix sioc: <http://rdfs.org/sioc/ns#> .

<http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0000> a sioc:Item ;
    dcterms:author "Paul Groth" ;
    dcterms:date "Tuesday,  4 June 2013" ;
    dcterms:identifier "msg0" ;
    sioc:has_container <http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun> .

<http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0001> a sioc:Item ;
    dcterms:author "Ivan Herman" ;
    dcterms:date "Wednesday,  5 June 2013" ;
    dcterms:identifier "msg1" ;
    sioc:has_container <http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun> .
```