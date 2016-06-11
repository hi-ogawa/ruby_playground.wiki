### TSP (Travel Salesman Problem)

This example is from [`mst_spec.rb`](https://github.com/hi-ogawa/ruby_playground/blob/master/spec/hiogawa_playground/mst_spec.rb)

### MST (Minimum Spanning Tree)

This example is from [`tsp_spec.rb`](https://github.com/hi-ogawa/ruby_playground/blob/master/spec/hiogawa_playground/tsp_spec.rb)

Given a graph below:

```ruby
#    +----------+
#  4 | . .    . |
#  3 |       .  |
#  2 |  ..      |
#  1 |          |
#  0 |.     .  .|
#    +----------+
#     0123456789

@points = [
  [0, 0],
  [1, 4],
  [2, 2],
  [3, 2],
  [3, 4],
  [6, 0],
  [7, 3],
  [8, 4],
  [9, 0]
]
@distance_function = lambda do |i, j|
  p = @points[i]
  q = @points[j]
  Math.sqrt((p[0] - q[0])**2 + (p[1] - q[1])**2)
end
```

Then, `Mst.solve` returns tree edge relation:

```
Mst.solve(@points, @distance_function) == [nil, 4, 0, 2, 3, 3, 5, 6, 5]
```

Each eadge is reperesented by each index to its array element:

```
   0, 1, 2, 3, 4, 5, 6, 7, 8      <- from (array index)
[nil, 4, 0, 2, 3, 3, 5, 6, 5]     <- to   (array element)
```

Graphically:

![photo apr 02 20 46 56](https://cloud.githubusercontent.com/assets/4232207/14226160/98d02234-f914-11e5-8d5a-a0d256ad0777.jpg)