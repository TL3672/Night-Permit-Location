# Duke NGT Parking Search

A simple mobile-friendly GitHub Pages search tool for Duke Night Permit parking access.

## Files

- `index.html` — the webpage/app
- `parking.json` — the parking data and aliases

## New in this version

- Unknown searches show **Not in database** instead of pretending the lot is restricted.
- Common aliases are supported, including PG1, PG2, PG3, PG4, RD Garage, chem, Trent, Sanford, etc.
- Possible similar entries are suggested when no match is found.

## How to publish on GitHub Pages

1. Create a new public GitHub repository, for example: `duke-night-parking`.
2. Upload both files: `index.html` and `parking.json`.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/root**
5. Click **Save**.

Your link will look like:

`https://YOUR-GITHUB-USERNAME.github.io/duke-night-parking/`

## How to update the parking list

Edit `parking.json`.

Example:

```json
{
  "name": "Example Lot",
  "access": true,
  "category": "Health System Standard",
  "notes": "NGT accessible.",
  "aliases": ["Example", "Example Garage"]
}
```

Use:

- `"access": true` for accessible
- `"access": false` for not accessible
