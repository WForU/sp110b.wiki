<h1>BNF</h1>

When describing languages, Backus-Naur form (BNF) is a formal notation for encoding grammars intended for human consumption. When describing languages, Backus-Naur form (BNF) is a formal notation for encoding grammars intended for human consumption. 

Every rule in Backus-Naur form has the following structure: 
* The symbol ::= means "may expand into" and "may be replaced with." 
* Every name in Backus-Naur form is surrounded by angle brackets, < >, whether it appears on the left- or right-hand side of the rule. 
* An expansion is an expression containing terminal symbols and non-terminal symbols, joined together by sequencing and choice
* A terminal symbol is a literal like ("+" or "function") or a class of literals (like integer). 


<h1>EBNF</h1>

Extended Backus-Naur form (EBNF) is a collection of extensions to Backus-Naur form. Not all of these are strictly a superset, as some change the rule-definition relation ::= to =, while others remove the angled brackets from non-terminals. 

**Option**
In EBNF, square brackets around an expansion, [ expansion ], indicates that this expansion is optional. 

* Ex :
<term> ::= [ "-" ] <factor>

allows factors to be negated. 

**Repetition**
In EBNF, curly braces indicate that the expression may be repeated zero or more times. 

* Ex :  <args> ::= <arg> { "," <arg> }

defines a conventional comma-separated argument list. 

**Grouping**
To indicate precedence, EBNF grammars may use parentheses, (), to explictly define the order of expansion. 

* Ex :  <expr> ::= <term> ("+" | "-") <expr>

defines an expression form that allows both addition and subtraction. 

<h1>

<h1>Source :</h1>

* https://matt.might.net/articles/grammars-bnf-ebnf/
* 