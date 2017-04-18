# Problem

Render stats in a series with supplementary text.

https://www.washingtonpost.com/sports/nationals/ryan-zimmerman-returns-as-nationals-top-marlins-for-90th-win-3-2/2014/09/20/ff3a05b8-40ff-11e4-9587-5dafd96295f0_story.html?utm_term=.bc80951132c7


# Example

```
{
  "_id": "AAAAAAAAAAABCDEFGH",
  "type": "statistic_boxes",

  "direction": "vertical",

  "citation": {
    "type": "text",
    "content": "Source: The Washington Post"
  },

  "boxes":
  [
    {
      "label": {
        "type": "text",
        "content": "Up to July 31"
      },
      "statistic": {
        "type": "text",
        "content": "64-41"
      },
      "description": {
        "type":"text",
        "content": "Cespedes Trade"
      },
      "detail": {
        "type": "text",
        "content": "Oakland’s record on the day the Athletics swapped slugger Yoenis Cespedes for pitcher Jon Lester. The A’s were a game ahead o f the Angels in the AL West"
      }
    },
    {
      "label": {
        "type": "text",
        "content": "After July 31",
      },
      "statistic": {
        "type": "text",
        "content": "18-28"
      },
      "description": {
        "type":"text",
        "content": "A's is for awful"
      },
      "detail": {
        "type": "text",
        "content": "Oakland’s record from Aug. 1 through Friday, after which the Athletics trailed the Angels by 10.5 games"
      },
      {
      "label": {
        "type": "text",
        "content": "Oakland's Ops",
      },
      "statistic": {
        "type": "text",
        "content": ".615"
      },
      "description": {
        "type":"text",
        "content": "Bats in a slump"
      },
      "detail": {
        "type": "text",
        "content": "Oakland’s OPS over the past 30 days, the lowest in the American League"
      },
    {
      "label": {
        "type": "text",
        "content": "Derek Jeter Ops",
      },
      "statistic": {
        "type": "text",
        "content": ".606"
      },
      "description": {
        "type":"text",
        "content": "Final season struggle"
      },
      "detail": {
        "type": "text",
        "content": "OPS for Yankees SS Derek Jeter. Only one American League player with enough plate appearances to qualify for the batting title — Houston’s Matt Dominguez — has a lower OPS for the season"
      }
    ]
}
```

# Example 2

```

```