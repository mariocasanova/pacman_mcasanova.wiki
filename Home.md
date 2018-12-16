### Welcome to the pacman_mcasanova wiki!
#### Recursos necessaris per dur a terme aquesta pràctica

* Editor - [`atom`](https://atom.io/)
* Llibreria - [`p5`](https://p5js.org/download/)


#### Comandes bàsiques per dur a terme aquesta pràctica
* Crear carpetes - `mkdir NomCarpeta`
* Crear arxius - `touch NomArxiu`
* Guardar canvis - 

                   - `git add *` (Per afegir els canvis)

                   - `git commit -m "Missatge"` (Per realitzar un commit amb els canvis afegits)

                   - `git push -u origin BrancaActual (Pujar els canvis de local a remot)
***

* Afegirem la nostra llibreria `p5` dins el nostre projecte amb una carpeta `llibreria`.
* I una altra carpeta anomenada `imatges` on pujarem totes les imatges

* Un cop afegida, crearem un arxiu `.html` on afegirem tots els _scripts_ `.js`
* També un altre arxiu `.html` on crearem un menu a desició de l'usuari


* Seguidament crearem un arxiu anomenat `sketch.js` on afegirem tota la llogica i interactuarem amb tots els `.js`

***

_En aquest moment el nostre projecte tindria que visualitzarse aixi_

***

#### Iniciació d'exercici pacman 
**- Primer de tot inicialitzarem el nostre repositori en local, i el conectarem amb el remot.**

                    - `git init` (Inicialitzar el repositori en local)
                    - `git add README.md` (Guardarem els canvis de README.md)
                    - `git commit -m ""` (Realitzem un commit per tenir presència dels canvis)
                    - `git remote add origin EnllaçRemot` (Conectar el repositori local en remot)
                    - `git push -u origin master` (Guardar els canvis al remot)

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_121.png)

***

**- Aleshores ja podem començar a treballar, primer de tot afegirem la llibreria `p5 js` (Link de descarrega al principi de la documentació)**

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_122.png)

***

**- Tot seguit afegirem un index.html**

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_123.png)

***

#### Creació de la branca `develop` on afegirem tot el codi i la llogica del nostre pacman


![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_124.png)

**- Començarem afegint un arxiu anomenat `joc.html` on afegirem tots els scripts**

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>PACMAN MARIO</title>
    <link rel="icon" href="imatges/ghost.png">   `On afegirem el nom de el nostre head i afegirem una icona`
  </head>
  <style>  `Amb un estil`
    .hidden {
       visibility: hidden;
    }

    .visible {
      visibility: visible;
    }

    .frame {
      position: absolute;
    }
  </style>
```
![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_125.png)

**- Seguidament afegirem els scripts necessaris**

```javascript
  <script src="llibreries/p5.min.js" type="text/javascript"></script> `Referencies a la llibreria `p5.js``
  <script src="llibreries/addons/p5.dom.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.sound.min.js" type="text/javascript"></script>
  <script src="sketch.js" type="text/javascript"></script> `Arxiu sketch.js referenciat`
```

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_126.png)
***

#### Creació plataforma
* Un cop aqui, crearem un arxiu `plataforma.js`
* On afegirem primerament una funció sense parametres que la faigi referència

```javascript
const FILES = 20;
const COLUMNES = 29;
const IMGSIZE = 32;
const FOOTER = 150;

class plataforma {
  constructor(){
  this.files = rows;
  this.columnes = columns;
  }
}
```
`Crearem dues propietats, files i columnes per la dimensió de la nostra plataforma (x,y) i les inicialitzarem`
* Tot seguit afegirem, una referència a la mateixa propietat plataforma.
`this.plataforma = []` ja que plataforma es un `string[][]`
En aquesta propietat, crearem nosaltres manualment la nostra plataforma amb un `'*'` per les parets
i un `'-'` el cami del nostre pacman.

_En aquest moment la nostra clase plataforma.js tindria que quedar aixi_
```javascript
class plataforma {
  constructor(){
  this.files = 20;
  this.columnes = 29;
  this.plataforma = [
['*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*'],
['*','-','-','-','-','*','*','-','&','*','*','&','-','-','-','-','-','&','*','*','&','-','*','*','-','-','-','-','*'],
['*','-','*','*','-','*','*','-','*','*','-','-','*','-','*','-','*','-','-','*','*','-','*','*','-','*','*','-','*'],
['*','-','-','*','-','*','*','-','-','*','-','*','*','-','*','-','*','*','-','*','-','-','*','*','-','*','-','-','*'],
['*','-','-','-','-','*','*','*','-','*','-','-','*','-','*','-','*','-','-','*','-','*','*','*','-','-','-','-','*'],
['*','*','*','-','-','-','-','-','-','-','-','-','-','-','/','-','-','-','-','-','-','-','-','-','-','-','*','*','*'],
['*','-','*','-','*','*','-','*','-','*','*','-','-','/','/','/','-','-','*','*','-','*','-','*','*','-','*','-','*'],
['*','-','*','-','*','-','-','*','-','*','*','-','*','*','/','*','*','-','*','*','-','*','-','-','*','-','*','-','*'],
['*','-','-','-','-','-','-','-','-','-','-','-','*','r','g','e','*','-','-','-','-','-','-','-','-','-','-','-','*'],
['*','-','-','-','&','-','-','-','-','-','-','-','*','/','k','/','*','-','-','-','-','-','-','-','&','-','-','-','*'],
['*','*','-','*','*','*','*','-','*','*','*','-','*','*','*','*','*','-','*','*','*','-','*','*','*','*','-','*','*'],
['/','*','-','-','-','-','*','-','*','&','*','-','-','-','-','-','-','-','*','&','*','-','*','-','-','-','-','*','/'],
['/','*','-','-','-','-','-','-','*','-','*','*','*','*','-','*','*','*','*','-','*','-','-','-','-','-','-','*','/'],
['*','*','-','*','*','*','*','-','*','-','-','-','-','*','-','*','-','-','-','-','*','-','*','*','*','*','-','*','*'],
['*','-','-','-','-','-','*','-','*','-','-','-','-','-','-','-','-','-','-','-','*','-','*','-','-','-','-','-','*'],
['*','-','-','-','-','-','-','-','-','-','-','*','*','*','-','*','*','*','-','-','-','-','-','-','-','-','-','-','*'],
['*','-','*','*','-','*','*','*','*','*','-','-','-','-','-','-','-','-','-','*','*','*','*','*','-','*','*','-','*'],
['*','-','*','*','-','*','-','-','-','*','-','-','*','*','-','*','*','-','-','*','-','-','-','*','-','*','*','-','*'],
['*','-','-','-','-','-','-','-','-','-','-','*','*','*','&','*','*','*','-','-','-','-','-','-','-','-','-','-','*'],
['*','*','*','*','*','*','*','*','*','*','*','*','/','/','+','/','/','*','*','*','*','*','*','*','*','*','*','*','*']
];
}
```
Recorda d'afegir la clase al `joc.html`
```html
  <body>
  <script src="llibreries/p5.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.dom.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.sound.min.js" type="text/javascript"></script>
  <script src="plataforma.js" type="text/javascript"></script>
  </body>
```
![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_128.png)

***

#### Crearem l'arxiu `sketch.js` amb l'estructura bàsica per fer referència a les demes clases

* On:
- Crearem una funció anomenada `preload()`, que es carregare primariament, per carregar tots els recursos utilitzats.

_En aquesta funció afegirem totes les imatges_

- També crearem una altra funció anomenada `setup()` que es el que carrega i dur a terme totes les clases.
- I una ultima de moment, anomenada draw(), aquesta sempre s'executara i serveix per visualitzar els recursos.

_En aquest moment el nostre arxiu `sketch.js` quedaria aixi_

```javascript

function preload(){}
function setup(){
    createCanvas(930,640);  `On createCanvas seran les nostres dimensions de pàgina` 
}
function draw(){
    background(0);  `Background de pàgina negra`
}
```
Recorda d'afegir la clase al `joc.html`
```html
  <body>
  <script src="llibreries/p5.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.dom.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.sound.min.js" type="text/javascript"></script>
  <script src="plataforma.js" type="text/javascript"></script>
  <script src="sketch.js" type="text/javascript"></script>
  </body>
```

* Aleshores afegirem la nostra `plataforma.js` a `sketch.js` de la seguent manera:

```javascript
var plat;
function preload(){}
function setup(){
    createCanvas(930,640);  `On createCanvas seran les nostres dimensions de pàgina` 
    plat = new Plataforma();  `On inicialitzarem una nova plataforma a la variable plat (Creada a l'inici)`
}
function draw(){
    background(0);  `Background de pàgina negra`
}
```
* Ara tindriam que fer servir les variables files i columnes de la clase plataforma, amb la variable `plat` que te la referència de `plataforma.js`

_Realitzarem dos iteracions per files i columnes_

```javascript
for(var i = 0; i < plat.files; i++){    
    for(var j = 0; j < plat.columnes; j++){
    }
}
```

Recordar que files i columnes tenen el valor que em possat nosaltres manualment dins la classe, en el nostre cas seria

`this.files = 20;`

`this.columnes = 29;`

* Aleshores crearem files i columnes fins que `i`, `j` siguin iguals que `plat.files` i `plat.columnes`
Seguidament, farem que pinti les cel·les amb diferentes condicions que comprovaran els caracter d'aquella posició, per això crearem el arxiu roca.js per poder pintar la nostra plataforma.

_On `sketch.js` tindria que quedar aixi_

```javascript
var plat;
function preload(){}
function setup(){
    createCanvas(930,640); 
    plat = new Plataforma();
}
function draw(){
    background(0); 
}
```

***

#### Creació de la classe `GameObject` la qual ens servira per passar les diferents coordenades a totes la clases. Aquesta classe nomes tindrà dues propietats (x,y).


```javascript
class gameObject {
  constructor(x,y){
    this.coordenadaX = x;
    this.coordenadaY = y;
  }
}
```

* L'afegirem el primer al `joc.html` 

```javascript
  <script src="llibreries/p5.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.dom.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.sound.min.js" type="text/javascript"></script>
  <script src="gameObject.js" type="text/javascript"></script>
  <script src="roca.js" type="text/javascript"></script>
  <script src="plataforma.js" type="text/javascript"></script>
  <script src="sketch.js" type="text/javascript"></script>
```

#### Creació d'arxiu `roca.js` on afegirem les roques del mapa on el pacman col·lisionara si es topa amb elles.
* Crearem l'arxiu i afegirem la estructura principal amb la seva funció. (Cal recordar que la funció de la roca tindrà dos parametres (x,y) per rebre les dimensions). També heretara de gameObject, amb el qual tindrà les coordenades.
* funcio show() amb la qual mostrarem la icona

```javascript
class roca extends gameObject{
  constructor(x,y){
    super(x,y);
  };
  show(){
    image(rocaImg,this.coordenadaX*IMGSIZE,this.coordenadaY*IMGSIZE);
  };
}
```

* Crearem la imatge i la llogica a `sketch.js`

```javascript
var rocaImg; `Variable que contindrà l'imatge de la roca`
var plat;
var roques = []; `Array on guardarem totes les roques`
function preload(){
  rocaImg = loadImage("imatges/roca.bmp"); `On carregarem la imatge a la variable (=) A l'arrel de l'imatge` 
}

function setup(){
  createCanvas(930,640);
  for(var i = 0; i < plat.files; i++){    
    for(var j = 0; j < plat.columnes; j++){
       if(plat.plataforma[i][j] == '*') `A cada posició que es trobi el caràcter '*' Realitza un push a l'array de roques`
         roques.push(new Roca(j * 32, i * 32)); `Crearem una nova roca a la posició j,i*32 (Ja que les imatges son de 32 pixels, i això compta de pixel en pixel necesitem incrementar-ho * 32 per a que ocupi la cel·la)`
    }
  }
}

function draw(){
  background(0);
  for(var i=0; i < roques.length; i++){  `Un cop tenim el array amb totes les posicions on hi ha el caracter cercat imprimirem`
    roques[i].show(); `.show crida a la funció creada a `roca.js` que dona la imatge i la posició i la pinta`
  }
}
```
Recorda d'afegir la clase al `joc.html`
```html
  <body>
  <script src="llibreries/p5.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.dom.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.sound.min.js" type="text/javascript"></script>
  <script src="gameObject.js" type="text/javascript"></script>
  <script src="roca.js" type="text/javascript"></script>
  <script src="plataforma.js" type="text/javascript"></script>
  <script src="sketch.js" type="text/javascript"></script>
  </body>
```
_En aquest moment el nostre pacman es tindria que veure aixi_

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_130.png)

***
#### Crearem `menjar.js` per afegir el menjar per al nostre pacman
* Un cop creat afegirem l'estructura bàsica a la classe `menjar.js`
* La qual també exten de gameObject, i te una funció `show` que el mostra

```javascript
class menjar extends gameObject{
  constructor(x,y){
    super(x,y);
    this.radius = 16;
  };
  show(){
    image(menjarImg,this.coordenadaX*IMGSIZE,this.coordenadaY*IMGSIZE);
  };
}
```
* Ara, farem el mateix que amb plataforma i roca. Afegirem la llogica i les referències a `sketch.js` de la següent manera

```javascript
var rocaImg; 
var menjarImg; `Afegirem una variable per obtindre l'imatge en ella`
var plat;
var roques = []; 
var menjars = []; `Array de menjars`
function preload(){
  rocaImg = loadImage("imatges/roca.bmp");
  menjarImg = loadImage("imatges/food.png"); `Carregem l'imatge a la variable creada a l'inici`
}

function setup(){
  createCanvas(930,640);
  for(var i = 0; i < plat.files; i++){    
    for(var j = 0; j < plat.columnes; j++){
       if(plat.plataforma[i][j] == '*') 
         roques.push(new Roca(j * 32, i * 32)); 
       if(plat.plataforma[i][j] == '-')  `Si la posicio de i,j es igual a '-' aleshores afegirem un menjar al nostre array de menjars`
        menjars.push(new Menjar(j * 32, i * 32));
    }
  }
}

function draw(){
  background(0);
  for(var i=0; i < roques.length; i++){  
    roques[i].show();
  }
  for(var i=0; i < menjars.length; i++){
    menjars[i].show(); `Imprimirem tot l'array de menjars cridant la funcio `.show` creada a `menjar.js``
  }
}
```
Recorda d'afegir la clase al `joc.html`
```html
  <body>
  <script src="llibreries/p5.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.dom.min.js" type="text/javascript"></script>
  <script src="llibreries/addons/p5.sound.min.js" type="text/javascript"></script>
  <script src="gameObject.js" type="text/javascript"></script>
  <script src="roca.js" type="text/javascript"></script>
  <script src="plataforma.js" type="text/javascript"></script>
  <script src="menjar.js" type="text/javascript"></script>
  <script src="sketch.js" type="text/javascript"></script>
  </body>
```

_En aquest moment el nostre pacman es tindria que veure aixi_

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_132.png)

#### Anem a afegir poders al nostre mapa 
* Crearem la classe `poder.js`

```javascript
class poder extends gameObject{
  constructor(x,y){
    super(x,y);
    this.radius = 16;
  };

  show(){
    image(poderImg,this.coordenadaX*IMGSIZE,this.coordenadaY*IMGSIZE);
  };

};
```
* Tot seguir l'afegirem a `sketch.js` 

```javascript
var poderImg; `Variable per afegir una imatge al poder`
var poders = []; `Array per afegir tots els poders al mapa`

function preload(){
  poderImg = loadImage("imatges/grape.png"); `Imatge Grape`
};
```

```javascript
function setup(){
  for(var i = 0; i < plat.files; i++){
    for(var j = 0; j < plat.columnes; j++){
       if(plat.platform[i][j] == '&') `Quan es trobi el caracter afegirà un poder`
         poders.push(new poder(j,i)); 
    }
  }
};
```

```javascript
function draw(){
  for(var i=0; i < poders.length; i++){
    poders[i].show();
  };
```

* Ara farem un canvi en la creació del mapa passant-li les constants, multiplicades per la imatge, i afegirem el footer per afegir un camp abaix del pacman, per comptar vides,...

> Avans
```javascript
function setup(){
  plat = new plataforma();
  createCanvas(900x600);
```

> Despres
```javascript
function setup(){
  plat = new plataforma();
  createCanvas(plat.columnes*IMGSIZE,plat.files*IMGSIZE+FOOTER);
```
##### En aquest moment el nostre pacman es tindrà que visualitzar aixi

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_132.png)


-------------------------------------------------------------------------------------------------------------------

#### Anem doncs a crear `pacman.js` i afegir-lo al nostre mapa
* Primer de tot crearem una nova branca `develop-pacman` - On realitzarem tota l'acció del pacman

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/develop-pacman/imatges/Selecci%C3%B3_020.png)
![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/develop-pacman/imatges/Selecci%C3%B3_021.png)
![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/develop-pacman/imatges/Selecci%C3%B3_022.png)

* Necessitem crear la classe `pacman.js`

```javascript
class fantasma extends gameObject {
  constructor(x,y){
    super(x,y);
    this.frame = 0; // Per canviar de imatge i simular moviment
    this.direction = 0; // Per controlar la direcció del pacman
    this.radius = 16; // Radi (Meitat d'imatge 32/2 = 16)
    this.score = 0; // Comptar puntiació
    this.lives = 3; // Comptar vides
  };

  show(){
    image(pacmanImg, this.coordenadaX, this.coordenadaY, 32, 32, 32*this.frame++, 32*this.direction, 32, 32);﻿
    this.frame = (this.frame == 5)?0:this.frame;
  };
```


```javascript
var pacmanImg;
var pacman;

function preload(){
  pacmanImg = loadImage("imatges/pac.png"); // Imatge pacman
};

function setup(){
  plat = new plataforma();
  createCanvas(plat.columnes*IMGSIZE,plat.files*IMGSIZE+FOOTER);
  for(var i = 0; i < plat.files; i++){
    for(var j = 0; j < plat.columnes; j++){
       if(plat.platform[i][j] == '+')
         pacman = (new fantasma(j * IMGSIZE, i * IMGSIZE)); // Afegirem el pacman on trobi el caracter `+` amb les                              seves propietats
    }
  }
  textSize(30);
};

function draw(){
  background(0);
  textAlign(LEFT);
  pacman.show();  // Cridarem a la funció .show de la classe `pacman` per visualitzar-lo al mapa
};
```

_En aquest moment ja tindriam que visualitzar el nostre pacman, i veure el nostre mapa aixi_

![alt text](https://github.com/mariocasanova/pacman_mcasanova/blob/master/imatges/Selecci%C3%B3_047.png)

***

#### Be, doncs ara anem a fer que el pacman tingui moviment per el mapa
* A la classe `pacman` afegirem una altre funcio `move` la qual tindrà un parametre `d` aixi:

```javascript
move(d){
    this.direction = d;
    if(this.direction == 0){
      this.coordenadaX += 32;
    }
    if(this.direction == 1){
      this.coordenadaY += 32;
    }
    if(this.direction == 2){
      this.coordenadaX -= 32;
    }
    if(this.direction == 3){
      this.coordenadaY -= 32;
    }
  };
```

* I a `sketch.js` afegirem el seguent:

```javascript
function keyPressed(){
    if(keyCode == RIGHT_ARROW){
        pacman.move(0);
    }
    if(keyCode == LEFT_ARROW){
        pacman.move(2);
    }
    if(keyCode == DOWN_ARROW){
        pacman.move(1);
    }
    if(keyCode == UP_ARROW){
        pacman.move(3);
    }
};
```