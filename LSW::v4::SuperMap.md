## [LSW::v4](https://github.com/Lohkdesgds/The-Blast/wiki/LSW:-Biblioteca)::SuperMap<T>
---
* Arquivo: `"Templates/templates.h"`
* Tipo: `semi-dependente`
  - _Abort_
---

*SuperMap é um dos grandes templates criados por mim para diversos recursos customizáveis da biblioteca. SuperMap é um Super `std::map`, criado para você poder ter várias keys para o mesmo valor, útil para, por exemplo, o `Database`, porque assim você consegue acessar a mesma coisa com keys diferentes (um texto ou um valor inteiro de um enum por exemplo).*

*Primeiramente foi planejado um DoubleMap, um valor com duas keys, para poder ter um valor com uma key sendo string e outra sendo do enum. Isso é útil para arquivos de save em que você quer ter uma key do tipo enum que você tem no projeto e outra key sendo a string do arquivo em si. Ambas pegam o mesmo valor, no mesmo lugar, então facilita bastante a vida. Com isso foi criado o SuperMap, infinitas keys para o mesmo valor, o que possibilitou diversas novas coisas no projeto. Eu odeio me limitar, então assim posso ter infinitas keys, desde que elas sejam de tipos diferentes (essa é a única limitação).*

---

#### Como funciona:

*Foram criadas duas classes: `SuperMap` e `SuperPair`.*
* *A `SuperPair` é cada um dos "pairs", que na verdade nem devia se chamar assim, mas no `std::map` esse é o nome, então preferi seguir o modelo de "pares". `SuperPair` é cada um dos valores com as suas keys, individuais, sim, um `SuperPair` num `SuperMap` pode ter keys diferentes do que outro `SuperPair`. Se quiser ser direto, você pode fazer exatamente igual faria com um `std::map`: pegar e usar o `operator[]` e definir a key pro valor diretamente assim. A diferença é que você pode de fato definir uma key apenas usando `[key]` sem dar `=` a algo. Você pode também dar `[key] = valor` se quiser, como no `std::map`.*
* *A `SuperMap` é um conjunto de `SuperPair`. Você pode iniciar com um `std::initializer_list` de `SuperPair`, iniciar com apenas um, ou adicionar manualmente cada um. Quando você usar o `operator[]` para pegar o valor de uma key, ele varrerá e retornará a primeira que achar, ou então causará `Abort` do tipo `GIVEUP` (throw).*

*O SuperMap é um template que precisa de um tipo base `T`. Esse tipo base é o valor o qual as keys vão direcionar. Cada key (`SuperPair`) liga com um valor do tipo `T` num `SuperMap`.*

---

#### Exemplos de uso:

```cpp
// Uma forma de definir um padrão pra algo, no caso, esse é usado no camera.h com seus respectivos enums
// INT() e CHARPTR() são static_cast<int>() e static_cast<char*>() respectivamente.
// ...
const SuperMap<double> e_double_defaults = {
  {1.0,			INT(e_double::SCALE_X),		CHARPTR("scale_x")},
  {1.0,			INT(e_double::SCALE_Y),		CHARPTR("scale_y")},
  {1.0,			INT(e_double::SCALE_G),		CHARPTR("scale_g")},
  {0.0,			INT(e_double::OFFSET_X), 	CHARPTR("offset_x")},
  {0.0,			INT(e_double::OFFSET_Y), 	CHARPTR("offset_y")},
  {0.0,			INT(e_double::ROTATION_RAD),	CHARPTR("rotation_rad")},
  {0.95,		INT(e_double::SLIPPERINESS),	CHARPTR("slipperiness")},
  {-1.0e308,		INT(e_double::LIMIT_MIN_X),	CHARPTR("limit_min_x")},
  {-1.0e308,		INT(e_double::LIMIT_MIN_Y),	CHARPTR("limit_min_y")},
  {1.0e308,		INT(e_double::LIMIT_MAX_X),	CHARPTR("limit_max_x")},
  {1.0e308,		INT(e_double::LIMIT_MAX_Y),	CHARPTR("limit_max_y")}
};

class Camera {
  struct camera_data {
    SuperMap<double>	double_data  = camera::e_double_defaults; // você pode inicializar diretamente assim e acessar e manipular depois
    // ...
};
```
```cpp
SuperMap<int> mapp = { {1, const_cast<char*>("alfafa"), "fofafo"},{2, const_cast<char*>("potato")} }; // "" diretamente é const char*, que é diferente de char*, por isso é possível ter duas keys sendo texto, mas as duas em si são diferentes por uma ser const e outra não

// exemplo de acesso
printf_s("Value contained on \"alfafa\"      : %d\n", mapp[const_cast<char*>("alfafa")]);  // mostra 1
printf_s("Value contained on const \"fofafo\": %d\n", mapp["fofafo"]);                     // mostra 1
printf_s("Value contained on \"potato\"      : %d\n", mapp[const_cast<char*>("potato")]);  // mostra 2

mapp[const_cast<char*>("alfafa")] = 20; // define o valor para quem const_cast<char*>("alfafa") e "fofafo" apontam para 20 por exemplo

printf_s("Value contained on const \"fofafo\": %d\n", mapp["fofafo"]);                     // mostra 20
```