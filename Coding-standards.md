# Coding style
- Page width is approximately 120 characters. Screens are wide nowadays and 80 characters is an
    obsolete restriction.
- Indentation: 4 spaces (no tabs). Exception: class access modifiers are indented with 2 spaces.
```C++
class A
{
  private:
    int n_;
  public:
    A();
};
```
- Comments are inserted before the code with slash-star style starting with the lower case:
```C++
/* call a very important function */
do_something();
```
- Spaces between operators:
```C++
if (i < 5) {
  j = 5;
} else {
  j = 1;
}

for (int k = 0; k < 3; k++) {
}

int lm = l * l + l + m;

double d = std::abs(e);

int k = idx[3];
```
- Spaces between function arguments:
```C++
double d = some_func(a, b, c);
```
but not
```C++
double d=some_func(a,b,c);
```
and not
```C++
double d = some_func( a, b, c );
```
- Spaces between template arguments, but not between <,> brackets:
```C++
std::vector<std::array<int, 2>> vec;
```
but not
```C++
std::vector< std::array< int, 2 > > vec;
```
- Curly braces for classes and functions start form the new line:
```C++
class A
{
  ....
};

inline int num_points()
{
    return num_points_;
}
````
