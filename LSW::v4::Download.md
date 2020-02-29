## [LSW::v4](https://github.com/Lohkdesgds/The-Blast/wiki/LSW:-Biblioteca)::Download
---
* Arquivo: `"download/download.h"`
* Tipo: `independente`
---

*Download é uma classe para baixar arquivos da internet. Ela foi criada para ser simples, fácil e rápida de usar, com apenas duas funções e pronto.*

---

```cpp
bool Download::get(const char*);
std::string& Download::read();
```

---

* *`get(const char*)` recebe o URL do que você deseja baixar, por exemplo, um link para um ZIP. Retorna TRUE se conseguir baixar alguma coisa.*
* *`read()` retorna o buffer com os dados em char. Você pode daí por exemplo escrever tudo num arquivo abrindo com `wb` e usando `fwrite` ou então pode acessar diretamente dele (se for por exemplo o conteúdo de um arquivo de texto).*

---

*Não há nada de complexo nessa classe e assim desejo que ela permaneça: simples, fácil e rápida de usar.*