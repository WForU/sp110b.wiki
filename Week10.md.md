<h1>Lisp</h1>

Lisp is a functional programming language with imperative features. By functional we mean that the overall style of the language is organized primarily around expressions and functions rather than statements and subroutines. Every Lisp expression returns some value. Every Lisp procedure is syntactically a function; when called, it returns some data object as its value. By imperative we mean that some Lisp expressions and procedures have side effects, such as storing into variables or array positions. Thus Lisp procedures are not always functions in the "pure" sense of logicians, but in practice they are frequently referred to as "functions" anyway, even those that may have side effects, in order to emphasize that a computed result is always returned. Imperative features are usually used sparingly; while it is possible to transliterate, say, Fortran code directly into Lisp, the result would not exhibit typical Lisp programming style.

Here is a simple Lisp procedure that concatenates two lists of items, producing a new list:

```
(define (append x y) 
   (cond ( (null x) y) 
       (t (cons (car x) (append (cdr x) y)))))
```

<h1>Clojure</h1>

Clojure is a functional programming language. It provides the tools to avoid mutable state, provides functions as first-class objects, and emphasizes recursive iteration instead of side-effect based looping. Clojure is impure, in that it doesn’t force your program to be referentially transparent, and doesn’t strive for 'provable' programs. The philosophy behind Clojure is that most parts of most programs should be functional, and that programs that are more functional are more robust.

fn creates a function object. It yields a value like any other - you can store it in a var, pass it to functions etc.

```
(def hello (fn [] "Hello world"))
-> #'user/hello
(hello)
-> "Hello world"
```

defn is a macro that makes defining functions a little simpler. Clojure supports arity overloading in a single function object, self-reference, and variable-arity functions using &:

```
(defn argcount
  ([] 0)
  ([x] 1)
  ([x y] 2)
  ([x y & more] (+ (argcount x y) (count more))))
-> #'user/argcount
(argcount)
-> 0
(argcount 1)
-> 1
(argcount 1 2)
-> 2
(argcount 1 2 3 4 5)
-> 5
```

You can create local names for values inside a function using let. The scope of any local names is lexical, so a function created in the scope of local names will close over their values:

```
(defn make-adder [x]
  (let [y x]
    (fn [z] (+ y z))))
(def add2 (make-adder 2))
(add2 4)
-> 6
```


<h1>Source : </h1>

* https://clojure.org/about/functional_programming
* https://courses.cs.vt.edu/~cs1104/TowerOfBabel/LISP/Lisp.outline.html