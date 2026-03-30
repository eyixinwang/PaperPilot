# Resource Resolution Protocol

Use this protocol before any analysis or synthesis.

## Goal

Guarantee that conclusions are derived only from recognized paper content, not prior memory.

## Inputs

- Uploaded files (`.pdf`, `.txt`, `.md`, supplementary materials)
- Online identifiers (URL, DOI, arXiv link, publisher page)

## Procedure

1. Resolve each source using built-in model tools.
2. Retrieve the best concrete artifact (prefer full paper PDF, otherwise readable full text).
3. Confirm recognized text is non-trivial before analysis.
4. Record resource-resolution metadata for each source.

Required metadata fields:
- Source ID
- Input Type
- Retrieval Status
- Resolved Artifact
- Recognized Content
- Notes

## Status Definitions

- `resolved`: full text retrieved and recognized sufficiently for analysis
- `partial`: some content retrieved but missing critical sections
- `failed`: no usable content retrieved

## Hard Constraints

- Do not start methodological analysis if every source is `failed`.
- Do not fill missing sections from memory.
- Do not claim metrics, datasets, or ablation outcomes unless present in recognized content.
- Mark uncertain items explicitly when content is partial.

## Failure Handling

If sources are unresolved, ask the user for one of:
- direct PDF upload
- alternate open-access URL
- title + authors + venue so a retrievable source can be located

Pause analysis until at least one source is `resolved`.
