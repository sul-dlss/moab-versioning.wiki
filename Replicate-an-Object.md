These notes are shamelessly cribbed, with permission, from a UCSD doc "Using Moab Versioning System for Chronopolis (Kai Lin - December 2016)" https://docs.google.com/document/d/14p3EMRHjoo_osOCRgwaIGCoACUr1yoZmSbJ0fXwGWAk

# Replicate an Object

For a given object,  all data files and manifest files are saved under the home directory of the object. Replicating the entire the home directory of the object would replicate the object.

```ruby
# Get the home directory of the object jq937jp0017
storage_repository = Moab::StorageRepository.new()
storage_object = storage_repository.find_storage_object(“jq937jp0017”)
object_home_dir = storage_object.object_pathname
```