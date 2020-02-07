### Directory and File Structure for Individual Repositories

For a single repository within ```OpenGeoMetadata```, an organization has tremendous flexibility on how it arranges its metadata records. As long as Geoblacklight metadata records adopt the pattern ```*/geoblacklight.json```, they can be indexed by others into GeoBlacklight instances easily. 

An optional file, `layers.json` is requested for easy mapping of layers to their location within an organization's repository (e.g., `Layer-Id : Folder`). See the [`layers.json`](https://github.com/OpenGeoMetadata/edu.stanford.purl/blob/master/layers.json) file within the `edu.stanford.purl` repository as an example.
```
{
  "druid:bb338jh0716": "bb/338/jh/0716",
  "druid:bb509gh7292": "bb/509/gh/7292",
  "druid:bc899yk4538": "bc/899/yk/4538",
  ...
}
```

Organizations may want to include additional materials and documentation that help others become oriented to the contents and structure of the metadata.

### Basic directory structure

For an organization with a small number of records (e.g., 250 records), a basic, flat directory structure within a repository is acceptable. A directory should be created for *each* layer (or item described). That directory shall be named based off of the unique identifier generated or given. Each directory shall contain the metadata for that layer, in whichever standardized format an institution deems appropriate.

#### Simple (flat) directory structure 
```
/layer123/fgdc.xml
/layer124/fgdc.xml
/layer125/fgdc.xml
```

#### Advanced directory structure

For an organization with a large amount of described layers, a flat directory structure may be inappropriate, due to performance issues. A more advanced directory structure may be needed. Examples of this could include:

**Directory structure** ([View on Github](https://github.com/OpenGeoMetadata/edu.stanford.purl))
```
/bb/338/jh/0716/iso19110.xml
               /iso19139.xml
               /preview.jpg
/bb/509/gh/7292/iso19110.xml
               /iso19139.xml
               /preview.jpg
/bc/899/yk/4538/iso19110.xml
               /iso19139.xml
               /preview.jpg
```

### Metadata within a directory

Institutions can include as much or as little metadata within a layers individual directory. A common practice is naming the file based off of the schema it is created with.

**Example directory within /bc/899/yk/4538/** ([View on Github](https://github.com/OpenGeoMetadata/edu.stanford.purl/tree/master/bc/899/yk/4538))
```
geoblacklight.xml
iso19110.xml
iso19139.xml
mods.xml
preview.jpg
```