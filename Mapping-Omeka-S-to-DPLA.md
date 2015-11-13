This document describes best practices for *Hubs* to aggregate resources from Omeka S *Contributing Institutions*, as defined in DPLA's [Metadata Application Profile](http://dp.la/info/developers/map/) version 4.0.

Fields marked with "???" are inconclusive or up to the discretion of individual Hubs.

## dpla:SourceResource

Omeka S _items_ described by the default "Base Resource" resource template are compatible with dpla:SourceResource. We included the template to encourage users to describe their resources using a baseline of metadata standards. Even so, Hubs can aggregate any item so long as "Title" and "Rights" (the required properties) can be derived.

Label | o:item | dpla:SourceResource
--- | --- | ---
Title | dcterms:title | dcterms:title
Rights | dcterms:rights | dc:rights
Type | dcterms:type | dcterms:type
Creator | dcterms:creator | dcterms:creator
Date | dcterms:date | dc:date
Description | dcterms:description | dcterms:description
Format | dcterms:format | dc:format
Language | dcterms:language | dcterms:language
Place | dcterms:spatial | dcterms:spatial
Publisher | dcterms:publisher | dc:publisher
Alternative Title | dcterms:alternative | dcterms:alternative
Contributor | dcterms:contributor | dcterms:contributor
Extent | dcterms:extent | dcterms:extent
Identifier | dcterms:identifier | dcterms:identifier
Relation | dcterms:relation | dc:relation
Is Replaced By | dcterms:isReplacedBy | dcterms:isReplacedBy
Replaces | dcterms:replaces | dcterms:replaces
Rights Holder | dcterms:rightsHolder | dcterms:rightsHolder
Subject | dcterms:subject | dcterms:subject
Temporal Coverage | dcterms:temporal | dcterms:temporal
Collection | o:item_set/o:site | dcterms:isPartOf
Genre | ??? | edm:hasType

## edm:WebResource

Omeka S _media_ are attached to items and are compatible with edm:WebResource. Although Omeka S allows individual media to be richly described, DPLA does not provide mapping between web resources and edm:WebResource beyond the below properties.

Label | o:media | edm:WebResource
--- | --- | ---
File Format | o:media_type | dc:format
Rights | dcterms:rights | dc:rights
Standardized Rights Statement | ??? | edm:rights

## ore:Aggregation

Aggregations are contextual and therefore mappings are largely up to the discretion of individual Hubs.

Label | Omeka S | DPLA
--- | --- | ---
Aggregated SR | o:item | edm:aggregatedCHO
Data Provider | ??? | edm:dataProvider
Digital Resource Original Record | ??? | dpla:originalRecord
Has View | o:media | edm:hasView
Intermediate Provider | ??? | dpla:intermediateProvider
Is Shown at | URL of JSON-LD representation of o:item | edm:isShownAt
Object | ??? | edm:object
Preview | URL of thumbnail image of primary image | edm:preview
Provider | ??? | edm:provider
Standardized Rights Statement | ??? | edm:rights