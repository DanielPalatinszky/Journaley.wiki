CI beüzemelése:

1. Travis:
    * nyitottunk rá egy ISSUE-t [link](https://github.com/NewBoy22/Journaley/issues/1)
    * a .travis.yml fájlt commitoltuk [link](https://github.com/NewBoy22/Journaley/commit/4b9d9253dcb39c84578411c477f89d847aac0d5b)
    * Tomi update-elte a gitignore fájlt
    * de sehogy sem akart a Mono-n lefordulni a C# kód, ezért hagytuk is.
2. AppVeyor:
    * nyitottunk rá egy ISSUE-t [link](https://github.com/NewBoy22/Journaley/issues/3)
    * első próbára ez sem futott le mert nem tudta betölteni a nuget package-eket
    * az appveyor.yml fájlt commitoluk [link](https://github.com/NewBoy22/Journaley/commit/53f7c9dde13e50acb4270d07ed9cb4bf790c0cd8)
    * Tomi ismét update-elte a gitignore fájlt
    * ebben a fájlban a build előtt engedélyeztük a nuget restore-t
    * így már lefordult a program és 22 tesztből 8 átment és 14 elhasalt ==> WIN!!!
![results](http://i65.tinypic.com/2iqnvc4.jpg)