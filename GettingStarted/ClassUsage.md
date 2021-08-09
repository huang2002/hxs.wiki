# Class Usage

In `hxs`, you can use built-in function `class`
to create a factory for a class of objects(dicts in deed),
which accepts a dict as class description.
Common properties are defined in the description dict,
and you can also define a function called `__init` as initializer.
A function will be returned as a class factory,
and you can invoke it (with arguments for initializer) to get object instances.
To extend another class,
use `invoke(base_class, [init_args...], this);` in your initializer.

Inside all the functions (including `__init`) defined in description dict,
you can use `this` to interact with the object instance
on which the functions are called.

Here is an example:

```txt
_id = -1;

Animal = class({
    #__init -> @(type = 'animal') {
        forward([#_id]);
        set(this, #id, _id += 1);
        set(this, #type, type);
    },
    #eat -> @(food) {
        print(this.type, '#', this.id, ' is eating ', food, '.');
    },
    #sleep -> @() {
        print(this.type, '#', this.id, ' is sleeping.');
    },
});

Human = class({
    #__init -> @(name) {
        invoke(Animal, ['human'], this); "extends Animal";
        set(this, #name, name);
    },
    #sleep -> @() { "override";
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
