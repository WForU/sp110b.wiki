<h1>EBNF</h1>

Extended Backus-Naur form (EBNF) is a collection of extensions to Backus-Naur form. Not all of these are strictly a superset, as some change the rule-definition relation ::= to =, while others remove the angled brackets from non-terminals. 

**Option**
In EBNF, square brackets around an expansion, [ expansion ], indicates that this expansion is optional. 

Ex :
<term> ::= [ "-" ] <factor>

allows factors to be negated. 

**Repetition**

In EBNF, curly braces indicate that the expression may be repeated zero or more times. 
Ex :  <args> ::= <arg> { "," <arg> }

defines a conventional comma-separated argument list. 

**Grouping**

To indicate precedence, EBNF grammars may use parentheses, (), to explictly define the order of expansion. 
Ex :  <expr> ::= <term> ("+" | "-") <expr>

defines an expression form that allows both addition and subtraction. 