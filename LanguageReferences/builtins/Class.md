# Class

## __invoke

> Class.__invoke(description)

Create a class constructor from the given description dict.
When the constructor is invoked, a new dict will be returned
with the properties on the description copied to it,
and `description.__init`, if it exists,
will be invoked with the created dict as its `this` arg.

For example,

```txt
Animal = Class({
    #__init -> @(type) {
        this:set(#type, type);
    },
    #age -> 0,
    #growUp -> @() {
        this:set(#age, this.age + 1);
    },
});

cat = Animal('cat');
dog = Animal('dog');

cat.growUp();
dog:set(#age, 2);
```

### constructor

Each class constructor is a dict with the following properties:

|      Property       | Description             |
|:-------------------:|:------------------------|
| `__invoke(args...)` | Returns a new instance. |

## extend

> Class.extend(baseClass, baseArgs = [])(description)

This method helps you create a new class extending an existing one.

```txt
Human = Class.extend(Animal, ['human'])({
    #__init -> @(name) {
        this:set(#name, name);
    },
    #speak -> @() {
        print('I am ', this.name, '.');
        print('I am ', this.age, ' year(s) old!');
    },
});

peter = Human('Peter');
peter.speak();
```

Internally, it modifies the `__init` method on `description`
and executes `invoke(baseClass, baseArgs, this)` in it.
If you want to extend another class manually(without using `Class.extend`),
just execute that code in your own `__init` method.

## getConstructorOf

> Class.getConstructorOf(dict)

Get the constructor of the given dict.
(Returns `null` if it does not exist.)

## isInstanceOf

> Class.isInstanceOf(class, dict)

Returns `true` if `dict` is an instance of `class` or its extended classes;
returns `false` otherwise.
