Welcome to the PlantBase wiki!

### The great problem of search highlighting
After the update in which pages are loaded with postPageLoader.js script, element highlighting was proven to be quite erroneous. The element highlighting functions were called from other scripts, but since the button was of type submit button, the page always reloaded itself, calling document on ready function for that page and diminishing the effect of animation. The solution was to change the button type to `button `from `submit`:
```html
<form class="form-inline my-2 my-lg-0">
        <input class="form-control mr-sm-2" type="search" placeholder="Search" aria-label="Search" id="searchField">
        <button class="btn btn-outline-success my-2 my-sm-0" type="button" id="submitButton">Search</button>
      </form>
```
