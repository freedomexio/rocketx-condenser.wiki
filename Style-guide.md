## You must make these edits to change the colors of the site.

***
# Configuring files (Easy method)

### Change favicons with your own
* src/app/assets/images/favicons

### Edit manifest to reflect changes
* src/app/assets/static/manifest.json

### Edit colors with the ones you want
* src/app/assets/stylesheets/_variables.scss
  * $color-teal: #59ED3A;
  * $color-teal-light: #59ED3A;
  * $color-teal-dark: #59ED3A;
  * $color-text-teal: #59ED3A;

***

# Configuring files (Harder Method)

### Change favicons with your own
* src/app/assets/images/favicons

### Edit manifest to reflect changes
* src/app/assets/static/manifest.json

### Edit the colors with the ones you want
* $color-teal, $color-teal-light, $color-teal-dark and $color-text-teal

> Fastest way to find and change these is to find and replace using an IDE. 

> Just make sure not to replace the stuff in src/app/assets/stylesheets/_variables.scss

### Header
* src/app/components/modules/MiniHeader.scss // Line 7
* src/app/components/modules/MiniHeader.scss // Line 14
### Login
* src/app/components/modules/LoginForm.scss // Line 35
* src/app/components/modules/LoginForm.scss // Line 36
### Post
* src/app/components/cards/PostFull.scss // Line 190
### App
* src/app/components/App.scss // Line 112
* src/app/components/App.scss // Line 119
* src/app/components/App.scss // Line 142
* src/app/components/App.scss // Line 143
* src/app/components/App.scss // Line 152
### Foundation
* src/app/assets/stylesheets/foundation-overrides.scss // Line 20
* src/app/assets/stylesheets/foundation-overrides.scss // Line 117
* src/app/assets/stylesheets/foundation-overrides.scss // Line 138
### Themes
* src/app/assets/stylesheets/_themes.scss // Line 37
* src/app/assets/stylesheets/_themes.scss // Line 38
* src/app/assets/stylesheets/_themes.scss // Line 54
* src/app/assets/stylesheets/_themes.scss // Line 60
* src/app/assets/stylesheets/_themes.scss // Line 62
* src/app/assets/stylesheets/_themes.scss // Line 64
* src/app/assets/stylesheets/_themes.scss // Line 72
* src/app/assets/stylesheets/_themes.scss // Line 73
* src/app/assets/stylesheets/_themes.scss // Line 89
* src/app/assets/stylesheets/_themes.scss // Line 94
* src/app/assets/stylesheets/_themes.scss // Line 95
* src/app/assets/stylesheets/_themes.scss // Line 97
* src/app/assets/stylesheets/_themes.scss // Line 99
* src/app/assets/stylesheets/_themes.scss // Line 103
* src/app/assets/stylesheets/_themes.scss // Line 275
* src/app/assets/stylesheets/_themes.scss // Line 278
* src/app/assets/stylesheets/_themes.scss // Line 285
* src/app/assets/stylesheets/_themes.scss // Line 326
* src/app/assets/stylesheets/_themes.scss // Line 327
* src/app/assets/stylesheets/_themes.scss // Line 328
### Sort Orders
* src/app/components/elements/SortOrder/styles.scss // Line 18
* src/app/components/elements/SortOrder/styles.scss // Line 20
* src/app/components/elements/SortOrder/styles.scss // Line 24
* src/app/components/elements/SortOrder/styles.scss // Line 26
### Reblog
* src/app/components/elements/Reblog.scss // Line 20
### Loading Indicator
* src/app/components/elements/LoadingIndicator.scss // Line 141
* src/app/components/elements/LoadingIndicator.scss // Line 151
### Voting
* src/app/components/elements/Voting.scss // Line 117
* src/app/components/elements/Voting.scss // Line 322
* src/app/components/elements/Voting.scss // Line 335
### Steem logo
* src/app/components/elements/SteemLogo/styles.scss // Line 9
### Side Panel
* src/app/components/modules/SidePanel/styles.scss // Line 31
* src/app/components/modules/SidePanel/styles.scss // Line 34

## If we missed any let us know!

