### Nagyban megnehezítette a unit tesztek készítését, hogy az "üzleti logika" jelentős része a windows form alkalmazásban a form-okban lett megírva (code behind). Ezért nehezen lehetett találni olyan kódot, melyet lehet is tesztelni. Annyira merev az alkalmazás architektúrája, hogy a kérdéses részek kiszervezés a form-okból csak komoly változtatások árán valósulhatott volna meg (átszervezve az egész alkalmazás struktúráját).(UPDATE: találtunk egy viszonylag egyszerű megoldást amivel lehet tesztelni a form-okat, de a refaktorálást nem váltja ki.)(UPDATE2: mivel a wrapperes megoldás nem ment windows 10-en ezért még sem jó.)

### Unit tesztek készítése után mindig megvizsgáltuk a kódlefedettséget, amely folyamatosan nőtt.
### Kezdeti lefedettség:
![](https://cloud.githubusercontent.com/assets/9095068/25536097/c272f8a6-2c39-11e7-88b4-a908fbea9201.png)

### A commit-ok és a lefedettség változások:
* [Entry star, photo and tag tests](https://github.com/NewBoy22/Journaley/commit/3f6f7f9184f507e5137db3f93d44e4eec8eb2c9f)
   <br/>![](https://cloud.githubusercontent.com/assets/9095068/25540468/7369a482-2c4b-11e7-80b1-a582a969f9c5.png)
* [test HasPassword, IsEmptyEntry](https://github.com/NewBoy22/Journaley/commit/9b860aae9c31b7679e53dfcc1422aff2d02dfee1)
   <br/>![](https://cloud.githubusercontent.com/assets/17437870/25615024/2ed024da-2f35-11e7-8bf9-cd6c80044dba.png)
* [coded UI test](https://github.com/NewBoy22/Journaley/commit/19c0959942b02b236ea6b5693155ad93e77851ab)<br/>
[test Entry starred and entry tags](https://github.com/NewBoy22/Journaley/commit/2cb6dfc036ed0834af230c08be55a0d380434abd)
   <br/>![](https://cloud.githubusercontent.com/assets/17437622/25706282/42c9b0f8-30e0-11e7-8ec6-fc05b3c33e8c.png)

