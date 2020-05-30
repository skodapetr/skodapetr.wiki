**Warning:** This page contains my personal notes and thoughts that may be highly controversial.
If you feel offended please stop reading and leave this page :sunglasses:

# Non-descriptive naming
Try to guess what following variables mean:

```pkg```, ```obj```,  ```newObj```, ```l```
```
const calcCrow = (
  ilat1: number,
  ilon1: number,
  ilat2: number,
  ilon2: number
)
```

Make your code easier to read by using descriptive names instead.
This does not apply only to variables but also functions, classes, you name it.

# Legacy-code
Any code that is not used quickly become legacy code.
This holds true especially for commented code, as it is
not checked either by test or compiler. 
Other developers also do not know if the piece of code
is important or not as the code is there but is in comments.

You should use a versioning system one way or another, so do your
code a favour and delete code instead of commenting it out. You can
always find it in you versioning system shall you ever need it again.

# Interface for everybody
Consider whether you really need an interface if you have only one
implementation. From my point of view, it adds another object and increase
the complexity of your code. But sir ... _using interfaces and factories make my code
look like enterprise_ ... take a look at [Fizz Buzz enterprise](https://github.com/EnterpriseQualityCoding/FizzBuzzEnterpriseEdition).

More content coming soon ... 



