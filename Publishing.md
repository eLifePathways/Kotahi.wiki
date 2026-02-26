Publishing starts from the [`publishManuscript`](https://github.com/eLifePathways/Kotahi/blob/main/packages/server/controllers/manuscript/manuscript.controllers.js#L1283) resolver, and can target multiple outputs/venues. Some of these are very customer-specific and would be better dealt with via plugins. Currently, we publish to:
- Flax
- CrossRef (see below)
- Google spreadsheet (this was used by NCRC, not sure it's still needed by anyone)
- Hypothesis (to support Sciety ingestion)
- An arbitrary publishing webhook: This performs a POST request to the configured endpoint passing `ref` as either a configured reference OR the manuscriptId, and optionally also a configured `token`. This was originally used for publishing to Flax, before we integrated Flax more tightly with Kotahi. I doubt it's currently used by any customer.
- DocMaps
- COAR notification

## Hypothesis
This publishes individual fields from the submission, decision and review forms, as well as individual comments from threadedDiscussion fields. Fields and threadedDiscussion comments are published according to field publishing settings in the form-builder. Fields configured as "Ad hoc" in the form builder must also be selected for publishing via checkboxs in the Decision page.

Each field/comment is published as a separate Hypothesis annotation. The annotations are applied to the page pointed to by `submission.$sourceUri`. These annotations are ingested by Sciety for their workflow; Hypothesis is probably not very useful to customers not using Sciety.

### Storing an artifact


## CrossRef
This is for minting DOIs. This step is performed if CrossRef credentials are configured. We either mint a DOI for the manuscript as a whole; or if the submission form contains fields `submission.review1`, `submission.review2` etc and `submission.summary`, then we mint DOIs for each separate 'review' and 'summary' field.

Note that to mint a DOI we must have document(s) available online for the DOI(s) to point to: we therefore need to also publish to Flax.

Also note that in the past we published manuscripts and 'reviews' to publicly viewable pages on Kotahi, but CrossRef was never used in production at that stage, so we don't need to maintain those old pages. Once we have customers minting DOIs in production, we need to ensure that any documents they point to remain available in the long term.