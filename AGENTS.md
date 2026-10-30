# Agent Instructions

## Versioning

Increment the version with every push to the remote, using `x.y.z`:

- **z** (patch): small changes and bug fixes
- **y** (minor): small features and enhancements; reset `z` to 0
- **x** (major): big changes; reset `y` and `z` to 0

The version is shown in the page footers. Update it in both places:

- `src/routes/+page.svelte`
- `src/routes/v2/+page.svelte`

Pushes to `main` deploy to production on Vercel automatically.
