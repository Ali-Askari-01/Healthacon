# Food Database

## Sources
| Tag | Source | Use |
|---|---|---|
| PK | "Carb Counting Book – Pakistan" (lifeforachild.org) | primary values |
| EST | Team estimate | mark `verified=false` |
| Later | USDA FoodData Central (public domain), lab or dietitian | verification |

The guide's reuse terms were not found. Cite it, use values as reference
facts, and ask permission before a public release. **No row is verified until
a dietitian signs it.** Portions = carbs ÷ 15, rounded to 0.5.

## Seed list (id · serving · carbs g · source)
| Food | Serving | g | Src |
|---|---|---|---|
| chapati_large | 1 (12 in) | 40 | PK |
| chapati_small | 1 small | 20 | EST |
| tandoori_roti | 1 medium | 15 | PK |
| naan | 1 | 66 | PK |
| paratha | 1 medium | 33 | PK |
| puri | 1 | 28 | PK |
| rice_white | 1 cup | 50 | PK |
| biryani | 1 cup | 27 | PK |
| pulao | 1 cup | 29 | PK |
| matar_pulao | 1 cup | 42 | PK |
| dal_moong_masoor | 1 cup | 27 | PK |
| chanay | half cup | 10 | PK |
| rajma | half cup | 20 | PK |
| haleem | 1 cup | 30 | PK |
| nihari | 1 cup | 7 | PK |
| karahi | 1 cup | 10 | PK |
| aloo_gosht | 1 cup | 23 | PK |
| kofta_curry | 1 cup | 8 | PK |
| karhi_pakora | half bowl | 18 | PK |
| aloo_gobhi | half cup | 16 | PK |
| aloo_baingan | half cup | 14 | PK |
| loki_sabzi | half cup | 7 | PK |
| saag | half cup | 6 | PK |
| bhindi | half cup | 7 | EST |
| salad | 1 bowl | 4 | EST |
| raita | half cup | 4 | EST |
| egg_omelette | 2 eggs | 2 | EST |
| chicken_grilled | 1 piece | 0 | EST |
| fish_fried | 1 piece | 5 | EST |
| shami_kebab | 1 | 6 | PK |
| chana_chaat | half cup | 30 | PK |
| lobia_chaat | 1 cup | 22 | PK |
| dahi_bhalla | 1 cup | 35 | PK |
| aloo_samosa | 1 | 30 | PK |
| aloo_pakora | 5–6 | 15 | PK |
| bhutta | 1 | 22 | PK |
| kheer | half cup | 37 | PK |
| gulab_jamun | 1 | 15 | PK |
| jalebi | 1 piece | 23 | PK |
| gajar_halwa | half cup | 44 | PK |
| barfi | 1 piece | 16 | PK |
| mango | 1 small cup | 25 | EST |
| banana | 1 small | 20 | EST |
| apple | 1 medium | 20 | EST |
| guava | 1 medium | 8 | EST |
| orange | 1 medium | 12 | EST |
| chai_sugar | 1 cup, milk + 1 tsp | 10 | PK |
| chai_plain | 1 cup, no sugar | 4 | EST |
| lassi_sweet | 1 cup, 2 tsp sugar | 24 | PK |
| lassi_salted | 1 cup | 5 | PK |
| milk | 1 cup | 12 | EST |
| nuts | small handful | 4 | EST |

## Columns to add in the CSV
`name_ur, category, gi_level, meal_slots, role, swap_ids, verified`

Roles: `staple, main, side, snack, sweet, fruit, drink`.

## Quality rules
- Quantities step by 0.5 of the serving.
- Every sweet and staple has at least one lower-carb swap.
- Fast sugar for lows is a rule message, not a meal item.
- Growing to 300+: add only rows with a written source.
