## [LSW::v4](https://github.com/Lohkdesgds/The-Blast/wiki/LSW:-Biblioteca)::SHA256
---
* Arquivo: `"Hash/sha256.h"`
* Tipo: `independente`
* Créditos: [Zedwood.com](http://www.zedwood.com/article/cpp-sha256-function) (modificado)
---

*SHA256 é uma classe simples, porém complexa. Ela não é usada diretamente, já que existe já duas funções, `sha256(std::string)` e `sha256_f(std::string)`. Essa base foi importada e modificada para permitir mais coisas dentro do app.*

---

```cpp
std::string sha256(std::string);
std::string sha256_f(std::string);
```

---

* *`sha256(std::string)` é o clássico "conteúdo" = "hash". Ele recebe um conjunto de caracteres que você desejar e gera um hash SHA256 e retorna isso.*
* *`sha256_f(std::string)` é basicamente a mesma coisa, mas já com um atalho útil: acessa os caracteres direto de um arquivo no modo `rb`. É perfeito para pegar hash de arquivos. Retorna uma string vazia se falhar.*

---