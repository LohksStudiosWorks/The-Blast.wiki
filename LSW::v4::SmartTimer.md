## [LSW::v4](https://github.com/Lohkdesgds/The-Blast/wiki/LSW:-Biblioteca)::SmartTimer<size_t...>
---
* Arquivo: `"Templates/templates.h"`
* Tipo: `semi-dependente`
  - _Abort_
---

#### O que é?

*SmartTimer é um template de classe perfeito para seus múltiplos timers dentro do jogo. Quer atualizar a tela apenas 30 vezes por segundo? Quer verificar colisão 10 vezes por segundo? Alguma outra coisa? Crie o SmartTimer com os tempos e vá em frente! Sua única limitação é que você só pode ter timer até 1 por 1 segundo.*

*Se você quiser você pode manualmente vincular eventos à `queue` do SmartTimer. Dessa maneira você pode juntar todos os seus eventos de timer e também eventos de tela, teclado, internos, ou outros timers com tempos maiores que 1 segundo (por fora criados) numa coisa só.*

---

#### Como funciona?

*O SmartTimer recebe como parâmetros do template os tempos que precisa, como por exemplo:*
```cpp
Logger logg;
logg.init("log.log");
ALLEGRO_DISPLAY* display = al_create_display(640, 480); // em algum momento talvez você tenha uma tela

SmartTimer<10, 30, 1, 5> mytimer; // cria timers 1/10 seg, 1/30 seg, 1/1 seg e 1/5 seg
mytimer.insert(al_get_display_event_source(display)); // registra eventos de tela no mytimer
mytimer.insert(logg.getEvent()); // registra eventos do Logger, por exemplo

mytimer.start(); // inicia todos os timers ao mesmo tempo

while(1){
  mytimer.hasEventWait(); // espera por um evento

  if (mytimer.isThisThis(0)){
    // primeiro timer criado, o 10, gerou evento, então passou 1/10 seg.
    // ...
  }    
  else if (mytimer.isThisThis(1)){
    // segundo timer criado, o 30, gerou evento, então passou 1/30 seg.
    // ...
  }
  // ... (depois de verificar todos os timers)
  else { // não é um dos timers
    auto ev = mytimer.getEventRaw(); // ALLEGRO_EVENT
    // aqui você lida exatamente como faria com ALLEGRO_EVENT, com ev.type pros tipos que adicionou por fora do SmartTimer
  }
}
```

*Nesse exemplo temos um uso clássico com alguns timers registrados internamente e a tela e o Logger externamente. Todos geram eventos no mesmo `SmartTimer`, facilitando assim o uso de todos juntos no mesmo pacote. Você tem duas opções: ou espera pelo evento (`void hasEventWait()`) ou verifica se tem e não para (`bool hasEvent()`). Geralmente você quer esperar em threads que tenham eventos fixos e que não tem motivo para correr, como as de colisão, e geralmente você quer ir com tudo em threads que se beneficiam da velocidade, como a de desenho.*

---

#### A classe

*A classe basicamente se resume a essas funções:*

```cpp
void SmartTimer::start();
void SmartTimer::stop();
void SmartTimer::insert(ALLEGRO_EVENT_SOURCE*);
void SmartTimer::remove(ALLEGRO_EVENT_SOURCE*);
void SmartTimer::hasEventWait();
bool SmartTimer::hasEvent();
bool SmartTimer::isThisThis(const size_t);
ALLEGRO_EVENT SmartTimer::getEventRaw();
```

*Existem outras funções úteis para debug como `getReport(const size_t);` e `getInstantSReport(const size_t);`, mas em geral você não precisa se preocupar com elas. Se acontecer algum atraso internamente de alguma maneira, o SmartTimer causará `Abort` do tipo `GIVEUP` (throw).*

* ***start()**: inicia todos os timers internos. Use depois de preparar todas as entradas de evento (se tiver alguma externa) e estiver para entrar no `while` principal.*
* ***stop()**: para todos os timers internos.*
* ***insert(ALLEGRO_EVENT_SOURCE\*)**: insere um evento dentro da `queue` interna.*
* ***remove(ALLEGRO_EVENT_SOURCE\*)**: remove um evento da `queue` interna.*
* ***hasEventWait()**: espera por um evento por tempo indeterminado (até ter um evento).*
* ***hasEvent()**: verifica se tem evento e retorna verdadeiro se tiver algum.*
* ***isThisThis(const size_t)**: verifica se o evento gerado é do timer `n`, sendo 0 o primeiro na lista do template <...>.*
* ***getEventRaw()**: pega o evento puro, `ALLEGRO_EVENT`.*

---
