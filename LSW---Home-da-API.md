## LSW v4

*Você entrou na home da "engine" LSW!*

#### Características:
* *A base foi criada em cima da biblioteca gráfica Allegro, atualmente nas 5.x*
* *99.9% do código foi criado por mim. Toda a fonte (menos arquivos que contenham dados exclusivos do jogo) está disponível neste repositório. Ele funciona apenas com Visual Studio com C++17 (MinGW talvez não entenda alguns atalhos ou meios de segurança do Visual Studio, ou até mesmo pode não importar algumas propriedades do projeto e falhar)*
* *Você pode usar esta biblioteca (LSW) em qualquer projeto que queira, desde que referencie algum link a mim ou ao projeto de onde pegou.*
* *Não garanto que o código sempre tenha o mesmo formato. Updates podem mudar ligeiramente o formato de algumas funções ou totalmente, dependendo do que eu imaginar para o futuro da biblioteca.*
* *O projeto The Blast e o LSW são separados, então a versão dos dois é diferente.*

#### O que você encontra na biblioteca:
* **Abort**: é a classe de "saída" da biblioteca se algo der errado. Se acontecer algum erro, o throw provavelmente vai ser de um Abort::Abort.
* **Core**: é o coração do sistema. Esse cara controla eventos, entradas do usuário, funções com tempo, colisões, atualização de tela e por aí vai.
* **Download**: é uma ferramenta que pode ser usada se quiser baixar de um site algum ZIP ou outro arquivo. Ele funciona em cima da API do Windows com WinInet, então provavelmente vai ser a mesma base para sempre.
* **Camera**: com isso você consegue facilmente manipular o campo de visão do jogo. Ela permite que a base da tela seja na proporção que você quiser (por exemplo, o normal é de -1 a 1 em ambos os eixos) transformada como quiser diretamente da API gráfica.
* **Presence**: esse é um objeto na tela. Não foi planejado para ser usado por conta própria. É a base para muitos outros "objetos" na tela, como Sprites e Texts.
* **Sprite**: é uma base para imagens, com limites para colisão, múltiplas texturas (ou não, ou talvez nenhuma) e outras ferramentas. Se quer mostrar uma imagem na tela, coloque dentro de uma Sprite. É baseado no Presence.
* **Entity**: assim como uma *Sprite*, também tem 0 ou mais texturas e tem colisão e ferramentas. A diferença é que um Entity tem vida, um Text vinculado a ele, como um player. É baseado no Sprite, logo, baseado também no Presence.
* **Text**: a ferramenta de texto na tela. Ela contém *%tags%* para mostrar dados globais ou vinculados a ela. É baseada no Presence.
* **BubblesFX**: isso é uma Sprite automatizada para desenhar bolas na tela, um efeito interessante usado pelo jogo.
* **LiningFX**: isso é uma Sprite automatizada para desenhar linhas com um centro no meio da tela, outro efeito usado pelo jogo.
* **SHA256**: importado [desse site](http://www.zedwood.com/article/cpp-sha256-function) e modificado levemente por mim, essa é a ferramenta para gerar hashs e verificar a versão do jogo e do que tiver ao redor do jogo.

