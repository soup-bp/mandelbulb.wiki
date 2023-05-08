This is me trying my best to understand how this works! 🥲

# Mandelbrot Set
The Mandelbrot Set uses complex numbers - all the points are on a complex plane and follow the form `a + bi`, with `i` being the imaginary number `sqrt(-1)`. The magnitude, or distance of the point from the origin on the complex plane, can be found by taking the `|a + bi|`.

Let's take the complex number `c`, and associate the function `f_c(z)` with that value.

`f_c(z) = z^2 + c`

The Mandelbrot set is interested in what happens when we plug 0 in to that function, `f_c`, and keep doing that to the result iteratively.