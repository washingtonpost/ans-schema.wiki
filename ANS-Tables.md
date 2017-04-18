# Problem

Users want to display data tables in an article.  They need to add borders on rows or columns, a citation, and align data in cells.

https://www.washingtonpost.com/lifestyle/kidspost/who-deserves-a-shot-at-the-nba-all-star-game/2017/01/25/c9995306-de5e-11e6-918c-99ede3c8cafa_story.html

https://www.washingtonpost.com/news/capital-weather-gang/wp/2017/03/02/does-a-record-warm-winter-mean-a-super-hot-summer-in-d-c/

# Proposal

A new (new) tables format that includes row/column settings and a citation, and models cells as text elements (rather than strings.)



# Example 

```
{
  "type": "story",
  "version": "0.5.9",
  "content_elements": [
    {
      "type": "table",

      "title": {
        "type": "text",
        "content": "My Awesome Table"
      },

      "citation": {
        "type": "text",
        "content": "Source: The Washington Post"
      },

      "credits": {
        "by": [{
          "type": "author",
          "name": "Angela Wong"
        }]
      },

      "columns": [
        {
          "text_alignment": "left",
          "borders": [ "right" ],

          "title": {
            "type": "text",
            "content": "Men"
          }
        },
        {
          "text_alignment": "right",

          "title": {
            "type": "text",
            "content": "Women"
          }

        }
      ],


      "rows": [
        {
          "title": {
            "type": "text",
            "content": "2000"
          },

          "borders": [ "bottom" ],

          "cells": [
            {
              "cell_content": {
                "type": "text",
                "content": "$19.44"
              }
            },
            {
              "cell_content": {
                "type": "text",
                "content": "$15.22"
              }
            }
          ]
        },

        {

          "title": {
            "type": "text",
            "content": "2007"
          },

          "cells": [
            {
              "cell_content": {
                "type": "text",
                "content": "$19.45"
              }
            },
            {
              "cell_content": {
                "type": "text",
                "content": "$15.90"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

