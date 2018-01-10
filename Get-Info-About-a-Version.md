These notes are shamelessly cribbed, with permission, from a UCSD doc "Using Moab Versioning System for Chronopolis (Kai Lin - December 2016)" https://docs.google.com/document/d/14p3EMRHjoo_osOCRgwaIGCoACUr1yoZmSbJ0fXwGWAk

# Get Info About a Version

Moab provides many functions to look at the details of a specific version of an object. The following are some examples of these functions:

```ruby
storage_repository = Moab::StorageRepository.new()
storage_object = storage_repository.find_storage_object(“jq937jp0017”)
 
# Get the representation of the second version’s storage area
storage_object_version_2 = storage_object.find_object_version(2)

# Find the file inventory of the second version of jq937jp0017
file_inventory = storage_object_version_2.file_inventory(“version”)
 
# Find the total number of data files in the second version of jq937jp0017
file_count = file_inventory.file_count
 
# Find the total disk usage of the second version of jq937jp0017
disk_usage = file_inventory.block_count
 
# Get the path for a file in this version
file_path = storage_object_version_2.file_pathname(“content”, “page2.jpg”)

# List all files in this version
file_inventory.groups.each do | group |
  group.files.each do | file |
    file.instances.each do | instance |
      file_path = instance.path
      md5_checksum = file.signature.md5
    end             
  end
end 
```