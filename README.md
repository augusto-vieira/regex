# Regex
Estudos sobre Expressões Regulares.

---

Expressão Regular: é uma sequência de caracteres que define um padrão de buscas em texto.

Podemos dividir as expressões em **5 grupos distintos:**
1. Metacaracteres **Literais**
2. Metacaracteres **Gerais** ( ou só metacaracteres)
3. Metacaracteres **Lógicos**
4. Metacaracteres **Quantificadores**
5. Metacaracteres **Posicionais**

Busca básica usando **expressão literal**:
- A busca precisa ser **exatamente** igual, exe: Ola Mundo
  - ola mundo ❌
  - Ola Mundo ✅
  - Ola mundo ❌
  - ola Mundo ❌

Metacaracteres:
- **\d** : digito, qualquer número de 0 a 9. 
	- Buscar: \d\d\d**5**
		- 25644-6589 ❌
		- **1775**5-3367 ✅
		- 82238-**4745** ✅
- Buscamos uma sequência com **3 dígitos**, seguida do digito **5**  

