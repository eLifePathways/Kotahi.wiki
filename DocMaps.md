Kotahi can both import from DocMaps and export (publish) DocMaps. DocMaps contain metadata only, no actual content such as manuscript or review content.

## Export (publishing)
Currently used for publishing some content to Hypothesis and generating docmap metadata that points to that content. Docmaps can be obtained from Kotahi via the `docmap` API, passing the preprint sourceUri as the `externalId` param, and a `groupName` param.

A file `packages/server/config/journal/docmaps_scheme.json` must be present. An `example_docmaps_scheme.json` is provided, which looks like this:
```
[
  {
    "groupName": "kotahi",
    "docmapsScheme": [
      {
        "participants": [
          {
            "actor": {
              "name": "{{submission.review1author}}",
              "type": "person",
              "_relatesToOrganization": "{{submission.review1affiliation}}"
            },
            "role": "peer-reviewer"
          }
        ],
        "outputs": [
          {
            "type": "review-article",
            "__contentVenues": ["hypothesis"],
            "__content": "<p><em>Review of {{title}}</em></p>{{{submission.review1}}}",
            "__tag": "Review"
          }
        ]
      }
    ]
  }
]
```

`docmaps_scheme.json` determines (per kotahi group) the structure of the `actions` section of a resulting docmap for the manuscript. The docmap is made available to external clients via an API. It also determines the content published to Hypothesis.

To generate the docmap JSON, handlebars expressions are replaced with data from the manuscript. The keys `__contentVenues`, `__content` and `__tag` (each starting with two underscores) are special directives which are not included in the resulting JSON:
- `__contentVenues` is an array of venues where content should be published to. Currently only supports `hypothesis`. This causes the publishing to happen and also populates `outputs` in the docmap action.
- `__content` is the HTML content that should be published (to Hypothesis) with handlebars expressions replaced.
- `__tag` is the hypothesis tag.

So the above example `docmaps_scheme.json` would (in the 'kotahi' group) result in a single docmap being generated, looking like
```
{
  '@context': 'https://w3id.org/docmaps/context.jsonld',
  id: 'ad23f9e65',
  type: 'docmap',
  publisher: {
    id: 'https://snailracingjournal.org',
    name: 'Snail Racing Journal',
    homepage: 'https://snailracingjournal.org',
  },
  'first-step': '_:b0',
  steps: {
    '_:b0': {
      assertions: [],
      inputs: [
        {
          doi: '10.1234/asdjfhkg',
          url: 'https://arxiv.org/ajhadslkhjasdflhkj',
        },
      ],
      actions: {
        "participants": [
          {
            "actor": {
              "name": "Joe Bloggs",
              "type": "person",
              "_relatesToOrganization": "Harvard University"
            },
            "role": "peer-reviewer"
          }
        ],
        "outputs": [
          {
            "type": "review-article",
            content: [
              {
                type: 'web-page',
                url: 'https://hypothes.is/a/12345678'
              },
              {
                type: 'web-page',
                url: 'https://kotahiinstance.com/snail-racing/versions/134a23adf123/artifacts/12345eb2afda'
              }
            ]
          }
        ]
      }
    },
  },
}
```
And it would publish a Hypothesis annotation to the source preprint URL, with tag `Review` and content `<p><em>Review of Doping Trends in Snail Racing</em></p><p>This is the review of the preprint.</p>`

Note that we're adding _two_ content sources to the docmap: the hypothesis annotation and an **'artifact' page on Kotahi**. The 'artifact' page is probably redundant and not very useful, since it's not statically generated html and so not easy for an external agent to parse. I thought at one point that we would need to keep local copies of published 'artifacts' so that minted DOIs and other things could point to them; but we have better alternatives now: Flax pages and (in this case) hypothesis annotations.
