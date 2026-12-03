---
hide:
  - toc
  - navigation
---

# How to submit to the Showcase:

!!! info

    To add your instance of GeoBlacklight to the Showcase, you will need the following:

    * 	title
    * 	thumbnail image
    * 	description
    * 	site link
    *   code repository link, such as GitHub (optional)

## Option A: Ask a GeoBlacklight community member to edit this site

1. [Create a new issue on GitHub here.](https://github.com/geoblacklight/geoblacklight.github.io/issues)
1. Include the title, description and GeoBlacklight site link in the body of the issue
1. Upload an image to the issue that shows your homepage
1. Include the label "showcase"
1. Someone from the community will pick up the issue and add your instance to this site. It may be helpful to make a comment in Slack to make sure we are aware of the request.

## Option B: Update files and create a pull request in GitHub ("DIY" option)

1. Clone this site to your desktop and install [Zensical](https://zensical.org/) by following the local development instructions in the GitHub readme file: [https://github.com/geoblacklight/geoblacklight.github.io](https://github.com/geoblacklight/geoblacklight.github.io).
1. Make a new branch.
1. Navigate to this folder: `docs/showcase/`.
1. Add your image to the showcase folder (jpg or png).
1. Open `docs/showcase/index.md`.
1. Create a new entry by copying and pasting the following template into the index.md file, between two existing `<li>...</li>` entries inside the `<ul>`. The Showcase list is written in HTML, so indentation doesn't matter, but Markdown formatting won't work inside it: write any links in the description as `<a href="...">...</a>`. If you don't have a code repository to share, delete the line with the GitHub link.

    !!! tip "Tips"

        - There is a copy button at the top right of the code block.
        - Click on the text "example" to see a sample entry.

    === "template"

        ``` html
        <li>
          <img class="thumbnail" alt="" src="YOUR-IMAGE-FILE-NAME.JPG or .PNG" />
          <p class="title"><a href="LINK-TO-YOUR-SITE">TITLE-OF-YOUR-SITE</a></p>
          <p>DESCRIPTION</p>
          <p class="repo-link"><a href="https://github.com/LINK-TO-YOUR-CODE-REPO">https://github.com/LINK-TO-YOUR-CODE-REPO</a></p>
        </li>
        ```

    === "example"

        ``` html
        <li>
          <img class="thumbnail" alt="" src="btaa-geoportal.png" />
          <p class="title"><a href="https://geo.btaa.org">Big Ten Academic Alliance Geoportal</a></p>
          <p>The Big Ten Academic Alliance Geoportal aggregates metadata from 14 institutions providing a single place to find and use aerial imagery, geospatial data, and scanned maps from multiple GIS data clearinghouses and library catalogs.</p>
          <p class="repo-link"><a href="https://github.com/geobtaa/geoportal">https://github.com/geobtaa/geoportal</a></p>
        </li>
        ```

1. Replace all of the placeholder text and values with your own. (The text you need to replace in the template is in ALL CAPS so that you can differentiate it. Don't use ALL CAPS for your own text.)
1. Alphabetize your entry by title so that it appears on the Showcase page in a predictable location.
1. Preview your changes locally with the `zensical serve` command ([see the readme for instructions](https://github.com/geoblacklight/geoblacklight.github.io/)).
1. Commit your changes to the GitHub branch.
1. Publish your branch.
1. Open a pull request to the Main branch.
1. Someone from the community will review and/or merge your submission.
