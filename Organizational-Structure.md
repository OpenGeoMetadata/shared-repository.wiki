### Structure of ```OpenGeoMetadata```


An individual institution shall create and maintain geospatial metadata within its own individual repository hosted under the collaborative [OpenGeoMetadata](https://github.com/opengeometadata) organization. This structure will allow for the benefit of appropriately namespaced identifiers and for the ability for teams from individual institutions to collaborate on their metadata while still enabling machine harvestable metadata under a common organization.

### Organization Owners

One member from each participating institution or organization will be added to the OpenGeoMetadata organization owner team. Those owners will be able to create, enable, and manage rights for their own institution's team (e.g., add collaborators, contributors, and reviewers).

### Unique Namespaces

Participating institutions will be able to create their own unique namespace. This ensures that each institution maintains and is responsible for unique identifiers that correspond with items or layers in its collection. For example, an institution using [ARK](https://en.wikipedia.org/wiki/Archival_Resource_Key) as a unique identifier with a linked persistent url may want to name their repository with the suffix.

```
edu.institution.arks
```

Institutions can also choose to use their institution as the namespace and leave off the suffix. 

```
edu.institution
```
Finally, institutions or collaborative organizations can simply choose to adopt their own name for an ```OpenGeoMetadata``` repository.

```
big-ten
```

Some examples of each of the following conventions include 
* Princeton -  [edu.princeton.arks](https://github.com/OpenGeoMetadata/edu.princeton.arks) 
* Stanford - [edu.stanford.purl](https://github.com/OpenGeoMetadata/edu.stanford.purl)
* New York University - [edu.nyu](https://github.com/OpenGeoMetadata/edu.nyu)
* Big Ten Academic Alliance - [big-ten](https://github.com/OpenGeoMetadata/big-ten)