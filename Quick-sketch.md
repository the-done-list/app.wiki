# Autocomplete

Its really important that autocomplete is smart and makes the job of entering anything super quick and easy.

Use multiple techniques:

### fuzzy matching 

Re-use model from: https://github.com/spion/fuzzy-matcher

### co-occurrence probabilities

For multiple words, probability of completion offer should depend on probability of words to cooccur in the item.
Also, use a large n-gram library - matching bigrams, trigrams and so on should give extra points

### design

One-line textbox at the top. frequently, recently used item grid (2xN like anydo) while the textbox is empty, otherwise full with completion suggestions. Switch to stats display at the bottom that doesn't take up space.

### measure things

* optimize for minimal time from start to successful entry

# Stats

### Repeatable items

For example, "Exercised today" may need to be repeatable for easy access

### Create tag / keyword groups.

Group all items by tags or keyword or a set of related keywords.

### Various views

Stats view - List of groups (or repeatable items) and the number of times they were done in the past <week|month>

(add/remove keyword and or tag filters)

For every group or repeated item, provide:

* Calendar view - like Github's commit calendar, (incl density too)
