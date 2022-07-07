While some cleanup is needed, this is the source tree and descriptions that might help get someone up to speed.
```
public/
├── assets
│   ├── css
│   │   ├── index.css --- used in admin.html and listen.html
│   │   └── index2.css --- used in index.html and saved.html
│   ├── images
│   │   ├── ...
│   └── js
│       ├── Slider.js --- Utility slider
│       ├── admin.js  --- Code for admin page
│       ├── aws.js --- Unused
│       ├── checkbox.js --- Utility checkbox 
│       ├── listen.js  --- Code for listen page
│       ├── modal.js --- Utility modal
│       ├── pWord.js --- Utility for captcha
│       └── record.js --- Code for recording on the homepage
├── index.html --- Homepage, uses /assets/js/record.js 
├── admin.html --- Admin tools for moderation, uses /assets/js/admin.js 
├── listen.html --- Listen to Stories, uses /assets/js/listen.js
└── saved.html --- Submmitted confirmation, linked from index.html
index.js --- URL Routing / API, eg: /insert or /record
package.json --- npm dependencies
...
```