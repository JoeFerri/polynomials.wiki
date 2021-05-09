# EBNF Grammar

## polynomials

##### [Home](https://github.com/JoeFerri/polynomials/wiki)
---

**digit:** `::= '1'|'2'|'3'|'4'|'5'|'6'|'7'|'8'|'9'`

![digit](https://jfprogrammer.altervista.org/diagram/digit.png)
---

**natural** `::= digit+ ('0'|digit)*`

![natural](https://jfprogrammer.altervista.org/diagram/natural.png)
---

**Sign** `::= '+' | '-'`

![Sign](https://jfprogrammer.altervista.org/diagram/Sign.png)
---

**Rational** `::= Sign? natural ('/' natural)?`

![Rational](https://jfprogrammer.altervista.org/diagram/Rational.png)
---

**SRational** `::= Sign natural ('/' natural)?`

![SRational](https://jfprogrammer.altervista.org/diagram/SRational.png)
---

**Exp** `::= natural | Rational`

![Exp](https://jfprogrammer.altervista.org/diagram/Exp.png)
---

**ExpRational** `::= (Rational | '(' Rational ')') ('^' (Exp | '(' Exp ')'))?`

![ExpRational](https://jfprogrammer.altervista.org/diagram/ExpRational.png)
---

**SExpRational** `::= (SRational | '(' SRational ')') ('^' (Exp | '(' Exp ')'))?`

![SExpRational](https://jfprogrammer.altervista.org/diagram/SExpRational.png)
---

**i** `::= 'i' | '𝑖' | '𝒾' | '𝓲' | 'ⅈ'`

![i](https://jfprogrammer.altervista.org/diagram/i.png)
---

**Complex** `::= (ExpRational SExpRational i) | ExpRational | (ExpRational i) | (Sign? i)`

![Complex](https://jfprogrammer.altervista.org/diagram/Complex.png)
---

**charlit** `::= gcharl | gcharL | charl | charL`

![charlit](https://jfprogrammer.altervista.org/diagram/charlit.png)
---

**Literal** `::= charlit ('_' natural)?`

![Literal](https://jfprogrammer.altervista.org/diagram/Literal.png)
---

**ExpLiteral** `::= Literal ('^' (Exp | '(' Exp ')'))?`

![ExpLiteral](https://jfprogrammer.altervista.org/diagram/ExpLiteral.png)
---

**Monomial** `::= Complex ExpLiteral*`

![Monomial](https://jfprogrammer.altervista.org/diagram/Monomial.png)
---

## documentation
[http://www.cs.man.ac.uk/~pjj/bnf/bnf.html](bnf)