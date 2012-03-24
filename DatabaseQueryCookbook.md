# Cookbook for common database querys

## Fetching a particular document

Documents can have many names. For example, a given document may be known as an RFC or as an internet draft. The DocAlias objects contain these names.
```
  > from ietf.doc.models import *
  > d = DocAlias.objects.get(name='rfc5470')
  > d
  <DocAlias: rfc5470-->draft-ietf-ipfix-architecture>
  > d.document
  <Document: draft-ietf-ipfix-architecture>
```
