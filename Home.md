## This is both a documentation and personal note page for this project
### Setup
ReactJS, created using npm create-react-app.
Uses [Semantic-UI](https://semantic-ui.com/)

### Functionality
* Search - implemented
  * by hero name, creator name, series title and comic title.
  * search by story not implemented due to some overlap with series (but I may be wrong)
  * search results are grouped by character, creator, series, and comic if any appear
  * Restrictions: Marvel API calls only allows parameters with exact name/title or strings starting with. Need to find some way for better search that can get from any part of the name/title
* Thumbnails - implemented
  * The search results are shown in thumbnail
  * Not clickable
* Pagination - not implemented
  * potentially using npm react-Paginate
  * Current default result limit is 20 per individual call (which means max 20 results from each result group), so there wasn't a need to pagination yet
  * TODO: add a 'more' link so that the API call can go for the rest of the result (if any) instead of calling everything straight away
* Sorting - not implemented
  * TODO: By name? Publish date? Character creation date? Comic date?

