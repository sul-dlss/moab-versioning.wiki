These notes are shamelessly cribbed, with permission, from a UCSD doc "Using Moab Versioning System for Chronopolis (Kai Lin - December 2016)" https://docs.google.com/document/d/14p3EMRHjoo_osOCRgwaIGCoACUr1yoZmSbJ0fXwGWAk

# Commonly Used Functions - StorageService

The StorageService class makes available some of the most commonly used functions.  The following lists some of these functions:
 
```ruby
# Get the current version of an object
version_number = Moab::StorageService.current_version(“jq937jp0017”)
 
# Get the representation of a digital object's storage directory
storage_object = Moab::StorageService.find_storage_object(“jq937jp0017”)
    
# Get the location of the storage object
path = Moab::StorageService.object_path(“jq937jp0017”)
 
# Get the location of the storage object version
path = Moab::StorageService.object_version_path(“jq937jp0017”, 2)
 
# Retrieve a file from the storage object version
path = Moab::StorageService.retrieve_file(“content”, “page2.jpg”, “jq937jp0017”, 2)
 
# Return the file inventory for the specified object version
file inventory = Moab::StorageService.retrieve_file_group(“content”, “jq937jp0017”, 2)

# Retrieve the signature of a file
file_signtaure = Moab::StorageService.retrieve_file_signtaure(“content”, “page2.jpg”, “jq937jp0017”, 2)
 
# Retrieve a file using signature
path = Moab::StorageService.retrieve_file_using_signature(“content”, file_signtaure, “jq937jp0017”, 2)
 
# Get the difference report between the version 1 and 3
file_inventory_diff = Moab::StorageService.version_difference(“jq937jp0017”, 1, 3)
