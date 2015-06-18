### What we will cover

This page describes how we analyzed the messages on http://lists.w3.org/Archives/Public/public-prov-wg/.
The same approach can be applied to any of the [W3C email lists](http://lists.w3.org), but please don't do them all...

Unfortunately, using the approach is inefficient when re-interpreting the source into slightly different output RDF models. This can be avoided by just [wget'ing](https://github.com/timrdf/csv2rdf4lod-automation/wiki/wget) once, grabbing small update deltas, and then re-interpret offline to tweak the modeling.

### Let's get to it!

We use a few SADI services that live [in DataFAQs](https://github.com/timrdf/DataFAQs/tree/master/services/sadi/faqt/discuss/via-hypermail), which we describe below. Each service accepts the output of the previous.
* (a sioc:Site) ==[groups.py](https://github.com/timrdf/prov-wg/wiki/public-prov-wg-mailing-list#groupspy)==> (a sioc:Space) 
    * ==[per-group.py](https://github.com/timrdf/prov-wg/wiki/public-prov-wg-mailing-list#per-grouppy)==> (a sioc:Container with sioc:num_items)
    * ==[per-month.py](https://github.com/timrdf/prov-wg/wiki/public-prov-wg-mailing-list#per-monthpy)==> (a sioc:Item with dcterms:author and dcterms:date)
    * ==[message.py](https://github.com/timrdf/prov-wg/wiki/public-prov-wg-mailing-list#messagepy)==> (same sioc:Item with sioc:has_reply, sioc:next_by_date)

#### [groups.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/discuss/via-hypermail/groups.py)

Takes a sioc:Site:

```
@prefix sioc: <http://rdfs.org/sioc/ns#> .
<http://lists.w3.org/> a sioc:Site .
```

and returns the list of its sioc:Spaces:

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

and gives a list of emails, their authors, and date:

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

### [message.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/discuss/via-hypermail/message.py)

Takes an email:

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix sioc: <http://rdfs.org/sioc/ns#> .

<http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0000> a sioc:Item ;
    dcterms:author "Paul Groth" ;
    dcterms:date "Tuesday,  4 June 2013" ;
    dcterms:identifier "msg0" ;
    sioc:has_container <http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun> .
```

and gives more of its details:

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix lists: <http://lists.w3.org/#> .
@prefix sioc: <http://rdfs.org/sioc/ns#> .

<http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0000> a datafaqs:Satisfactory,
        sioc:Item ;
    lists:maybe_reply <http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0002> ;
    lists:next_in_thread <http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0001> ;
    dcterms:date "Tue, 4 Jun 2013 22:12:52 +0200" ;
    dcterms:identifier "CAJCyKRpoYWTU_PGh7w1KJgp5nFe5f0+7Y+98f+DEgBmWVcH4cg&#64;mail.gmail.com" ;
    sioc:has_reply <http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0001> ;
    sioc:next_by_date <http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0001> .

<http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0002> a sioc:Item .

<http://lists.w3.org/Archives/Public/public-prov-wg/2013Jun/0001> a sioc:Item .
```