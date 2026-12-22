{
    "title":"Glider Polar Visualiser",
    "app":"https://polars.neale.dev/",
    "link":"https://github.com/nealedj/polar-visualiser",
    "description":"Compare two gliders or see how carrying water ballast changes the speed to fly between thermals.",
    "tags":["JavaScript", "Canvas API"],
    "featured":true
}

How much faster would you fly between thermals with water on board? Pick a glider on [polars.neale.dev](https://polars.neale.dev/) and change the ballast to see how the curve moves.

The curve shows how quickly the glider sinks at different airspeeds. Move the pointer along it to read off the sink rate and glide ratio, or add a second glider for comparison.

## Where the numbers come from

[XCSoar](https://github.com/XCSoar/XCSoar) has polar data for over 200 types of glider. The visualiser fits a quadratic curve through three points for each glider. It uses the MacCready setting to show how the strength of the next climb affects the speed to fly between thermals.

{{< iframe src="https://polars.neale.dev/" height="900" >}}
