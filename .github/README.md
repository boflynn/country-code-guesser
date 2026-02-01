# Country Code Guesser

This is a simple one-page app (not Single Page Application) where the player
guesses the country code, ala Wordle. This is for my son who is obsessive about
things in all the best ways.

This was written purely using Claude AI, with Sonnet 4.5. The country information
was pulled from [https://github.com/wikimedia/limn-data/blob/master/geo/country-codes.json](limn-data/geo/country-codes.json), the first source I ran across.

This following prompt handled 98% of the solution, with a few UI tweaks and a
refactor to the new data source at the end.

---

# country-code-guesser

I want to make a web game called "country-code-guesser". It will be similar to Wordle, except the player will be trying to guess a random country code for the day instead of a word.

Key features:
1. Easily configurable number of guesses, along with an unlimited option
1. Ability to switch between different country code styles which differ in length, including but not limited to:
   - ISO 3166-1 alpha-2
   - ISO 3166-1 alpha-3
   - FIFA member codes
1. Easily able to add new country code styles
1. Minimize 3rd party dependencies, but use while appropriate
1. Attractive, modern styling
1. A light and dark mode would be nice
   - Both an explicit toggle as well as automatically detecting based on player's desktop settings

Rules of the game:
1. This is redundant if you already know the rules for Wordle, but I will spell it out in case
1. The player will see a screen with a grid of boxes:
   - Rows for the configured number of guesses
   - Columns for the length of the country code being guessed
1. When the player types, it fills in the boxes for the current guess
   - If they continue to type once the boxes are full, do not overwrite the final box; instead do nothing
   - Support backspace to delete the previous letter
1. When the player hits enter, they submit their guess. The guess is judged on the following:
   - If the letter is not anywhere in the country code, shade the box light gray
   - If the letter is anywhere in the country code, but in the wrong location, shade the box yellow
   - If the letter is any in the country code and in the right location, shade the box green
1. Once a guess is submitted, it is locked and the player moves onto the next row
1. Once the user enters the correct code:
   - Show some sort of congratulations
   - Lock the UI, i.e. no more guessing
