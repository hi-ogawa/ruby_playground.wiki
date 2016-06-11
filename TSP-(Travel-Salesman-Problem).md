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

Then, `Tsp.solve_tour` returns optimized tour:

```
Tsp.solve(@points, @distance_function) == [0, 2, 1, 4, 3, 6, 7, 8, 5, 0]
```

Graphically:

![photo apr 03 05 09 06 1](https://cloud.githubusercontent.com/assets/4232207/14228835/78bfe612-f95c-11e5-8284-d9a3ec08ddf3.jpg)

This module also provides `Tsp.solve_path` which you can fix start/end verteces. See below:

```
Tsp.solve_path(@points, @distance_function, 1, 6) == [1, 4, 2, 0, 3, 5, 8, 7, 6]
```

Graphically:

![photo apr 03 05 58 35](https://cloud.githubusercontent.com/assets/4232207/14228974/aa4cd280-f961-11e5-8aef-4f443f2594d1.jpg)