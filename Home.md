## General notes

These courses contain two kinds of activity: _on-line_ and _off-line_. _On-line_ is our lessons. _Off-line_ is your home tasks. The second part is optional, but I believe every home task is a key for consolidation the acquired knowledge into practice.

## How to do home task

0. Create a branch from last `master` named _**username**_hometask**N**_, where _**username**_ is contributor's GitHub account name, _**N**_ is a number of the related lesson (the same lettering is used for further agreements).
0. Write a simple, easy reading code with respect to most popular [ruby style guide](https://github.com/bbatsov/ruby-style-guide).
0. Every task should be placed in a single file like _lesson**N**/_**username_**_hometask.rb_.
0. Your work should contains samples which show how the script works. `rspec-expectations` is a preffered way to manage it.
0. Do your work due to a home [task requirements](#tasks-per-lesson).
0. Push it to the remote server and create Pull Request on it.
0. When you are ready to ask about a review - assign PR to [me](https://github.com/nonkor). It doesn't necessary mean the task is completed, you may need to clarify some things without a request for the final approval.
0. You can receive some comments from me on the PR. Please, take a look at them. If the PR is assigned to you - the ball is in your court. So, apply suggestions, push latest changes and return PR to me (assign to me).
0. When you feel your work is done, please [squash your commits into one](https://ariejan.net/2011/07/05/git-squash-your-latests-commits-into-one/) with a simple description _"Add hometask**N** from **username**"_ and force-push your branch before asking final review.
0. If all conditions above are satisfied (name policy is respected, code is clear, commits are squashed and I am the last assignee of your PR), I will merge your task to the repo. Congrats, you can be proud of yourself!

## Tasks per lesson

### Hometask 1

1. Describe `Foo` class which provide instance method `#my_instance`. The method should return either `:even` if the receiver is an even instance of the `Foo` class or :odd otherwise.
2. Create one specific `Foo` instance which should return `:uniq` as a result of `#my_instance` method.

### Hometask 2

1. Describe `M` module contains two methods.
2. When the module is included into a class:
  - first method should become an instance method of the class, second one - a singleton method
  - output in console result of action above: a list of added instance methods (should be one) and a list of added singleton methods (should be one too).
3. Create class `Foo` and include `M` into it.

_HINT: you can use submodules in the `M` module._

### Hometask 3

1. Develop you own enumerator method `:my_each` which would duplicate a logic of the system [:each](https://ruby-doc.org/core-2.3.1/Enumerator.html#method-i-each) method. This method **cannot use any other enumerator method inside**, but can manage cycles, for example.
2. Place this method into `MyEach` module and include it for `Array` and `Hash` objects.

### Hometask 4

1. Developer `LazyHash` class which should be pretty much the same as regular `Hash` class, but has specific purpose to work with procs. So, it should:
  - manage only symbol keys;
  - have a method accessor for each value in the hash by key (see [OpenStruct](https://ruby-doc.org/stdlib-2.3.1/libdoc/ostruct/rdoc/OpenStruct.html) concept as example which interface do we need);
  - if the accessor points to proc value it should execute it and return result;
  - each such execution should re-associate the value given by result of the proc execution;
  - deal with `#method_missing` to create these dynamic accessors. **Do not use** `#define_method` or `#define_singleton_method` for such purpouse: it's a tack for next lesson.
2. Add `#lazy?` instance method for `LazyHash` which should provide information is related value a proc object or another kind of object.

_NOTE: this task **has no reference** to similary named [lazy pattern](https://ruby-doc.org/core-2.3.1/Enumerator/Lazy.html)_

### Hometask 5

Do the same what is described in [task #4](hometask-5) with single difference: use `#define_method` or/and `#define_singleton_method` instead of `#method_missing`.

### Hometask 6

Write mini-DSL which would provide an interface to manage `Person` objects.
A syntax of an object description should be like:
```ruby
class UserFactory
  person :nonkor do
    name 'Alex Mikitenko'
    sex :male
    age 31
  end

  person :zarina do
    name 'Zarina Mikitenko'
    sex :female
    age 22
    file 'zarina_mikitenko.yml'
  end
end
```

`Person` objects could have only attributes: `name`, `sex`, `age` and `file`. Every attribute should be allowed to be overridden. An access to them should look like:
```ruby
puts Person.nonkor.inspect # => #<Person:0x007ff51a033948>
puts Person.nonkor.name # => 'Alex Mikitenko'

puts Person.zarina.sex # => :female
puts Person.zarina.age # => 22
puts Person.zarina.file # => 'zarina_mikitenko.yml'
```
Just after creation, an object should be serialized in a corresponding json file (see `file` attribute). If `file` attribute is not specified, symbol which is used for defining object should be used instead. In our case we would have files: _nonkor.yml_ and _zarina_mikitenko.yml_.

Every attribute should be allowed to be overridden. `Person` object should also provide method `#load!` to deserialize object (restore all attributes from a corresponding json file) and `#save!` to serialize it (update attributes in a corresponding json file).
Example:
```ruby
Fabrica.zarina.load
Fabrica.zarina.age = 10
Fabrica.zarina.save! # => update zarina_mikitenko.yml, her age should be stored as `10` in a result.
```