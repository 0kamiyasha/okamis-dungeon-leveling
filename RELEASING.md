# Publishing a new version

One tag updates both Polestar's site and CurseForge.

1. Change the `.guide` files and raise `version` in `pack.json`.
2. Commit and push to `main`, then wait for a green check under **Actions**. It lints and playtests every guide.
3. Tag that version. The message becomes the release notes on both sites:

   ```sh
   git tag -a v1.0.6 -m "What changed in this version"
   git push origin v1.0.6
   ```

The tag must match `pack.json`, and a version number can only be used once per site.

## Settings this needs

Under **Settings > Secrets and variables > Actions**:

| Kind | Name | Value |
|---|---|---|
| Secret | `POLESTAR_TOKEN` | this guide's publish token from Polestar's studio |
| Secret | `CF_API_KEY` | a CurseForge API token |
| Variable | `CF_PROJECT_ID` | the Project ID on the CurseForge page |

After a Polestar or game update, raise `POLESTAR_COMMIT` in `.github/workflows/curseforge.yml` and push, so the addon is built with the current tools.
