# Micro Toolbar

A lightweight Drupal administration toolbar with icons and labels or an
icon-only display mode. Requires Drupal 11.1 or later within Drupal 11, or
Drupal 12.

## Installation

Run these commands from your Drupal project's root directory:

```bash
composer config repositories.micro-toolbar vcs https://github.com/DimaSuharchuk/Micro-toolbar
composer require dimasuharchuk/micro-toolbar:^1.0
vendor/bin/drush en micro_toolbar -y
```

The repository configuration is unnecessary once the package is available on
Packagist. Your project must use `composer/installers` with a Drupal module
installation path, as standard Drupal Composer projects do.

Grant the **Access Micro Toolbar** permission to the appropriate roles at
`/admin/people/permissions`. The toolbar is only displayed to authenticated
users with this permission, and menu links respect their individual access
requirements.

Choose **Icons and labels** or **Icons only** at
`/admin/config/user-interface/micro-toolbar`. Display preferences use Drupal's
State API and are not included in configuration exports.

## Providing icons

On Drupal 11.1+, Micro Toolbar reads the same `options.icon` structure as core
Navigation. Define a standard core Icon API pack in `MODULE.icons.yml`, then
reference it from `MODULE.links.menu.yml`:

```yaml
example.admin:
  title: Example
  parent: system.admin
  route_name: example.dashboard
  options:
    icon:
      pack_id: example
      icon_id: dashboard
      settings:
        size: 18
```

The pack belongs to the providing module or theme, not Micro Toolbar. Its
libraries bubble through Drupal's render API. Keep icons decorative and
non-interactive; the menu title provides the accessible link name. Icon packs
can use SVG, images, or other renderers supported by core Icon API. Core still
marks Icon API experimental, so check integration when upgrading Drupal.

Missing packs/icons fall back to the built-in icon for known routes, or the grid icon for other links. Full icon
support requires both pack_id and icon_id. Navigation-specific default pack
names and navigation-only alter hooks are not inferred or invoked.

## License

MIT. See [LICENSE](LICENSE).
