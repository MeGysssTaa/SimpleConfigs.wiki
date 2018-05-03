## Introduction
The syntax of configurations in SimpleConfigs is line-based. That is, one line should either contain one **configuration entry**, a **comment** or be empty.

**Valid:**
```
# Comment
configuration entry 1

configuration entry 2
configuration entry 3
```

**Invalid:**
```
configuration entry 1 configuration entry 2 ...
```


## Configuration entries
Configuration entry is a line containing **configuration key** and a **value** corresponding to that key, with a ` = ` (space + equals + space) character sequence splitting them:
```
key = value
```

**Configuration key** is a **String** that you are able to find the specified value by. In the example above, the key is `"key"` and the value is `"value"`. **Both key and value must be at least 1 character long.**


## Value types
Supported value types:
* String
* Character
* Short
* Integer
* Long
* Float _(decimal mark is `.` (dot))_
* Double _(decimal mark is `.` (dot))_
* Byte
* List _(more info below)_


Examples:
```
# Note that values can contain ANY characters, INCLUDING " = ", e.g. "my_string = this = will = work = fine"
my_string = Hello, world!

# Just one character. Depending on encoding you use, Unicode characters are supported too.
# Note that some thing like "\u0028" or "U+0028" is not supported yet.
my_char = 夢

# 16-, 32- and 64-bit integers all require no special tailing characters...
my_short = 1000
my_int = 1000000
my_long = 1000000000000

# ...and same goes for decimals:
my_float = 3.1416
my_double = 3.14159265358979323

# Bytes are in JAVA format. That is, the range is [-128; 127] (both inclusive).
my_byte = -24
```

Note that everything written after ` = ` is parsed as **one value, WITHOUT ANY SPECIAL CHARACTERS CHECKED NOR REMOVED UNLESS THE VALUE IS OF TYPE LIST (SEE BELOW)**. This means that the value of `"key"` in `key = "value"` is `"value"` (**with quotes!**), and **not just** `value`.


### Lists
**List** itself is not a value, but a **list** of values. Using **lists**, you can assign several values to one **key**.

Values inside a **list** should be split with `, ` (comma + space), and should be put inside `[]`. Examples:
```
# In this case, there 8 values of type String/Character assigned to the key "alphabet".
alphabet = [a, b, c, d, e, f, g, h]

# "Hello world" broken into two words:
hw = [hello, world]

# A set of numbers from one to fifteen.
nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]

# Lists can contain values of all types:
mix = [hello, 3.14, -92173921392174, 127, 雪, "l0ng msg w/ various" ch4rs]

# However, lists CANNOT contain other lists inside them.
# THIS WILL NOT WORK:
doesnt_work = [[1, 2, 3], [4, 5, 6]]
also_doesnt_work = [1, 2, [3, 4]]
invalid_as_well = [[1, 2, 3]]
```

For all values in a **list**, same rules as for normal value apply with only one exception: **values cannot contain any List-related characters** (`, `; `[`; and `]`). This means that an entry like this:
```
abc = [Hello, world!]
```
will generate a list of two values, **String** `Hello` and **String** `world!`, assigned to key `abc`.


Lists can also be **empty**. In that case, a list will still be created and assigned to a key, but will be **empty**. Such lists can be created with `[]`:
```
empty_list_example = []
```


## Sections
To make big configurations still easy-to-use-and-read, SimpleConfigs provides a **configuration sections** system.


A **section** is a **list** of **configuration entries**. Sections are initialized with `section_name:` (the name of section + tailing `:`). All config entries inside a section should have an indent (number of leading spaces) of `4*i`, where `i` is the current section's indent (depth/level).


A simple example of a configuration section with two configuration entries would look as follows:
```
my_section:
    # And here `i` (current indent) switches from 0 (no section) to 1
    # (independent section, a section which is not inside of any other sections).
    # Therefore, all the consequent configuration entries AND other section
    # declarations should start with 4*1=4 space characters.
    a = Hello, world!
    b = [-2, -1, 0, 1, 2]
```


If we add a child section inside our `my_section`, then the `i` value (depth) of that section will increase from `1` to `2`, and hence new entries and sections inside it will have to start with `4*2=8` leading spaces.


To return `n` sections back, simply omit `4*n` leading spaces. Same goes for full sections exit: to return to the place where `i` (indent) is `0`, just remove all the spaces before the config entry/section you want to insert.

A complex example containing basically everything you might want to know about **section**:
```
# indent: 0
some_value = Hello, world!

my_section:
    # indent: 1
    a = 1
    b = 頭
    my_subsection:
        # indent: 2
        c = 2
        d = [Hello, -5]
        somewhere_deep:
            e = Here indent becomes 3!
        # But here it's 2 again. So this entry is already in my_subsection, and NOT in somewhere_deep!
        f = [back, to, sub]
    back_to_my_section = And this one has indent of 1, and belongs to the my_section section.

# Indent of this one is 0. This entry belongs to no sections,
# and is basically same as "some_value" above.
out = 3.14
```

Keys belonging to a section start with `section_name.`. That is, a key with name `a` that is inside a section with name `my_section` is actually `my_section.a`, and **not** just `a`. Same goes for subsections: a section with name `my_subsection` which is inside a `my_section` section is actually `my_section.my_subsection`, and **not** just `my_subsection`.


Therefore, a key with name `c` that belongs to section `b` which is inside section `a` has a full name of `a.b.c`. Such config looks like:
```
# a belongs to nothing. It's first in our prefix
a:
    # b belongs to a. So it's absolute path is a.b
    b:
        # c belongs to b. So it's absolute path is {absolute path of b}.c,
        # with {absolute path of b} being a.b, it is a.b.c
        c = Hello world!
```

If we try to obtain a value located at key `a.b.c`, we will get our `Hello world!` string.