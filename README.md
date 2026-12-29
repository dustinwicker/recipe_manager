# Recipe Manager Web App

A web application to browse and view a Google Docs recipe collection. Search or select a recipe to view the full recipe link, quick recipe, pictures, and notes.

The live site is [dustinwicker.github.io/recipe_manager](https://dustinwicker.github.io/recipe_manager).

## Features

- **Searchable picker**: Type or select a recipe from the list at the top of the page
- **Diet filter**: All, Vegan, and Not vegan
- **Vegan badge**: Shown on recipes that are vegan as written
- **Vegan option**: On recipes that have a written swap, selecting it replaces or strikes the unused ingredients
- **Full Recipe**: Button that links to the source recipe
- **Quick Recipe**: Short notes for the recipe, with shopping mode and cooking mode when the quick recipe has an Ingredients heading
- **Pictures and notes**: Shown when the recipe has them
- **Dark mode** and **Keep screen on**

Recipe titles are the names from the Recipes doc. Vegan recipes are marked with a badge, not by putting Vegan at the start of the title. Only Vegan Breakfast Sandwiches and Vegan Recipe Websites still start with Vegan. Some original titles still end with `(Vegan)`.

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set up Google Cloud credentials:**
   - Set the `GOOGLE_SERVICE_ACCOUNT` environment variable to point to your service account JSON file
   - Example: `export GOOGLE_SERVICE_ACCOUNT=/path/to/service-account.json`

3. **Share your documents:**
   - Run `python3 share_document.py` to get your service account email: `self-550@creds-443417.iam.gserviceaccount.com`
   - **Recipes index**: Already shared (ID: `1ZKRBHoqKoQQ7RcnHoNtLtx0O0ae7ZMHF_XF1UUNp2kY`)
   - **Each recipe's Quick Recipe doc**: Share that document with the service account as a Viewer
   - **Older shared Quick Recipe document**: Still used as a fallback (ID: `1BpJj3ECDU2Z_QYcorncs3SbeiKUD_WI_Lj29hnRjI18`)

## Usage

### Start the Web Server

```bash
python3 app.py
```

Then open your browser and go to:
```
http://localhost:5001
```

Flask serves the root `index.html`. `templates/index.html` is not the served page.

**Note:** Port 5001 is used instead of 5000 to avoid conflicts with macOS AirPlay Receiver.

### Get Service Account Email
```bash
python3 share_document.py
```

## Adding a recipe

Add a line to the Recipes index Google Doc:

```
Chicken Breast Recipe Quick_Recipe
Chicken Noodle Soup Recipe Quick_Recipe
Note: from Jack: I didn't make the noodles and used a rotisserie chicken
```

- The title is the text before the first link. A trailing `Recipe` or `Quick_Recipe` marker is dropped.
- Link **Recipe** to the source URL, such as a recipe website or Facebook reel.
- Link **Quick_Recipe** to that recipe's own Google Doc. Share the new doc with the service account, and with the site owner as a writer.
- A linked quick-recipe doc is the copy the site uses. If that doc returns text, it wins over `added_quick_recipes.json`.
- `added_quick_recipes.json` fills a quick recipe only when the linked doc is empty.
- `recipe_urls.json` is a fallback source URL when the index line has no Recipe link.
- `vegan_flags.json` marks recipes that are vegan as written, and stores vegan swaps. The nightly fetch rebuilds `data/recipes.json`, so a vegan flag or swap written only into `recipes.json` is wiped unless it is also in `vegan_flags.json`.

A vegan swap recipe keeps its regular title and does not get a Vegan badge unless it is vegan as written. Selecting **Vegan option** shows the swap and strikes unused ingredients, including a leading amount when that amount belongs to the unused ingredient.

After the docs are updated, fetch and publish:

```bash
GOOGLE_SERVICE_ACCOUNT=/path/to/service-account.json python3 fetch_recipes.py
```

Commit `data/recipes.json`, and any changed `recipe_urls.json`, `added_quick_recipes.json`, or `vegan_flags.json`, then push to `main`. GitHub Pages serves the site from `main`.

The parser extracts:
- Recipe titles
- Full recipe links
- Quick recipes from each linked Quick Recipe doc
- Picture links
- Notes

## Static Site (GitHub Pages)

The static site is at **dustinwicker.github.io/recipe_manager**. Recipes can be refreshed by committing an updated `data/recipes.json` to `main`, or by the daily GitHub Action.

### Setup

1. **Enable GitHub Pages**  
   Repo Settings → Pages → Source: Deploy from branch → branch `main`, folder `/` (root).

2. **Add secret**  
   Settings → Secrets and variables → Actions → add `GOOGLE_SERVICE_ACCOUNT_JSON` with the full service account JSON.

3. **Run workflow**  
   Actions → Refresh Recipes → Run workflow (or wait for the daily 6 AM UTC run).

The workflow runs `fetch_recipes.py` to write `data/recipes.json`, then commits and pushes. The static `index.html` loads recipes from that file.

### URL note

For **dustinwicker.github.io/recipe_manager**, the repo must be named `recipe_manager`. If the repo is `recipe-manager`, the URL will be `dustinwicker.github.io/recipe-manager`.

## Project Structure

```
recipes/
├── app.py                      # Flask web application; serves root index.html
├── index.html                  # Site served by Flask and GitHub Pages
├── fetch_recipes.py            # Fetches recipes → data/recipes.json
├── recipe_parser.py            # Main recipe parser
├── quick_recipe_parser.py      # Older shared Quick Recipe document parser
├── creds.py                    # Google API credentials handler
├── share_document.py           # Helper to get service account email
├── recipe_urls.json            # Fallback recipe URL mappings
├── added_quick_recipes.json    # Fallback quick recipes when a linked doc is empty
├── vegan_flags.json            # Vegan badges and vegan swaps
├── data/
│   └── recipes.json            # Recipes loaded by the site
├── requirements.txt            # Python dependencies
├── .github/workflows/
│   └── refresh-recipes.yml     # Daily recipe refresh
├── templates/
│   └── index.html              # Older Flask template; not the served page
└── README.md                   # This file
```

## How It Works

1. The parser reads the Recipes index and extracts each title, Recipe link, Quick_Recipe link, picture link, and note.
2. Each linked Quick Recipe doc is read for that recipe's short notes. The older shared Quick Recipe document and `added_quick_recipes.json` fill gaps only when needed.
3. `recipe_urls.json` supplies a source URL only when the index line has no Recipe link.
4. `vegan_flags.json` applies vegan badges and vegan swaps.
5. `fetch_recipes.py` writes `data/recipes.json`. The site loads that file.
6. When you select a recipe, the page shows:
   - A Vegan badge, if the recipe is vegan as written
   - A Vegan option, if the recipe has swaps
   - A Full Recipe link
   - The quick recipe, pictures, and notes when available

## License

MIT
