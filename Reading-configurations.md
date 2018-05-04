## Parsing configurations
There are several ways to read a SimpleConfigs configuration, which all work same — feel free to choose the one that best fits your situation. Regardless of your choice, after reading you will get a `Config` **object**, which you can then conveniently **read**, **modify** and **save**.


**(1) From file**. If all you have is a `File` object (or even only it's path), and you don't want to do any reading operations yourself, then **static** `Config#read(File)` and `Config#read(String)` are your friends:
```java
String path = "/home/my/awesome/config.txt"
File file = new File(path);

Config fromPath = Config.read(path);
Config fromFile = Config.read(file);
```


**(2) From string**. If you have already obtained the contents of file yourself, and what you have is a `String`, just use the `Config` **object constructor**:
```java
Config fromString = new Config(someString);
```

**(3) From key-value string pairs array**. One of the most convenient ways to create a **Config** at program level is using an alternative `Config` constructor: `Config(String...)`. The constructor accepts `2*n` parameters, where `n` is the number of configuration keys you want to create. Arguments at **even** indexes (`0`, `2`, `4`) are **keys**, while arguments at **odd** indexes (`1`, `3`, `5`) are values. The configuration entries are created as `args[i] = args[i+1]`, where `i` is the index of a key. For instance, this code:
```java
Config alternative = new Config(
    "key1", "value1",
    "key2", "value2",
    "section1.key3", "value3",
    "section1.key4", "value4",
    "section1.section2.key5", "value5",
    "key6", "value6"
);
```
will **create a** or **be equal to** the following configuration text:
```
key1 = value1
key2 = value2
section1:
    key3 = value3
    key4 = value4
    section2:
        key5 = value5
key6 = value6
```


Note that all empty lines and comments are skipped during parsing.


## Reading configurations
After creating a `Config` object, you can **read**, **modify** and **save** it. In this article we are going to read the following configuration:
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


The `Config` **object** contains **non-static** methods for obtaining values of all supported types, which accept either **1** (configuration key only) or **2** (configuration key + the default value to set and return in case there are no values assigned to the specified key yet) **arguments**. Here is how we read everything from the above config, supposed that we have already parsed to a `Config` field/local with name `conf`:
```java
        String someValue = conf.getString("some_value");
        int a = conf.getInteger("my_section.a");
        char b = conf.getCharacter("my_section.b");
        byte c = conf.getByte("my_section.my_subsection.c");
        List<String> d = conf.getList("my_section.my_subsection.d");
        String e = conf.getString("my_section.my_subsection.somewhere_deep.e");
        List<String> f = conf.getList("my_section.my_subsection.f");
        String backToMySection = conf.getString("my_section.back_to_my_section");
        double out = conf.getDouble("out");
```

If we'll now output all these variables, we'll get:
```
Hello, world!
1
頭
2
[Hello, -5]
Here indent becomes 3!
[back, to, sub]
And this one has indent of 1, and belongs to the my_section section.
3.14
```

Note that **lists** are printed like that because of the way **Java** overrides **toString** in the `List` class.