This example is from [`mst_spec.rb`](https://github.com/hi-ogawa/ruby_playground/blob/master/spec/hiogawa_playground/mst_spec.rb)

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

Then, `Mst.solve` returns a tree edge relation:

```
Mst.solve(@points, @distance_function) == [nil, 4, 0, 2, 3, 3, 5, 6, 5]
```

Each edge is represented by each index to its array element:

```
   0, 1, 2, 3, 4, 5, 6, 7, 8      <- from (array index)
[nil, 4, 0, 2, 3, 3, 5, 6, 5]     <- to   (array element)
```

Graphically:

![photo apr 02 20 46 56](https://cloud.githubusercontent.com/assets/4232207/14226160/98d02234-f914-11e5-8d5a-a0d256ad0777.jpg)


This module also provides `Mst.solve_clustering`, works as below:

```
Mst.solve_clustering(@points, @distance_function, 3) == [[0, 2, 3, 4, 1], [5, 8], [6, 7]]
```

Note that _threshold_ for clustering is given by 3rd argument of the function.

Graphically:

![photo apr 05 02 10 23](https://cloud.githubusercontent.com/assets/4232207/14256401/da4568a8-fad3-11e5-970a-afdf5ea82ce2.jpg)
