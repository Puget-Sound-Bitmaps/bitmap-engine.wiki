# C style guide
## Baseline
- The [GNU C Writing Guide](https://www.gnu.org/prep/standards/html_node/Writing-C.html#Writing-C) is a good starting point.
- [ISO C Standard](http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
## Formatting
- Lines should have 79 or fewer characters for readability
## Functions
```
void f(int a, char c)
{
    int i;
    for (i = 0; i < a; i++)
    {
        printf("%c\n", c);
    }
}
```
- Functions should be specific in what they do. If they take many arguments (say, more than 4), consider breaking it up into multiple functions as the individual components will be easier to maintain.
## Casing
Variable and function names should be in lowercase and separate words should be underscore-separated.
## Comments
- Try to keep comments on lines separate of the code for line brevity
- Every function should be prefaced with a block comment explaining what it does. Author and versioning is unnecessary as it is tracked by `git`.
- Inline comments should explain something the code cannot explain for itself.