# AI Engineer Intelligence Pipeline: Entity Resolution and Deduplication Guide

## Overview

The AI Engineer Intelligence Pipeline collects structured intelligence from multiple external sources.

These sources may refer to the same organization, research paper, product, or repository using different identifiers.

Entity resolution helps determine whether records refer to the same real-world entity.

Deduplication helps prevent redundant records from entering the intelligence graph.

This guide describes recommended entity resolution and deduplication practices.

## 1. What Is Entity Resolution?

Entity resolution identifies records that refer to the same real-world entity.

Example:

Record A:
Organization Name: OpenAI

Record B:
Organization Name: OpenAI Inc.

Record C:
Organization Name: OpenAI

These records may refer to the same organization.

However, name similarity alone is insufficient to establish identity.

Additional identifiers and supporting evidence should be considered.

## 2. Entity Normalization

Entity normalization converts inconsistent representations into standardized formats.

Potential normalization operations include:

- Whitespace normalization
- Case normalization
- URL normalization
- Domain normalization
- Organization suffix handling
- Identifier standardization
- Unicode normalization

Normalization should preserve original source values for traceability.

## 3. Exact Identifier Matching

Exact identifiers provide strong matching signals when they are authoritative and stable.

Examples include:

- GitHub repository identifiers
- Canonical repository URLs
- Research paper identifiers
- Official organization domains
- Source-specific entity IDs

Exact matching should consider identifier scope and source reliability.

## 4. Alias Mapping

Organizations and products may have alternative names.

Example:

Canonical Name:
Example AI Technologies

Aliases:
- Example AI
- ExampleAI
- Example AI Tech

Alias mapping helps associate alternative names with a canonical entity.

Aliases should be supported by reliable source evidence.

## 5. Fuzzy String Matching

Fuzzy matching identifies names that are similar but not identical.

Potential techniques include:

- Levenshtein distance
- Jaro-Winkler similarity
- Token-based similarity
- Normalized string comparison

Fuzzy matching generates candidate matches.

It should not automatically establish entity identity.

## 6. Duplicate Detection

Duplicate detection may use:

- Exact identifiers
- Canonical URLs
- Normalized names
- Content fingerprints
- Source metadata
- Supporting relationships

Multiple matching signals can increase confidence.

## 7. Entity Matching Confidence

A matching system may assign confidence scores to candidate entity pairs.

Potential signals include:

- Name similarity
- Domain agreement
- Identifier agreement
- Location consistency
- Source reliability
- Relationship evidence

Confidence thresholds should be evaluated using labeled examples.

A high string similarity score does not guarantee that two records represent the same entity.

## 8. Safe Entity Merging

Before merging records, verify:

1. Entity type compatibility.
2. Identifier consistency.
3. Source provenance.
4. Supporting metadata.
5. Conflicting attributes.
6. Potential false-positive matches.

Ambiguous cases should be retained separately or flagged for review.

## 9. False-Positive Merge Risks

A false-positive merge occurs when two distinct entities are incorrectly combined.

Potential causes include:

- Similar organization names
- Shared product terminology
- Common repository names
- Identical abbreviations
- Outdated organization metadata

Incorrect merging can corrupt downstream intelligence relationships.

Therefore, conservative merging is preferable when evidence is insufficient.

## 10. False-Negative Matching

A false negative occurs when records referring to the same entity remain separate.

Potential causes include:

- Name changes
- Missing identifiers
- Different domains
- Abbreviations
- Inconsistent metadata

False negatives can fragment the intelligence graph.

## 11. Provenance Preservation

Entity resolution should preserve source attribution.

Recommended metadata includes:

- Source URL
- Retrieval timestamp
- Original entity name
- Normalized entity name
- Matching method
- Matching confidence
- Merge decision
- Supporting evidence

Source-specific facts should remain traceable after merging.

## 12. Conflicting Metadata

Different sources may report conflicting information.

Examples include:

- Different organization locations
- Different founding dates
- Different product names
- Outdated repository information

Conflicts should not be silently overwritten.

Recommended approaches include:

- Preserve source-specific values.
- Record retrieval timestamps.
- Apply documented source precedence rules.
- Flag unresolved conflicts.
- Avoid fabricating missing information.

## 13. Intelligence Graph Integration

Resolved entities can support relationships such as:

- Research Paper to GitHub Repository
- Repository to Startup
- Startup to Product
- Startup to Job Opportunity

Relationships should be supported by source evidence.

Entity similarity alone does not prove a business or research relationship.

## 14. Recommended Validation Tests

Suggested scenarios include:

- Identical organization names
- Different capitalization
- Alternative organization aliases
- Matching canonical URLs
- Similar names belonging to different organizations
- Missing identifiers
- Conflicting metadata
- Duplicate source records
- Ambiguous fuzzy matches
- Provenance preservation after merging

These are recommended scenarios, not evidence that additional tests have been executed.

## 15. Future Improvements

Potential enhancements include:

- Learned entity matching
- Embedding-based candidate retrieval
- Human review queues
- Entity merge audit logs
- Automated conflict detection
- Entity resolution benchmarks
- Graph consistency validation

These are proposed improvements rather than claims of existing implementation.

## Conclusion

Reliable entity resolution is essential for building a trustworthy AI intelligence graph.

The AI Engineer Intelligence Pipeline should combine deterministic identifiers, normalization, fuzzy matching, provenance, and conservative merge decisions.

Accurate entity resolution reduces duplicate records while protecting the integrity of downstream intelligence relationships.
