# Immediate

# Future
## Cosmetic
* Green Highlight reward on project show page
* % green bar to have gray section for remaining %
* Commas in $'s
* Clean up border lines

## Feature
* Responsiveness CSS
* Protect route to reward editing
* Project funded and ended features
* Backer count on rewards for project show page
* Additional Featured projects on splash page
* Multi-page project creation interface
* Search dropdown
* Search filtering
* Edit feature for Rewards
* Fix URL messing that goes to blank page for project show, search, category wildcards


## Comments:

Need to add details on your foreign keys.
Also a few suggestions for column names that you may need:
In `items` you will probably need a `price.
In `reviews you may need a `rating`.
In `cart_items` you may need a `quantity` for each item.
In `categories` you may need to rethink your foreign key of `item_id` as many `items` could have the same category.  I think using a `category_id` in `items` may be what you want.
---