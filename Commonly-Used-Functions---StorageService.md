These notes are shamelessly cribbed, with permission, from a UCSD doc "Using Moab Versioning System for Chronopolis (Kai Lin - December 2016)" https://docs.google.com/document/d/14p3EMRHjoo_osOCRgwaIGCoACUr1yoZmSbJ0fXwGWAk

# Commonly Used Functions - StorageService

The StorageService class makes available some of the most commonly used functions.  Here are some of these functions:
 
```ruby
# Get the current version of an object
version_number = Moab::StorageServices.current_version(“jq937jp0017”)
 
# Get the representation of a digital object's storage directory
storage_object = Moab::StorageServices.find_storage_object(“jq937jp0017”)
    
# Get the location of the storage object
storage_object_path = Moab::StorageServices.object_path(“jq937jp0017”)
 
# Get the location of the storage object version
version_path = Moab::StorageServices.object_version_path(“jq937jp0017”, 2)
 
# Retrieve a file from the storage object version
file_path = Moab::StorageServices.retrieve_file(“content”, “page2.jpg”, “jq937jp0017”, 2)
 
# Return the file inventory for the specified object version
file_inventory = Moab::StorageServices.retrieve_file_group(“content”, “jq937jp0017”, 2)

# Retrieve the signature of a file
file_signature = Moab::StorageServices.retrieve_file_signtaure(“content”, “page2.jpg”, “jq937jp0017”, 2)
 
# Retrieve a file using signature
file_path = Moab::StorageServices.retrieve_file_using_signature(“content”, file_signature, “jq937jp0017”, 2)
 
# Get the difference report between the version 1 and 3
file_inventory_diff = Moab::StorageServices.version_difference(“jq937jp0017”, 1, 3)
