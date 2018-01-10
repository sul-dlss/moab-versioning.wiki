It may be helpful to understand the class relationships in moab-versioning.  

# Storage Conceptual Class Relationships

```
StorageRepository (represents entire storage repository)
└── StorageObject [0..*] (storage location and ingest/dissemination methods for a specific digital object)
    └── StorageObjectVersion [1..*] (storage info for a version (subdir) of the digital object)

StorageServices (supports access to the repository and its objects, data and metadata)

Bagger (utility for creating Bagit packages for ingest or dissemination)

StorageObjectValidator (utility to validate that a given directory contains a well formed Moab object)
```

# File Collection Conceptual Class Relationships

FileInventory is a structured container for recording information about a collection of related files.

The _scope_ of the file collection depends on the inventory type:
- version: full set of data files comprising a digital object's version
- additions: subset of data files that were newly added in the specified version
- manifests: fixity data for manifest files in the version's root folder
- directory: set of files that were harvested from a filesystem directory
 
Class hierarchy:
```
FileInventory (container for recording information about a collection of related files)
└── FileGroup [1..*] (container for subset of files - allows segregation of content and metadata files)
    └── FileManifestation [1..*] (snapshot of a file's filesystem characteristics)
        ├── FileSignature [1] (file fixity information)
        └── FileInstance [1..*] (filepath and timestamp of physical file, given a FileSignature)
```

# SignatureCatalog Conceptual Class Relationships

A digital object's Signature Catalog is an aggregation of the file inventories from all the digital object's versions. It has an entry for every file found in any of the versions, along with a record of the storage location that was used to preserve the file.  

The SignatureCatalog may be used to 
- compute the file differences between versions
- reconstruct a version (with that version's FileInventory)
- validate consistency between manifest files and storage

Class hierarchy:
```
SignatureCatalog (fixity information for all files in any version of a digital object)
└── SignatureCatalogEntry [1..*] (storage information about a single file)
    └── FileSignature [1] (file fixity information)
```

# Version Metadata Conceptual Class Relationships
```
VersionMetadata (descriptive information about all of a digital object's versions)
└── VersionMetadataEntry [1..*] (descriptive attributes for a version)
    └── VersionMetadataEvent [1..*] (timestamped event for a version)
```

# Differences Conceptual Class Relationships

```
FileInventoryDifference (compares two FileInventory instances based on file signatures and pathnames)
└── FileGroupDifference [1..*] (performs analysis and reports differences between two FileGroup objects of the same change type)
    └── FileGroupDifferenceSubset [1..5] (a set of file-level differences of a given change type)
        └── FileInstanceDifference [1..*] (differences between two files)
            └── FileSignature [1..2] (file fixity information)
```