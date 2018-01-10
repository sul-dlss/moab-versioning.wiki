These notes are shamelessly cribbed, with permission, from a UCSD doc "Using Moab Versioning System for Chronopolis (Kai Lin - December 2016)" https://docs.google.com/document/d/14p3EMRHjoo_osOCRgwaIGCoACUr1yoZmSbJ0fXwGWAk

# Ingest a New Version of an Object into an existing Moab

The following items are required to submit a new version into Moab:
- An object identifier.
- A folder (or other container) holding the set of versioned files.
    - For new versions, inclusion of unchanged files is optional.  
    - If the only changes are file renames or file deletes, then this container may be empty.  
    - Any user-submitted metadata should be considered as being part of the content. 
- A submission manifest that lists relative path names and digests of all files comprising the new version.
    - The version manifest must inventory all files, including unchanged files that may have been omitted from the submitted file container.
    - This manifest will be used to infer/deduce any changes, additions, deletions, or renames. 

Comparing the new submission's manifest against the current content manifest for the Moab object will allow moab-versioning to determine:
 
-  _Unchanged_ files (same filename, same digest)
-  _Renamed_ files (new filename for a given digest)
-  _Modified_ files (same filename, different digest)
-  _Added_ files (new filename, new digest)
-  _Deleted_ files (old filename nor digest)


### Example
The following code tries to ingest a bag as a new version of the object jq937jp0017.

```ruby
# Get the representation of the storage repository
storage_repository = Moab::StorageRepository.new()
 
# Create a new storage object jq937jp0017 in the storage repository
storage_object = storage_repository.storage_object(“jq937jp0017”, create=true)
 
# Ingest a bag as a new version of the storage object jq937jp0017
storage_object.ingest_bag(bag_pathname)
```

The method ingest_bag will look for an inventory file as the submission manifest in the directory bag_pathname. If the file is not found, it will create an inventory file based on the files in the directory.  It verifies that any modified or added files were included in the submission package and then ingests the data into the storage repository.
