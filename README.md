# Fair Rent Split by Room Size

An equal split stops feeling fair when bedrooms differ a lot. This example splits shared areas equally and bedrooms by size.

## Method
1. Decide what share of rent covers shared spaces (kitchen, living room, hallways) — for example 50%.
2. Split that shared portion equally between roommates.
3. Split the remaining portion in proportion to bedroom area, adjusting for an en-suite or balcony if the household agrees.
4. Check the shares add up to the full rent, and show everyone the calculation.

## Example
Rent 2,000, two rooms of 15 m2 and 10 m2, shared portion 50%:

- Shared: 500 each
- Bedroom portion: 600 and 400
- Totals: 1,100 and 900

```python
def split_rent(rent, room_areas, shared_fraction=0.5):
    shared = rent * shared_fraction / len(room_areas)
    private_pool = rent * (1 - shared_fraction)
    total_area = sum(room_areas)
    return [shared + private_pool * area / total_area for area in room_areas]

print(split_rent(2000, [15, 10]))  # [1100.0, 900.0]
```

For a free calculator with worked examples for equal, room-size, income-based, and bill splits, see [splitrenting.com/split-rent-by-room-size](https://splitrenting.com/split-rent-by-room-size).
