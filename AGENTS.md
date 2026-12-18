# Sola Terminal Tester

SvelteKit app for support staff to test PAX terminals through the CloudIM API
(register devices, run transactions, check results). `npm run dev`, `npm run build`.
There is no test script. Pages: `/` (v1), `/v2`, `/pos` (demo checkout);
server routes in `src/routes/api/`.

## Versioning

Increment the version with every push to the remote, using `x.y.z`:

- **z** (patch): small changes and bug fixes
- **y** (minor): small features and enhancements; reset `z` to 0
- **x** (major): big changes; reset `y` and `z` to 0

The version is shown in the page footers. Update it in both places:

- `src/routes/+page.svelte`
- `src/routes/v2/+page.svelte`

Pushes to `main` deploy to production on Vercel automatically.
