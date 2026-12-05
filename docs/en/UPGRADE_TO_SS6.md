# Upgrading to Silverstripe CMS 6

## Requirements (Composer)

⚠️ BREAKING CHANGE: Update `composer.json` constraints.

| Package | Before | After |
| --- | --- | --- |
| `silverstripe/framework` | `^4.0 \|\| ^5.0` | `^6.0` |
| `sunnysideup/youtubefield` | `5.x-dev` | `dev-main` |

- Drop support for Silverstripe 4 and 5. Projects on those versions must stay on the previous release of this module.
- Upgrade your project to Silverstripe CMS 6 (`^6.0`) before requiring this version.

**🚨 CRITICAL REVIEW REQUIRED / RISKY: `sunnysideup/youtubefield` is pinned to the unstable branch `dev-main`. Replace it with a tagged, SS6-compatible release constraint (e.g. `^6.0`) once one exists. Until then, your project needs `"minimum-stability": "dev"` (or an explicit `@dev` constraint) and builds are not reproducible.**

## Config

- `composer.json`: `"extra": []` is now `"extra": {}`. This is a JSON-validity fix. No action is needed unless you copied the old value.

## Notes

- No PHP, YAML config, template or database changes are included in this upgrade. No `dev/build` schema changes are expected beyond the normal `?flush=1` after updating.
- A final review found no SS6 incompatibilities, leftovers or critical security issues. Because the diff contains no source code changes, verify that the `src/` field class works against the SS6 API and the `youtubefield` dependency before releasing.
