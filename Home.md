Welcome to the CS115 wiki!

`test page`

terms:
function, parameter,
application, argument, variable, expression, consume, produce,
syntax, semantics, special form, bind, identifier, Scheme program

define and use simple arithmetic functions
define constants

form expressions

understand the purposes and uses of the Definitions and Interactions windows in DrRacket

argue that your Scheme code is syntactically correct
understand the basic syntax of Scheme, including rules for function application, function definition, and constant definition
be able to trace the substitutions of a Scheme program

***
The Design Recipe
Comments
goals for software design: 
` compatible, composable, correct,
durable, efficient, extensible, flexible, maintainable, portable,
readable, reliable, reusable, scalable, usable, and useful`

design recipe : A development process that leaves behind a written explanation of the development
design recipe result: 
`reliability (the function has been tested)`
`readability (comments make it understandable)`

design recipe components:
1.contract and conditions
2.purpose
3.examples
4.definition(function header + body)
5.tests (check-expect, check-within)

data type: string

Helper Function: `generalize similar expressions`, `express repeated computations`, `avoid long, unreadable function definitions`

constants: `Use constants for readability and flexibility`

You should understand the reasons for each of the components of the design recipe


***

* data type: boolean
* * boolean的值是什么？
* * boolean函数是什么? （= x y）
* comparison: < > = <= >= string=? string<? equal?
* complex relationship: and or not
* substitution rule: 利用替代的变量的方法 一步步解析程序
* predicates: A predicate is a function that produces a Boolean result. (eg. even? between? zero?）
* condition expression:
* substitution rules for conds
* Black-box tests: based on different cases for what is consumed and produced, not on details of code. Good examples will suffice as black-box tests
* White-box tests: exercise all of the code, including at least each line of code and each way that a question of a cond can be made true
* data type:symbol
* * symbol are atomic (indivisible), like numbers, 把这个变量看成一个整体，只能用整个来做对比
* * strings are compuound data, 可以以alphabetic order来对比

