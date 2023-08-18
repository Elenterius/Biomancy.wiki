# Recipes
## Minecraft Ingredient Object
### Item
```json
{
    "item": "minecraft:golden_carrot"
}
```
### Tag
```json
{
    "tag": "forge:eggs"
}
```

## Decomposer
```
type: biomancy:decomposing
input: 1 ingredient
outputs: max 6 results
```

### Structure
```json
{
  "type": "biomancy:decomposing",
  "input": {
    "ingredient": <object (minecraft ingredient)>
  },
  "outputs": [
    {
      "result": {
        "count_range": <object (count range)>,
        "item": <string (registry-key)>
      }
    }
  ],
  "time": <int (ticks)>
}
```

### Example
```json
{
  "type": "biomancy:decomposing",
  "input": {
    "count": 1,
    "ingredient": {
      "item": "minecraft:chicken"
    }
  },
  "outputs": [
    {
      "result": {
        "count_range": {
          "type": "constant",
          "value": 4
        },
        "item": "biomancy:flesh_bits"
      }
    },
    {
      "result": {
        "count_range": {
          "type": "uniform",
          "max": 4,
          "min": 2
        },
        "item": "biomancy:bone_fragments"
      }
    },
    {
      "result": {
        "count_range": {
          "type": "binomial",
          "n": 5,
          "p": 0.75
        },
        "item": "biomancy:elastic_fibers"
      }
    }
  ],
  "time": 202
}
```

## Count Range Types
### Constant
```json
"type": "constant",
"value": <int>
```
### Uniform Distribution
- min and max values are inclusive
```json
"type": "uniform",
"min": <int>,
"max": <int>
```
### Binomial Distribution
```json
"type": "binomial",
"n": <int>,
"p": <float>
```