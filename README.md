# Last-call-kitchen
# Restefest (formerly Last Call Kitchen)

*Use it before you lose it.* "Restefest" is Norwegian for "leftover party".

Enter the food you have, and get one recipe that favours what is about to expire.

## Features
- Add and remove ingredients, with an optional use-by date.
- Tick "expiring" to mark something as urgent.
- Food with 0 to 3 days left counts as urgent automatically.
- Expired food is marked and not used to pick recipes.
- One recipe at a time, showing what you have and what is missing.
- Recognises some variations, such as "egg" and "brown rice".
- Your list is saved in the browser.
- Refuses to add the same ingredient twice.

## How to use it
1. Open `last-call-kitchen.html` in a web browser.
2. Type an ingredient, pick a date if you have one, and press **Add**.
3. Press **Call my order**.

## How a recipe is chosen
- Each urgent ingredient a recipe uses: 5 points.
- Each other ingredient you have: 1 point.
- The highest score wins. Ties are picked at random.

## Recipes (12)
Spinach feta omelette, Fried rice, Tomato pasta, Banana pancakes, Grilled cheese,
Potato soup, Veggie stir-fry, Yogurt parfait, French toast, Chicken wraps,
Avocado toast, Pasta salad.

## Built with
Plain HTML, CSS and JavaScript in one file. No frameworks, backend or API keys.
Data is saved with `localStorage`. Fonts come from Google Fonts.

## Where things are in the code
- `recipes`: the recipe list. Add new ones here.
- `aliases`: other names for ingredients.
- `render`: draws your ingredient list.
- `daysLeft`: counts days until the use-by date.
- `showRecipe`: scores and shows a recipe.
- `<style>`: colours, fonts and layout.

## Known limits
- Norwegian words such as "melk" are not recognised.
- Names must match a recipe or an alias.
- Ingredients and dates cannot be edited; remove and add again.
- The list does not update by itself at midnight; refresh the page.
- Each device and browser has its own list.

## Progress
- [x] Version 1: ingredients, recipes and saving.
- [x] Ingredient name variations.
- [x] Use-by dates that affect recipes.
- [x] New name and modern design.
- [ ] Put it online with GitHub Pages.
- [ ] Let a friend and my career advisor try it.

## Next step
Copy the app file, name the copy `index.html`, upload it to a public GitHub
repository, and turn on GitHub Pages (Settings, then Pages).

## Later
- "X days left" next to each ingredient.
- Norwegian ingredient names.
- More recipes (aim for 40).
- Quick-add buttons for common food.
- Shopping list for missing ingredients.
- Quick or vegetarian filter.
- Expo version for phones.
- AI photo scan of the fridge.

## How it was made
Built with AI help. I added features with guidance, fixed bugs and tested it,
and I am still learning how all the code works.
