# EBNF Grammar

## polynomials

##### [Home](https://github.com/JoeFerri/polynomials/wiki)
---

**digit:** `::= '1'|'2'|'3'|'4'|'5'|'6'|'7'|'8'|'9'`

![digit](https://jfprogrammer.altervista.org/polynomials/diagram/digit.png)
---

**natural** `::= digit+ ('0'|digit)*`

![natural](https://jfprogrammer.altervista.org/polynomials/diagram/natural.png)
---

**Sign** `::= '+' | '-'`

![Sign](https://jfprogrammer.altervista.org/polynomials/diagram/Sign.png)
---

**Rational** `::= Sign? natural ('/' natural)?`

![Rational](https://jfprogrammer.altervista.org/polynomials/diagram/Rational.png)
---

**SRational** `::= Sign natural ('/' natural)?`

![SRational](https://jfprogrammer.altervista.org/polynomials/diagram/SRational.png)
---

**Exp** `::= natural | Rational`

![Exp](https://jfprogrammer.altervista.org/polynomials/diagram/Exp.png)
---

**ExpRational** `::= (Rational | '(' Rational ')') ('^' (Rational | '(' Rational ')'))?`

![ExpRational](https://jfprogrammer.altervista.org/polynomials/diagram/ExpRational.png)
---

**SExpRational** `::= (SRational | '(' SRational ')') ('^' (Rational | '(' Rational ')'))?`

![SExpRational](https://jfprogrammer.altervista.org/polynomials/diagram/SExpRational.png)
---

**i** `::= 'i' | '𝑖' | '𝒾' | '𝓲' | 'ⅈ'`

![i](https://jfprogrammer.altervista.org/polynomials/diagram/i.png)
---

**Complex** `::= (ExpRational SExpRational i) | ExpRational | (ExpRational i) | (Sign? i)`

![Complex](https://jfprogrammer.altervista.org/polynomials/diagram/Complex.png)
---

**SComplex** `::= (SExpRational SExpRational i) | SExpRational | (SExpRational i) | (Sign i)`

![SComplex](https://jfprogrammer.altervista.org/polynomials/diagram/SComplex.png)
---

**charlit** `::= gcharl | gcharL | charl | charL`

![charlit](https://jfprogrammer.altervista.org/polynomials/diagram/charlit.png)
---

**Literal** `::= charlit ('_' natural)?`

![Literal](https://jfprogrammer.altervista.org/polynomials/diagram/Literal.png)
---

**ExpLiteral** `::= Literal ('^' (Rational | '(' Rational ')'))?`

![ExpLiteral](https://jfprogrammer.altervista.org/polynomials/diagram/ExpLiteral.png)
---

**Monomial** `::= Complex ExpLiteral*`

![Monomial](https://jfprogrammer.altervista.org/polynomials/diagram/Monomial.png)
---

**SMonomial** `::= SComplex ExpLiteral*`

![SMonomial](https://jfprogrammer.altervista.org/polynomials/diagram/SMonomial.png)
---

**Polynomial** `::= Monomial SMonomial*`

![Polynomial](https://jfprogrammer.altervista.org/polynomials/diagram/Polynomial.png)
---

## documentation
[bnf](http://www.cs.man.ac.uk/~pjj/bnf/bnf.html)