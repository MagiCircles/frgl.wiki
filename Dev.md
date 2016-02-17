Setup a new site
==

- Pick a short name for your site such as `sukutomo` or `frgl` or `circles`
- Edit the `SITE` variable in `settings.py` with the site name
- Decide the pages available in the site using `web/urls_SITE.py` (replace SITE with the site name)
- Create the models in `web/models_SITE.py` (replace SITE with the site name)
- Create the folder `web/static/js/SITE/`, the file `main.js` inside it as well as the javascript files for the pages that require them (example `songs.js` or `cards.js`)

#### Models

Models already available for all sites are:
- UserLink

Models that have to be provided for all sites:
- UserPreferences (inherits from _UserPreferences)
- Account (inherits from _Account)
- Activity (inherits from _Activity)

Optional models (if views are in urls):
- Card
- Character
- OwnedCard
- Song
- Event

###### Additional views

- Create `web/views_SITE.py`


Javascript
==

### Loaded in all pages

- Page wrapper with right side bar: toggler
- `formloaders`: On form submit, show a loader instead of the button
- Dismiss all the popovers on click outside

### Javascript tools

- `freeModal(title, body, buttons)`
- **Pagination**: `pagination(nextPageUrl, newPageParameters, newPageCallback)` or `paginationOnClick(buttonId, nextPageUrl, newPageParameters, newPageCallback)`
- `reloadDisqus`: Reload the disqus comments count
- `hidePopovers`: Hide all the opened popovers
- `genericAjaxError`: Use as the error callback in jQuery ajax calls
- `updateActivities`: Handle actions on activities view

### iTunes button preview

- Model for song must contain `itunes_id` as an integer.
- Template for song element must have a `song` class and contain a `a[href=#play]` button
- Call either `loadAlliTunesData(successCallback, errorCallback)` to load all the songs or `loadiTunesData(song, successCallback, errorCallback)` to load a single song.

