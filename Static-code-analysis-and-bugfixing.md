![](https://raygun.com/blog/wp-content/uploads/2016/05/logo_resharper.gif) 
![](http://www.voyalab.com/wp-content/uploads/2016/09/DV-Sonar-600x224.png)

A statikus kódanalízisre és bug-ok kijavítására a ReSharper és SonarLint programokat használtuk.<br>
Nyitottunk rá egy issue-t: [link](https://github.com/NewBoy22/Journaley/issues/4).<br>
A SonarLint beüzemelése után teljesen más hibákat találtunk, mint a ReSharpernél. Végül a ReSharper használata mellett döntöttünk.<br> Kezdetben körülbelül 3000 hibával álltunk szemben, de csak azok kijavításával foglalkoztunk, amit érdemesnek találtunk.

### Kisebb bugfixek:
* CSS redundanciák kivétele: [link](https://github.com/NewBoy22/Journaley/commit/711098878f1addaddb4c77fbce7e11fd44ee7164)
* Where + count helyett count: [link](https://github.com/NewBoy22/Journaley/commit/340b81a8d5532a2f5c6b39d87efc7f655a8b7e8d)
* Nullcheck-ek beszúrása: [link](https://github.com/NewBoy22/Journaley/commit/529031d9fc70af196c4d67f85fd43455eece5aae)
* ?? kifejezés használata, ahol lehetett: [link](https://github.com/NewBoy22/Journaley/commit/9ab0cf1faa5eaf0a6b98306420a56c4e6dad90a2). Utólag kiderült, hogy az AppVeyor nem ismerte fel a ?? kifejezést, ezért ezt a commit-ot vissza kellett vennünk.

### Nagyobb bugfixek:
* Tab-ok kicserélése 4 space-re: [link](https://github.com/NewBoy22/Journaley/commit/e10157c9fa13630c06468105434d767735afeadd)
* Sorvégi space-ek kiszedése: [link](https://github.com/NewBoy22/Journaley/commit/55cd92eee7d33f981da66eb761eae9f44d94ea16)
* Nem használt using-ok kivétele: [link](https://github.com/NewBoy22/Journaley/commit/e1a2ae7f9bc4a67713f572903a01c7787d53a1c0)
* Értékadásoknál var használata explicit típusmegadás helyett: [link](https://github.com/NewBoy22/Journaley/commit/4745102ead9bb33a836f7be0971321ad31c8fb11)
* .?Invoke használata ahol lehet: [link](https://github.com/NewBoy22/Journaley/commit/158dc9121c1b42d1bc00fabb0cccfd22d562e000)

### További infók:
* első commit: [link](https://github.com/NewBoy22/Journaley/commit/0a991ec582285ff241fcc5ff6301ec659c92c9b0)
* utolsó commit: [link](https://github.com/NewBoy22/Journaley/commit/e36ec8604a5e342c6461c8f1b33f73126f89c7ea)
* commit-ok száma: 62