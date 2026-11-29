# Upgrade to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** `composer.json` now requires Silverstripe 6 only.

- Replace `silverstripe/framework: ^4.0 || ^5.0` with `^6.0`. SS4 and SS5 are no longer supported.
- Add `silverstripe/cms: ^6.0`. The module uses `Page` and `PageController`, so the CMS is now an explicit dependency.
- Change these dependencies from `5.x-dev` to `dev-main`:
  - `sunnysideup/table_filter_sort`
  - `sunnysideup/title_dataobject`
  - `sunnysideup/email_address_database_field`

**🚨 CRITICAL REVIEW REQUIRED: the three `sunnysideup/*` dependencies are on `dev-main`. Confirm each one is SS6 compatible, then pin them to tagged releases before going to production. Your project also needs `minimum-stability: dev` (or an inline `@dev` constraint) to install them.**

## Configuration

⚠️ **BREAKING CHANGE:** the legacy class name remapping config now targets a different class.

- In `_config/database.legacy.yml`, replace the config key `SilverStripe\ORM\DatabaseAdmin` with `SilverStripe\Dev\Command\DbBuild`.
- If you override `classname_value_remapping` in your own project config, change that key as well. Otherwise `dev/build` won't remap the old `Contact*` class names in existing data.
- The remapping values are unchanged (`Contact`, `ContactCategory`, `ContactLocation`, `ContactListPage`, `ContactListPageController` and `ContactModelAdmin` map to their namespaced classes).

**🚨 CRITICAL REVIEW REQUIRED: a duplicate `database.legacy.yml` was added in the module root, outside `_config/`. Silverstripe does not load it. It duplicates `_config/database.legacy.yml`, so delete it.**

## Page type: `ContactListPage`

- Replace the `$icon` value `contact_list/images/treeicons/ContactListPage` with `sunnysideup/contact_list: client/images/treeicons/ContactListPage-file.gif`. This is the vendor-module resource syntax that SS6 requires. The old path did not exist.

**🚨 CRITICAL REVIEW REQUIRED: the new icon path assumes the `client/images` directory is exposed through `extra.expose` in `composer.json`. Run `composer vendor-expose` and check that the tree icon shows in the CMS. If the file is missing, the CMS shows a broken icon.**

## Follow-up checklist

1. Run `composer update`, then `composer vendor-expose`.
2. Run `dev/build?flush=all`.
3. Check the Contact admin and `ContactListPage` in the CMS, including the tree icon.
4. Pin the `dev-main` dependencies to tagged releases.
5. Delete the root `database.legacy.yml`.
