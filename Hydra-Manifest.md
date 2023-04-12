# FLIC spec to be used in Hydra repo

This document defines specification of manifests to be used in Hydra repo implementation that is a subset of FLIC specification.

## Constraints of Hydra repo manifests HRM

- HRM represents a single file

- HRM only uses "segmented naming"

- HRM don't mix "manifest" and "application data" pointers

- HRM assumes content confidentiality is implemented using NAC-based solution and authenticity using NDN primitives

- HRM and application data are stored together. Therefore, any ForwardingHints if used to retrieve any of the manifest will be the same to retrieve segments of the application data.


## Naming

There are two types of names:  names of manifests and names of application data segments.

### Manifest Naming

Manifest(s) represent the data itself, so they have the following naming:

    /file/name/ver=XX/42=manifest/segment=ZZ

Where

- `/file/name` is name of the file with application-defined (Hydra-specific) hierarchy

- `/42=manifest` is a keyword component designating object as manifest (to disambiguate with application data segments

- `/ver=XX` is a version of the manifest tree, e.g., a new version of file will have a new version of a manifest.

- `/segment=ZZ` is a segment number of the manifest.  The root manifest will always have segment number 0.


### Application Data Naming

The application data is named in a similar manner, but without the keyword component

    /file/name/ver=XX/segment=ZZ


## HRM Spec

HRM is a data packet named according to the above specification that includes MetaInfo.ContentType=FLIC (1024) and ManifestContentTlv as content:


```
ManifestContentTlv = CONTENT-TYPE LENGTH Node

Node = TYPE LENGTH [NodeData] HashGroup

NodeData = TYPE LENGTH [SubtreeSize] 0*NcDef
SubtreeSize = TYPE LENGTH INTEGER

NcDef = TYPE LENGTH NcId NcSchema
NcId = TYPE LENGTH INTEGER

# Only one schema type supported
NcSchema = SegmentedSchema

# This is modified definition from FLIC-4 for this schema type
SegmentedSchema = TYPE LENGTH Name

HashValue = TYPE LENGTH *OCTET

HashGroup = TYPE LENGTH [GroupData] Ptrs / AnnotatedPtrs)

Ptrs = TYPE LENGTH *HashValue
AnnotatedPtrs = TYPE LENGTH *PointerBlock
PointerBlock = TYPE LENGTH *Annotation Ptr
Ptr = TYPE LENGTH HashValue

Annotation = SizeAnnotation
SizeAnnotation = TYPE LENGTH Integer

GroupData = TYPE LENGTH [NcId] [StartSegmentNo]
StartSegmentNo = TYPE LENGTH INTEGER
```

More detailed explanations of the individual fields can be found in FLIC-4, here are a few comments:

- `NcDef` defines "namespace constructor" that is used to construct names of next level manifests or application data for items in the HashGroup.  To construct name, it takes parameters from `HashGroup.GroupData` and `(Ptrs / AnnotatedPtrs)`.  In the examples below, the root manifest defines 2 namespace constructors: one for manifest names (`NcId=0`) and one for application data names (`NcId=1`).

- `SubtreeSize` can be used to define how much application data is under the manifest. For the root manifest, it will be the size of the file, for other manifests the corresponding amount of the file segment.

- `AnnotatedPtrs.Annotation.SizeAnnotation` specifies the exact size under the pointer (size of app data or size of data under the pointed manifest).  If segments are uniform, this may not be needed, but if segment sizes vary, this can provide necessary information for effective seeking to a position.


## HRM Example

Consider 32,000 byte file segmented into 8 4,000-byte segments:

- `/file/ver=1/seg=0(/sha256digest=11..ff)`
- `/file/ver=1/seg=1(/sha256digest=22..ff)`
- `/file/ver=1/seg=2(/sha256digest=33..ff)`
- `/file/ver=1/seg=3(/sha256digest=44..ff)`
- `/file/ver=1/seg=4(/sha256digest=55..ff)`
- `/file/ver=1/seg=5(/sha256digest=66..ff)`
- `/file/ver=1/seg=6(/sha256digest=77..ff)`
- `/file/ver=1/seg=7(/sha256digest=88..ff)`

For simplicity, restrict each individual manifest to include no more than two pointers (in actual implementation, the number of pointers will depend on the selected MTU and file name).

The following manifest tree will be created:

```
- `/file/ver=1//32=manifestseg=0`
   |
   |- `/file/ver=1/32=manifest/seg=1(/sha256digest=f1..ff)`
   |   |
   |   |- `/file/ver=1/32=manifest/seg=3(/sha256digest=f3..ff)`
   |   |
   |   |- `/file/ver=1/32=manifest/seg=4(/sha256digest=f4..ff)`
   |
   |- `/file/ver=1/32=manifest/seg=2(/sha256digest=f2..ff)`
       |
       |- `/file/ver=1/32=manifest/seg=5(/sha256digest=f5..ff)`
       |
       |- `/file/ver=1/32=manifest/seg=6(/sha256digest=f6..ff)`
```

HRM `/file/ver=1/32=manifest/seg=0` is the root manifest that signed/encrypted and is the starting point to retrieve the referenced file.

An example of the root manifest content:

### Root Manifest (Minimal)

```
Data
  .Name = /file/ver=1/32=manifest/seg=0
  .MetaInfo
    .ContentType = 1024
  .Content
    .Node
      .NodeData
        .NcDef
          .NcId = 0
          .NcSchema
            .SegmentedSchema
              .Name = /file/ver=1/32=manifest
        .NcDef
          .NcId = 1
          .NcSchema
            .SegmentedSchema
              .Name = /file/ver=1
      .HashGroup
        .GroupData
          .NcId = 0
          .StartSegmentNo = 1
        .Ptrs
          f1..ff
          f2..ff
          
  .Signature
    .SignatureType = <Application-specific public key signature>
```

### Intermediate Manifest (Minimal)

```
Data
  .Name = /file/ver=1/32=manifest/seg=1(/sha256digest=f1..ff)
  .MetaInfo
    .ContentType = 1024
  .Content
    .Node
      .HashGroup
        .GroupData
          .NcId = 0
          .StartSegmentNo = 3
        .Ptrs
          f3..ff
          f4..ff
          
  .Signature
    .SignatureType = Digest256Signature
```

### Leaf Manifest (Minimal)

```
Data
  .Name = /file/ver=1/32=manifest/seg=3(/sha256digest=f3..ff)
  .MetaInfo
    .ContentType = 1024
  .Content
    .Node
      .HashGroup
        .GroupData
          .NcId = 1
          .StartSegmentNo = 0
        .Ptrs
          11..ff
          22..ff
          
  .Signature
    .SignatureType = Digest256Signature
```

### Extended versions of manifests:

```
Data
  .Name = /file/ver=1/32=manifest/seg=0
  .MetaInfo
    .ContentType = 1024
  .Content
    .Node
      .NodeData
        .SubtreeSize = 32000
        .NcDef
          .NcId = 0
          .NcSchema
            .SegmentedSchema
              .Name = /file/ver=1/32=manifest
        .NcDef
          .NcId = 1
          .NcSchema
            .SegmentedSchema
              .Name = /file/ver=1
      .HashGroup
        .GroupData
          .NcId = 0
          .StartSegmentNo = 1
        .AnnotatedPtrs
          .PointerBlock
            .Annotation
              .SizeAnnotation = 16000
            .Ptr = f1..ff
          .PointerBlock
            .Annotation
              .SizeAnnotation = 16000
            .Ptr = f2..ff
          
  .Signature
    .SignatureType = <Application-specific public key signature>
```

```
Data
  .Name = /file/ver=1/32=manifest/seg=1(/sha256digest=f1..ff)
  .MetaInfo
    .ContentType = 1024
  .Content
    .Node
      .NodeData
        .SubtreeSize = 16000
      .HashGroup
        .GroupData
          .NcId = 0
          .StartSegmentNo = 3
        .AnnotatedPtrs
        .AnnotatedPtrs
          .PointerBlock
            .Annotation
              .SizeAnnotation = 8000
            .Ptr = f3..ff
          .PointerBlock
            .Annotation
              .SizeAnnotation = 8000
            .Ptr = f4..ff
          
  .Signature
    .SignatureType = Digest256Signature
```

```
Data
  .Name = /file/ver=1/32=manifest/seg=3(/sha256digest=f3..ff)
  .MetaInfo
    .ContentType = 1024
  .Content
    .Node
      .NodeData
        .SubtreeSize = 8000
      .HashGroup
        .GroupData
          .NcId = 1
          .StartSegmentNo = 0
        .AnnotatedPtrs
          .PointerBlock
            .Annotation
              .SizeAnnotation = 4000
            .Ptr = 11..ff
          .PointerBlock
            .Annotation
              .SizeAnnotation = 4000
            .Ptr = 22..ff

  .Signature
    .SignatureType = Digest256Signature
```
