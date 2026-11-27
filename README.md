# Rúbriques CDA

Generador de rúbriques de la **Competència Digital de l'Alumnat (CDA)**.
Es carrega l'informe que genera la plantilla de la comissió digital del centre
(PDF o Word `.docx`), es trien cursos i àrees, i es descarrega un full de càlcul
(`.xlsx`) amb una rúbrica per àrea, redactada a partir dels criteris i sabers
seleccionats. Es pot obrir amb Fulls de càlcul de Google o amb Excel.

Els nivells d'assoliment són: *No assolit*, *Assoliment satisfactori*,
*Assoliment notable* i *Assoliment excel·lent*. Al full descarregat, cada fila té una
llista desplegable «Nivell assolit»: en triar un nivell, s'il·lumina el descriptor
corresponent, i al peu hi ha el recompte per nivell. Abans de descarregar es poden
treure les files que no interessen.

## Privadesa

- La pàgina **no té camps per a dades de l'alumnat** i no n'envia ni en desa enlloc.
- A la pàgina s'hi indica que les dades no seran compartides ni quedaran públiques per a ningú més, i el funcionament ho garanteix: tot es processa al navegador.
- L'informe es llegeix al navegador de qui l'usa; **no es puja a cap servidor**.
- No porta analítica, galetes ni tipus de lletra externs.
- Les opcions i l'última rúbrica es guarden només al navegador de cada persona
  (`localStorage`) i es poden esborrar des de la configuració del navegador.
- Si no es posen les llibreries a la carpeta `lib/` (vegeu més avall), el navegador
  les baixa de `cdnjs.cloudflare.com`. Amb la carpeta `lib/` plena, no es fa
  cap petició a serveis externs.
- No hi ha cap centre d'exemple: la pàgina s'obre buida i espera un informe.

## Contingut

| Fitxer o carpeta | Descripció |
| --- | --- |
| `index.html` | L'aplicació sencera. |
| `img/` | Imatge del peu de pàgina: la franja de logos institucionals (Mentories 4.0, Ministeri d'Educació, Código Escuela 4.0, Generalitat de Catalunya). Es pot substituir per una altra amb el mateix nom. |
| `lib/` | Carpeta opcional per a les llibreries (vegeu `lib/LLEGEIX-ME.txt`). |
| `README.md` | Aquest document. |

## Publicar-la amb GitHub Pages

1. Entra a <https://github.com>. Millor amb un compte o organització del departament
   que no estigui lligat a una persona concreta.
2. **New repository** → posa un nom (per exemple `rubriques-cda`) → deixa'l **Public**
   (GitHub Pages gratuït ho requereix) → **Create repository**.
3. Al repositori nou: **Add file → Upload files**. Arrossega-hi **el contingut** d'aquesta
   carpeta (`index.html`, `README.md` i les carpetes `img` i `lib`) i prem **Commit changes**.
4. **Settings → Pages**. A *Build and deployment*, a *Source* tria **Deploy from a branch**;
   a *Branch* tria **main** i la carpeta **/ (root)**, i prem **Save**.
5. Espera d'un a dos minuts i refresca aquesta mateixa pantalla: hi apareixerà l'adreça,
   del tipus `https://NOM.github.io/rubriques-cda/`.
6. **Prova-la abans d'enviar-la:** obre l'adreça en una finestra d'incògnit, carrega un
   informe, genera una rúbrica, descarrega el `.xlsx` i obre'l amb Fulls de càlcul.
   Comprova també que es veu la franja de logos del peu.

## Actualitzar-la

Al repositori, obre `index.html` → icona del llapis (o **Add file → Upload files** per
substituir-lo) → **Commit changes**. L'adreça no canvia.

## Llibreries de tercers

Cal posar-ho a `lib/` només si es vol funcionar sense serveis externs (vegeu
`lib/LLEGEIX-ME.txt`). Són pdf.js (Apache-2.0), JSZip (MIT o GPL-3.0) i ExcelJS (MIT).

## Logotips

Els logotips institucionals del peu de pàgina pertanyen a les seves entitats.
