# Changelog

## 1.1.2

* Form Section: new **Form card text colors** in the Style tab, so the form can have dark text on a light card while the rest of the section uses light text on a photo.
* Form Section: new **Image or video** settings to show an image, or a YouTube or Vimeo video, next to the form, below or above the check list. Off by default.
* New property status **Let agreed**, with its own label and badge. These homes stay in the Rent results, and the mortgage calculator is hidden on them when **Hide on rental properties** is on. In an existing Properties table, add the option **Let agreed** (internal name `let_agreed`) to the `status` column.
* Fixed: a status you add yourself now shows its label from HubDB instead of its internal name.

## 1.1.1

* Blog posts: new **Banner under posts** setting in **Theme settings › Blog**. Use a different banner on each post (default), one shared banner on all posts, or hide it. See [Blog](../pages/blog.md#blog-post).
* Fixed: the **Card background** color in the Call to Action Banner now applies to the card.

## 1.1.0

* New optional `hidden` column in the Properties table: tick it to take a home off the website without deleting it. See [Hiding a property](../getting-started/hubdb.md#hiding-a-property).
* Property Details: new **Hidden property notice** fields for the message shown on a hidden home's page.
* The Properties CSV and JSON templates include the new column.
* Neighborhood Tiles: optional **Search box** above the tiles that filters the areas as visitors type. On by default in the Neighborhoods template.
* Neighborhoods table: optional `photo_2` … `photo_4` columns, shown under the map on the area guide with a lightbox. Without them the map stays in view while visitors scroll the text.
* Homes now match an area by its full name, the name without a bracketed part (`Kelham Island` for `Kelham Island (S3)`) or its page path, ignoring capitals and extra spaces. See [Linking homes to areas](../getting-started/hubdb.md#linking-homes-to-areas).
* The Neighborhoods CSV and JSON templates include the new photo columns.
* Fixed: on the agents, neighborhoods and listings pages, card links now use the page's own address, so they work when these pages aren't at /agents, /neighborhoods or /listings.

## 1.0.0

First release.

* 5 home page designs: agency, single agent, luxury, commercial and new development
* Property listings with search, filters and sorting, and property pages from HubDB
* Agents and neighborhoods with profile and guide pages from HubDB
* Sell your home, About and Contact templates
* Blog listing and blog post templates
* 11 system page templates
* 24 modules plus the site header and footer
* 12 ready-made sections
* Section style and Custom styles on every module
* HubDB CSV templates with demo content
