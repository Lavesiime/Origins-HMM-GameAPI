# Origins-HMM-GameAPI

A version of the [RSDKv5 GameAPI](https://github.com/RSDKModding/RSDKv5-GameAPI), adapted as a C# HedgeModManager code library for _Sonic 3 & Knuckles_ inside _Sonic Origins_.
Allows writing custom code to interact with the game, from changing the behaviour of existing objects to adding entirely new ones, while only using HedgeModManager codes instead of compiled DLLs.

Along with the general RSDKv5 engine bindings, some object classes are defined inside the "Sonic3ku" folder. Each object's filename matches its internal object name, where the library name for that object is the same name with "Sonic3ku_" prefixed (ie `Sonic3ku_Player` for the `Player` object).
