# SVG Icons

GeoBlacklight shows small SVG icons beside some values. In GeoBlacklight 5, these appear in the
header of each search result and record for its resource class, provider and access rights, and
in the Provider and Access facets. You can add icons of your own, such as a logo for your
institution, and replace any of GeoBlacklight's.

!!! note "GeoBlacklight 4 worked differently"

    In GeoBlacklight 4, an icon was an SVG file in `app/assets/images/blacklight/`, rendered with
    `blacklight_icon`. GeoBlacklight 5 and later no longer read that directory, so icons added
    that way stop appearing. If you are upgrading, see
    [Icons of your own](upgrade_version_5_0.md#icons-of-your-own) in the upgrade guide.

## How GeoBlacklight finds an icon

Every icon is a small Ruby class, a [ViewComponent](https://viewcomponent.org/) with the SVG markup
inside it. To find the icon for a value, such as a provider called `UMass Amherst`, GeoBlacklight
turns the value into an icon name, in lower case with dashes: `umass-amherst`. It then looks for a
class named after it, `Blacklight::Icons::UmassAmherstComponent`. If there is no such class, it
shows nothing in the icon's place, and raises no error.

In GeoBlacklight 5, the `ICON_MAPPING` setting in `config/settings.yml` can point one icon name at
another. GeoBlacklight uses it to map short names such as `wisconsin` to
`university-of-wisconsin-madison`.

## Add an icon

Create the class in your application's `app/components/blacklight/icons/` directory, with a file
name to match. Paste your SVG markup in place of the example `<svg>` element below, and give it
the `<title>` line:

`app/components/blacklight/icons/umass_amherst_component.rb`

```ruby
module Blacklight
  module Icons
    class UmassAmherstComponent < Blacklight::Icons::IconComponent
      def svg
        <<~SVG
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
            <title>#{title}</title>
            <path d="..."/>
          </svg>
        SVG
      end

      def title
        t("blacklight.icon.#{name}")
      end
    end
  end
end
```

This is how GeoBlacklight's own icons are written, so
[any of them](https://github.com/geoblacklight/geoblacklight/tree/release-5.x/app/components/blacklight/icons)
makes a good example.

Then describe the icon in your locale file, under its icon name. This text becomes the SVG's
`<title>`, which screen readers announce, and which GeoBlacklight 5 also shows as a tooltip:

`config/locales/geoblacklight.en.yml`

```yaml
en:
  blacklight:
    icon:
      umass-amherst: University of Massachusetts Amherst
```

GeoBlacklight uses your icon wherever the matching value appears. To show it in a template of
your own, use the `geoblacklight_icon` helper, with either the icon name or the original value:

```erb
<%= geoblacklight_icon("umass-amherst") %>
```

Inside a component, call it as `helpers.geoblacklight_icon`.

## Replace one of GeoBlacklight's icons

Create a class with the same name as GeoBlacklight's, in the same directory of your application,
following the steps above. Rails loads your application's class instead of the one in the
GeoBlacklight gem. To find the name of an icon, look through
[GeoBlacklight's icon components](https://github.com/geoblacklight/geoblacklight/tree/release-5.x/app/components/blacklight/icons).

## GeoBlacklight 6

Provider-specific icons were removed in GeoBlacklight 6, and the `ICON_MAPPING` setting is gone. This
was done so that GeoBlacklight's codebase didn't have to change anytime a new institution published
records to OpenGeoMetadata, and so that providers that were not institutions (like government entities)
didn't all need their own provider logos.

Otherwise, icons work the same way in GeoBlacklight 6 as they did in GeoBlacklight 5. You can still add
your own, including an institutional logo, and use them wherever GeoBlacklight looks for an icon.
