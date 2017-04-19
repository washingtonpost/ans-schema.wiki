# Problem

Talking to publishing support, it seems as though the most often use case for tables was when doing a "basic data chart."  Estimated usage is 1-2 times a week throughout the entire newsroom. The following are some recent examples:

https://www.washingtonpost.com/lifestyle/kidspost/who-deserves-a-shot-at-the-nba-all-star-game/2017/01/25/c9995306-de5e-11e6-918c-99ede3c8cafa_story.html

https://www.washingtonpost.com/news/capital-weather-gang/wp/2017/03/02/does-a-record-warm-winter-mean-a-super-hot-summer-in-d-c/

Ellipsis needs to create data charts like these within an article. They need to add borders on rows or columns, a citation, and align data in cells.  Rows and columns can may or may not be titled.  

The newsroom also uses Methode/HTML tables for other purposes via templates -- notably timelines and bar charts. These are used less often and are each tied to specific template. For Ellipsis and ANS purposes, they should be considered a separate use case. See [ANS Stat Boxes](https://github.com/washingtonpost/ans-schema/wiki/ANS-Stat-Boxes).

The following proposal deals specifically with the use case of creating a basic data chart.

# Proposal

A new (new) tables format that includes row/column settings and a citation, and models cells as text elements (rather than strings.)

## Title

An ANS `text` element.

## Citation

An ANS `text` element, identical to a `citation` on the new `quote` element.  Intended to indicate the source of the data.

## Credits

An ANS credits object, can denormalize authors from author service. Intended to indicate the person who created this specific chart.

## No width/height/sizing options

Explicit sizing options are deliberately not included. (This can mostly be controlled with CSS.)

## Explicitly Defined Columns - `columns`

Data columns should be explicitly defined in the `columns` attribute. The following attributes can be set:

* `_id` Automatically-generated.
* `text_alignment` can be optionally set and applies to the entire column.  
* `title` text element can be optionally supplied here which can function as a table header for a column.  **If at least one column has a title than a header row containing the title should be added to the table. Otherwise it should be omitted.**
* `borders` an array of strings with the possible values `"left"` and `"right"`

## Explicitly Defined Rows - `rows`

* `_id` Automatically-generated.
* `title` text element can be optionally supplied here which can function as a table header for a row.  **If at least one row has a title then a header column containing the title should be added to the table. Otherwise it should be omitted.**
* `borders` an array of strings with the possible values `"left"` and `"right"`
* `cells` an array of cell objects. 

## Cells

Currently these objects have just two properties:

* `_id` - Automatically-generated
* `cell_content` - currently this object can only be an ANS `text` element. 

# Example 

```
{
  "type": "story",
  "version": "0.5.9",
  "content_elements": [
    {
      "type": "chart",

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
          "_id": "AAAAAAAAAAAAAAAAAAAAAA",
          "text_alignment": "left",
          "borders": [ "right" ],

          "title": {
            "type": "text",
            "content": "Men"
          }
        },
        {
          "_id": "AAAAAAAAAAAAAAAAAAAAAB",
          "text_alignment": "right",

          "title": {
            "type": "text",
            "content": "Women"
          }

        }
      ],


      "rows": [
        {
          "_id": "AAAAAAAAAAAAAAAAC",
          "title": {
            "type": "text",
            "content": "2000"
          },

          "borders": [ "bottom" ],

          "cells": [
            {
              "_id": "AAAAAAAAAAAAAAAACA",
              "cell_content": {
                "type": "text",
                "content": "$19.44"
              }
            },
            {
              "_id": "AAAAAAAAAAAAAAAACB",
              "cell_content": {
                "type": "text",
                "content": "$15.22"
              }
            }
          ]
        },

        {

          "_id": "AAAAAAAAAAAAAAAAD",

          "title": {
            "type": "text",
            "content": "2007"
          },

          "cells": [
            {
              "_id": "AAAAAAAAAAAAAAAADA",
 
              "cell_content": {
                "type": "text",
                "content": "$19.45"
              }
            },
            {
              "_id": "AAAAAAAAAAAAAAAADB",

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

