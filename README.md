# cs-degree

Canonical stu.p v2 content pack for the Computer Science Degree curriculum.

The `study-program` GitHub Pages workflow checks this repository out into
`content/bundled-packs/cs-degree` before validating and building the static
demo.

## Validate

From the stu.p runtime repo:

```bash
stup content validate --content-pack ~/content-packs/cs-degree
```

Or directly with the local CLI path:

```bash
node ~/projects/comp_sci_degree-v2/cli/stup.js content validate --content-pack .
```

## Serve

```bash
stup serve --content-pack ~/content-packs/cs-degree --port 1234
```

The runtime serves this pack through `/api/subjects`, `/api/activities`,
`/api/tracks`, and the rest of the v2 local API.

## Ownership

This repository is the upstream shared curriculum pack. Personalized content
should live in an overlay pack such as `~/content-packs/callum-custom`.
