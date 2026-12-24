# trellis-acorn-deploy

[![GitHub tag](https://img.shields.io/github/tag/ItinerisLtd/trellis-acorn-deploy.svg)](https://github.com/ItinerisLtd/trellis-acorn-deploy/tags)
[![license](https://img.shields.io/github/license/ItinerisLtd/trellis-acorn-deploy.svg)](https://github.com/ItinerisLtd/trellis-acorn-deploy/blob/main/LICENSE)

Keep [Acorn](https://roots.io/acorn/) storage outside the web root, and run `wp acorn optimize`, when [Trellis](https://github.com/roots/trellis) deploys [Bedrock](https://github.com/roots/bedrock).

## The problem

By default Acorn writes its storage to `web/app/cache/acorn`, which is inside the web root.
The compiled Blade views there are PHP files, so on many servers a direct request for one runs it.

## What this role does

1. Adds `ACORN_STORAGE_PATH` to the release `.env`, so Acorn stores its files in `storage/acorn` in the release root.
2. Creates the cache, session, view and log directories there, because Acorn creates them only at its default path.
   They are private to the deploy user and group, because the cached config holds secrets from the `.env`.
3. Runs `wp acorn optimize` near the end of each deploy, if WordPress is installed.
   This caches the config, events, routes and views.
   It also caches data for installed packages that support it, such as ACF Composer's fields and Blade Icons' icons.
   No extra setup is needed, but if you use ACF Composer, read [Before you enable it](#before-you-enable-it) first.

## Requirements

- Trellis [1.0.2](https://github.com/roots/trellis/releases/tag/1.0.2) (March 2019) or later.
  Older versions can alter secrets that contain template characters when this role adds to the `.env`.
- The `wp_installed` fact, set by Trellis's own `roles/deploy/hooks/finalize-before.yml`, which must stay in `deploy_finalize_before`
- Bedrock
- Acorn 6, started by the active theme or a plugin.
  Otherwise `wp acorn` does not exist and the deploy fails.
  The active theme needs a `resources/views` directory, because Acorn's view caching fails without it.
  The hooks run for every site in the Trellis project, so each of them needs Acorn.
  Older versions are not supported.
- WP-CLI on the server

## Before you enable it

`wp acorn optimize` also runs `acf:cache` when [ACF Composer](https://github.com/Log1x/acf-composer) is installed.
That stores the field definitions until the next deploy.
Choices built while fields are registered, such as a list of pages or menus, stay as they were at deploy time.

Load those choices in an `acf/load_field` filter, which runs on every request:

```php
add_filter('acf/load_field/name=example_page', function (array $field): array {
    $field['choices'] = wp_list_pluck(get_pages(), 'post_title', 'ID');

    return $field;
});
```

## Installation

Add this role to `galaxy.yml`:

```yaml
# galaxy.yml
- src: itinerisltd.trellis_acorn_deploy
  version: x.x.x # Check for latest version!
```

Or install it directly from GitHub, without Ansible Galaxy:

```yaml
# galaxy.yml
- name: itinerisltd.trellis_acorn_deploy
  src: https://github.com/ItinerisLtd/trellis-acorn-deploy
  scm: git
  version: <commit hash> # x.x.x
```

Use the full commit hash of the [latest release](https://github.com/ItinerisLtd/trellis-acorn-deploy/releases), because a tag can be moved.
Keep the `name` as it is, because the hook paths use it.

Then install it:

```bash
trellis galaxy install
```

## Usage

Add one tasks file to each of three hooks:

```yaml
# group_vars/all/deploy-hooks.yml
# Learn more on https://roots.io/trellis/docs/deployments/#hooks
deploy_build_before:
  - "{{ playbook_dir }}/deploy-hooks/build-before.yml"
  - "{{ playbook_dir }}/vendor/roles/itinerisltd.trellis_acorn_deploy/tasks/site-env.yml"

deploy_build_after:
  - "{{ playbook_dir }}/vendor/roles/itinerisltd.trellis_acorn_deploy/tasks/storage.yml"
  - "{{ playbook_dir }}/roles/deploy/hooks/build-after.yml"
  - "{{ playbook_dir }}/deploy-hooks/build-after.yml"

deploy_finalize_after:
  - "{{ playbook_dir }}/roles/deploy/hooks/finalize-after.yml"
  - "{{ playbook_dir }}/vendor/roles/itinerisltd.trellis_acorn_deploy/tasks/optimize.yml"
```

- Setting a hook replaces the Trellis default list.
  The other entries above are those defaults, so keep them, along with any entries of your own.
- `site-env.yml` must be in `deploy_build_before`, because Trellis writes the `.env` straight after that hook.
- `optimize.yml` goes last, after Trellis flushes the WordPress cache and after your own entries.
- Trellis skips hook files it cannot find, without an error.
  Check the paths, and run `trellis galaxy install` before deploying.
  `storage.yml` stops the deploy if `site-env.yml` did not run.

## Variables

Hooks include the tasks files directly, so this is an optional override set in `group_vars`, not a role default.

| Variable | Default | Description |
| --- | --- | --- |
| `trellis_acorn_deploy_storage_relative_path` | `storage/acorn` | Acorn storage directory, relative to the release root. Keep it outside the web root and outside every `project_shared_children` path. |

Do not share the storage directory, or a parent such as `storage`, between releases.
Trellis replaces shared paths with symlinks after this role creates the directories, and the cached config belongs to one release.

## Check that it works

After a deploy, check the new release on the server.
These paths are relative to the release root, which is the site's `current` directory:

- `.env` contains `ACORN_STORAGE_PATH`.
- Compiled views are in `storage/acorn/framework/views`.
- Nothing is written to `web/app/cache/acorn`.

## Use with trellis_read_only_releases

This is optional, and the role works without it.

[itinerisltd.trellis_read_only_releases](https://github.com/ItinerisLtd/trellis-read-only-releases) makes each release read-only.
`storage.yml` adds the Acorn storage directories to `trellis_read_only_releases_writable_paths`, so they stay writable.
Without that role, nothing reads the variable.

Put `optimize.yml` after the entry that locks the release:

```yaml
deploy_finalize_after:
  - "{{ playbook_dir }}/vendor/roles/itinerisltd.trellis_read_only_releases/tasks/run-hooks-then-lock.yml"
  - "{{ playbook_dir }}/vendor/roles/itinerisltd.trellis_acorn_deploy/tasks/optimize.yml"
```

If optimize fails, the new release is still locked.
Every other finalise-after hook, including Trellis's own, goes in `trellis_read_only_releases_lock_before`.
See that role's README.

## Trellis WordPress Runtime Hardening

With [`wordpress_runtime_hardened`](https://roots.io/trellis/docs/security/#wordpress-runtime-hardening) enabled, PHP does not own the release and can write only to listed paths.
Add the Acorn storage directory to that list.
Setting the list replaces the Trellis default, so keep `shared/uploads`:

```yaml
wordpress_runtime_writable_paths:
  - shared/uploads
  - current/storage/acorn
```

If a site sets its own `runtime_writable_paths`, add the directory there instead.

This role has not been tested with runtime hardening enabled.
Directories that PHP creates there belong to the PHP user, so check that Trellis can still delete old releases.
If you find a problem, please [open an issue](https://github.com/ItinerisLtd/trellis-acorn-deploy/issues/new), or a [pull request](https://github.com/ItinerisLtd/trellis-acorn-deploy/pulls) if you have a solution.

## When optimize fails

- An error such as a Blade view that does not compile fails the deploy.
  The site is already using the new release by then, and later hooks do not run, including cache purges in `deploy_after`.
- Some `acf:cache` errors are reported by ACF Composer but still count as a success.
  The deploy passes and the fields are not cached.

## Multisite

What follows is not a limitation of this role.
It is how config caching works in Acorn and Laravel, as [the Roots team explains](https://github.com/roots/acorn/issues/300#issuecomment-4020394200).
It applies to anyone who runs `wp acorn optimize`.

- The config is cached once per release, as the main site.
  Every subsite that uses Acorn then gets the main site's values from `home_url()`, `get_locale()`, `get_theme_file_path()` and `get_theme_file_uri()`.
  In Acorn's default config, those set the app URL, locale, and view and asset paths.
- ACF choices cached by `acf:cache` are also the main site's.
- Acorn 6.4 separates the file cache for each site, but not the config cache.
- A subsite whose theme does not use Acorn is not affected.

If a subsite needs its own values, either:

- set them at runtime with a filter or hook in the site's own code, such as `acf/load_field` for ACF choices
- evaluate the config files on every request with a custom `LoadConfiguration` class, as shown in [this example](https://github.com/roots/acorn/issues/300#issuecomment-1895962055)

## Limitations

- On ansible-core older than 2.19, do not use `{% raw %}` in a site's `env` values.
  Trellis's vault values are not affected.
- This role sets the `ACORN_STORAGE_PATH` environment variable, but a theme or plugin that sets its own Acorn storage paths overrides it for those paths.
  Check for a `storage` path passed to Acorn's `withPaths()` method where Acorn is booted, usually in `functions.php` of a theme (e.g. Sage).
  Also check for hard-coded paths in your Acorn config files, such as `compiled` in `config/view.php`.

## Testing

```bash
ansible-playbook -i 'localhost,' -c local tests/test.yml
```

## Author Information

[trellis-acorn-deploy](https://github.com/ItinerisLtd/trellis-acorn-deploy) is an [Itineris Limited](https://www.itineris.co.uk/) project created by [Lee Hanbury-Pickett](https://github.com/codepuncher).

Special thanks to [the Roots team](https://roots.io/about/) whose [Trellis](https://github.com/roots/trellis) makes this project possible.

## Feedback

Please submit an [issue](https://github.com/ItinerisLtd/trellis-acorn-deploy/issues/new) with anything you do or do not like, or fork the project and make suggestions.

## License

[trellis-acorn-deploy](https://github.com/ItinerisLtd/trellis-acorn-deploy) is released under the [MIT License](https://opensource.org/licenses/MIT).
