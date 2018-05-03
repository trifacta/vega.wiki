{
  "axes": [
    {
      "scale": "x",
      "type": "x"
    },
    {
      "scale": "y",
      "type": "y"
    }
  ],
  "data": [
    {
      "name": "table",
      "values": [
        {
          "col": "data",
          "idx": "Madrid",
          "val": 3295
        },
        {
          "col": "data",
          "idx": "Champions",
          "val": 3033
        },
        {
          "col": "data",
          "idx": "League",
          "val": 2805
        },
        {
          "col": "data",
          "idx": "Real",
          "val": 2667
        },
        {
          "col": "data",
          "idx": "final",
          "val": 1690
        },
        {
          "col": "data",
          "idx": "Bayern",
          "val": 1443
        },
        {
          "col": "data",
          "idx": "\u2019",
          "val": 1195
        },
        {
          "col": "data",
          "idx": "Munich",
          "val": 955
        },
        {
          "col": "data",
          "idx": "2018",
          "val": 898
        },
        {
          "col": "data",
          "idx": "Uefa",
          "val": 646
        },
        {
          "col": "data",
          "idx": "vs",
          "val": 630
        },
        {
          "col": "data",
          "idx": "club",
          "val": 612
        },
        {
          "col": "data",
          "idx": "A",
          "val": 597
        },
        {
          "col": "data",
          "idx": "time",
          "val": 549
        },
        {
          "col": "data",
          "idx": "Liverpool",
          "val": 520
        },
        {
          "col": "data",
          "idx": "handball",
          "val": 478
        },
        {
          "col": "data",
          "idx": "fan",
          "val": 439
        },
        {
          "col": "data",
          "idx": "\ud83d\ude02",
          "val": 434
        },
        {
          "col": "data",
          "idx": "This",
          "val": 411
        },
        {
          "col": "data",
          "idx": "consecutive",
          "val": 382
        }
      ]
    },
    {
      "name": "stats",
      "source": "table",
      "transform": [
        {
          "keys": [
            "data.idx"
          ],
          "type": "facet"
        },
        {
          "type": "stats",
          "value": "data.val"
        }
      ]
    }
  ],
  "height": 500,
  "legends": [],
  "marks": [
    {
      "from": {
        "data": "table",
        "transform": [
          {
            "keys": [
              "data.col"
            ],
            "type": "facet"
          },
          {
            "height": "data.val",
            "point": "data.idx",
            "type": "stack"
          }
        ]
      },
      "marks": [
        {
          "properties": {
            "enter": {
              "fill": {
                "field": "data.col",
                "scale": "color"
              },
              "width": {
                "band": true,
                "offset": -1,
                "scale": "x"
              },
              "x": {
                "field": "data.idx",
                "scale": "x"
              },
              "y": {
                "field": "y",
                "scale": "y"
              },
              "y2": {
                "field": "y2",
                "scale": "y"
              }
            }
          },
          "type": "rect"
        }
      ],
      "type": "group"
    }
  ],
  "padding": "auto",
  "scales": [
    {
      "domain": {
        "data": "table",
        "field": "data.idx"
      },
      "name": "x",
      "range": "width",
      "type": "ordinal",
      "zero": false
    },
    {
      "domain": {
        "data": "stats",
        "field": "sum"
      },
      "name": "y",
      "nice": true,
      "range": "height"
    },
    {
      "domain": {
        "data": "table",
        "field": "data.col"
      },
      "name": "color",
      "range": "category20",
      "type": "ordinal"
    }
  ],
  "width": 960
}