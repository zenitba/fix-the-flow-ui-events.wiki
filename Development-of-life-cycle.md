### Analyseren 🔎
ik begon als eerst te onderzoeken wat zijn nou ui events en hoe ik dat kan toepassen in de opdracht.
### Ontwerpen📝
<img width="390" alt="Schermafbeelding 2023-02-01 om 23 27 54" src="https://user-images.githubusercontent.com/112856019/216178141-e7dc17ca-dada-4caf-826d-f2893f6fa441.png">

<img width="400" alt="Schermafbeelding 2023-02-01 om 23 27 26" src="https://user-images.githubusercontent.com/112856019/216178067-63b7579c-7a58-422b-be43-42e637bdbcd2.png">

### Bouwen 🛠️

1 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 16 28" src="https://user-images.githubusercontent.com/112856019/216176066-8b4c38a3-4f3b-4855-bfff-f577c0233527.png">
<img width="300" alt="Schermafbeelding 2023-02-02 om 14 40 23" src="https://user-images.githubusercontent.com/112856019/216340381-a2e6d4ad-75ac-401c-83e5-a5dffe794f88.png">

```js
let frontend = document.querySelector('a:nth-of-type(1)')
frontend.addEventListener('click', rotationHandler)
frontend.addEventListener('animationend', rotationHandler)
function rotationHandler() {
  frontend.classList.toggle('rotate')
}
```

Deze interactie heb ik gemaakt met een frontend.addEventListener('click', rotationHandler).


2 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 17 03" src="https://user-images.githubusercontent.com/112856019/216176163-9e9d934a-c9ec-4637-ac58-4f0e5c196449.png">
<img width="300" alt="Schermafbeelding 2023-02-02 om 14 41 00" src="https://user-images.githubusercontent.com/112856019/216340538-893ce5c3-d55a-41cd-9643-e2e86b67e0c6.png">

design.addEventListener('click', yellowHandler)

3 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 17 35" src="https://user-images.githubusercontent.com/112856019/216176256-84039243-1c2c-43b0-b88b-27456b40091e.png">
<img width="303" alt="Schermafbeelding 2023-02-02 om 14 41 29" src="https://user-images.githubusercontent.com/112856019/216340641-7632336a-636a-4b1d-987e-6368b8fd3ae4.png">

and.addEventListener('dblclick', violetHandler)


4 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 17 56" src="https://user-images.githubusercontent.com/112856019/216176329-648f3336-d8f8-48e5-95d1-121b973a86d0.png">
<img width="300" alt="Schermafbeelding 2023-02-02 om 14 41 54" src="https://user-images.githubusercontent.com/112856019/216340729-7e833e7e-3cb5-47ca-b001-2b92b6722e52.png">

development.addEventListener('animationend', spinningHandler)


5 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 18 16" src="https://user-images.githubusercontent.com/112856019/216176384-70ce6869-ef16-4ce8-b7f5-24c802236d8b.png">
<img width="300" alt="Schermafbeelding 2023-02-02 om 14 43 15" src="https://user-images.githubusercontent.com/112856019/216341049-4f6dc3d1-3724-4400-977f-a61c57c870ee.png">

sprint5.addEventListener('click', shakingHandler)


6 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 18 41" src="https://user-images.githubusercontent.com/112856019/216176467-f27d9e19-3755-4530-8d9c-b01de6502e71.png">
<img width="300" alt="Schermafbeelding 2023-02-02 om 14 43 36" src="https://user-images.githubusercontent.com/112856019/216341123-f58ccecf-aa56-4c6a-ac3c-2f897cd5abd8.png">

fix.addEventListener('click', verticalHandler)


7 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 19 16" src="https://user-images.githubusercontent.com/112856019/216176573-8436df41-d2f3-472d-b0cc-942c10201f16.png">
<img width="301" alt="Schermafbeelding 2023-02-02 om 14 44 04" src="https://user-images.githubusercontent.com/112856019/216341252-bceabc4f-a1b7-4326-b496-fb0f2b640c03.png">

the.addEventListener('click', horizontalHandler)


8 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 19 49" src="https://user-images.githubusercontent.com/112856019/216176669-3124b4fa-67e6-43c8-9823-f5bbecb6e55a.png">
<img width="301" alt="Schermafbeelding 2023-02-02 om 14 45 05" src="https://user-images.githubusercontent.com/112856019/216341425-54334058-2ca3-41b2-bbed-1bbae5750126.png">

flow.addEventListener('click', discoHandler)


9 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 20 14" src="https://user-images.githubusercontent.com/112856019/216176743-a9a96193-338f-4485-81b5-b0ac88e5bfcb.png">
<img width="300" alt="Schermafbeelding 2023-02-02 om 14 46 08" src="https://user-images.githubusercontent.com/112856019/216341700-9a293791-398e-4c84-96b5-60d2123c076d.png">

user.addEventListener('click', squareHandler)

10 <img width="300" alt="Schermafbeelding 2023-02-01 om 23 20 32" src="https://user-images.githubusercontent.com/112856019/216176791-66266357-26bf-451f-8e4a-8815cbe7752f.png">
<img width="300" alt="Schermafbeelding 2023-02-02 om 14 46 44" src="https://user-images.githubusercontent.com/112856019/216341797-ecaa28f9-25ac-4522-9045-3709164d57fe.png">

flashing.addEventListener('click', flashHandler)


### Integreren 🖊️
mijn website staat op mijn GitHub. Helaas las ik te laat dat je na elk gemaakte user event even moest comitten en pushen. Dit heb ik dus niet gedaan, maar ik heb wel dmv comments heel duidelijk staan welke code bij welke knop hoort.

### Testen👩🏽‍💻
Mijn website staat online op GitHub.
https://zenitba.github.io/fix-the-flow-ui-events/#fix
