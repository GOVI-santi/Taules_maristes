# ✖️🧮 Les taules de multiplicar - Jocs de Càlcul per a la Berta

Aplicació web interactiva dissenyada perquè nens i nenes de primària (com la Berta) puguin estudiar, practicar i dominar les **taules de multiplicar del 1 al 10** de forma autònoma, visual i divertida.

L'aplicació és 100% autocontinguda en un sol fitxer HTML i es pot jugar directament des de qualsevol dispositiu (ordinador, tauleta, iPad o mòbil) sense necessitat d'instal·lar res ni de tenir servidor.

---

## 🌐 Com jugar en línia (GitHub Pages)
Un cop pujada al repositori de GitHub, pots activar **GitHub Pages** per jugar directament des del navegador:
1. Ves a **Settings** > **Pages** del repositori.
2. A **Source / Branch**, selecciona la branca `main` (carpeta `/ (root)`) i fes clic a **Save**.
3. En uns segons tindràs l'enllaç actiu per obrir-lo des de qualsevol mòbil, tauleta o ordinador.

També es pot obrir localment fent doble clic sobre `index.html`.

---

## 🎮 Modes de Joc (per Dificultat)

### 1. Dificultat 1: Completa la taula 📝
* **Objectiu**: Triar una taula del 1 al 10 i escriure els resultats que falten.
* **Opcions**:
  * Casella marcada (*"Endevinar la taula sencera"*): mostra els 10 buits de la taula del 1 al 10.
  * Casella desmarcada: mostra la taula sencera amb **3 posicions aleatòries** buides per endevinar i la resta resoltes.
* **Navegació ràpida**: Es pot passar d'una casella a la següent prement `Enter`.

### 2. Dificultat 2: Tria la resposta 🎯
* **Objectiu**: 10 rondes ràpides amb 4 opcions possibles per escollir el resultat correcte.
* **Selecció múltiple de taules**: Permet marcar una sola taula, diverses taules combinades (per exemple, la del 3, la del 5 i la del 7) o totes alhora (`🎲 Totes`).
* **Resum final**: Mostra la puntuació sobre 10, confeti si s'encerta tot o gairebé tot, i la llista de multiplicacions fallades per repassar.

### 3. Dificultat 3: Arrossega i completa 🃏
* **Objectiu**: Arrossegar cada targeta taronja amb el resultat al seu lloc corresponent.
* **Compatible amb ratolí i pantalla tàctil**: Funciona tant en ordinador com en tauleta o mòbil.
* **Selecció múltiple de taules**: Si es tria una sola taula, surten les 10 operacions en ordre; si es trien diverses taules o totes, es generen 10 multiplicacions barrejades.

### 4. Dificultat 4: Escriu el resultat ⌨️
* **Objectiu**: 10 rondes on cal escriure directament el resultat sense pistes.
* **Teclat en pantalla**: Inclou un teclat numèric integrat per jugar còmodament des de tauleta o mòbil, a més del teclat físic.
* **Selecció múltiple de taules**: Permet combinar tantes taules com es vulgui.

---

## 📚 Repàs de Taules i Estadístiques 📊

* **Repassa cada taula (1 al 10)**: Des del menú principal es pot entrar a qualsevol taula per veure-la sencera, clicar sobre cada resultat taronja per amagar-lo/descobrir-lo o amagar-los tots de cop (`🙈 Amagar totes`).
* **Estrelles de progrés**: Cada taula mostra estrelles al menú segons el percentatge d'encerts acumulat.
* **Estadístiques (`localStorage`)**: Desa automàticament al navegador els encerts i intents de cada taula del 1 al 10, amb opció d'esborrar-les quan es vulgui.

---

## 📁 Estructura del Projecte

```text
├── index.html   <- Aplicació web interactiva completa (HTML + CSS + JS)
└── README.md    <- Documentació del projecte
```

---

Designed by Berta Vinent & Santi Gonzalez · Powered by Antigravity
