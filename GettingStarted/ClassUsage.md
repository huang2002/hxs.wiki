# Class Usage

In `hxs`, you can use built-in dict [`Class`](Class)
to create a factory for a class of objects(dicts in deed)
by providing a dict as class description,
where the common properties are defined.

You can also define an invocable called `__init` as initializer.
To extend another class, use [`Class.extend`](Class#extend)
or execute `invoke(baseClass, baseArgs, this)` in your initializer.

Inside all the functions(including `__init`) defined in description dict,
you can use `this` to interact with the object instance
on which the functions are called.

Here is an example:

```txt
_id = -1;

Animal = Class({
    #__init -> @(type = 'animal') {
        this:set(#id, _id += 1);
        this:set(#type, type);
        forward([#_id]);
    },
    #eat -> @(food) {
        print(this.type, '#', this.id, ' is eating ', food, '.');
    },
    #sleep -> @() {
        print(this.type, '#', this.id, ' is sleeping.');
    },
});

Human = Class.extend(Animal, ['human'])({
    #__init -> @(name) {
        this:set(#name, name);
    },
    #sleep -> @() { "override `animal.sleep`";
        print('zzzzz.');
    },
    #speak -> @() {
        print('This is ', this.name, '.');
    },
});

tom = Animal('cat');
tom.eat('fish');    "Prints: cat#0 is eating fish.";
tom.sleep();        "Prints: cat#0 is sleeping.";

peter = Human('Peter');
peter.eat('meat');  "Prints: human#1 is eating meat.";
peter.sleep();      "Prints: zzzzz.";
peter.speak();      "Prints: This is Peter.";
```

See [Class](Class) for more information.
