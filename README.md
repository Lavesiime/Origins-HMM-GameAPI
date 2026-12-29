# Origins-HMM-GameAPI

## Overview

A C# port of the [RSDKv5 GameAPI](https://github.com/RSDKModding/RSDKv5-GameAPI), adapted for use with HedgeModManager codes with _Sonic 3 & Knuckles_ within _Sonic Origins_.

This library provides access to the Retro Engine through C# code, allowing developers to modify existing game behaviour, create custom gameplay mechanics, and introduce entirely new objects and functionality without requiring separately compiled DLLs.

## Features

As opposed to building a mod in C++, requiring a proper development enviroment, this library only requires HedgeModManager in order to be used. As such, setup is very lightweight, and mods are simply plain-text source files that get compiled on game startup, rather than DLLs which must be built externally.

<!-- Being a HedgeModManager library, codes can be incorporated with other HMM libraries as well, such as the Reflection or AudioRedirection libraries, in order to achieve -->

While the library is originally based on the C++ API, it's adapted to C# conventions, including properties, indexers, operator overloading, and references. Many data types are able to utilised in flexible ways through custom properties. For example, given that the Retro Engine often uses 16.16 fixed-point numbers, custom abstractions are provided for them, allowing intuitive arithmetic.

```cs
// Convert the values from whole numbers to fixed-point positions
Vector2 vector = Vector2.FromWhole(72, 96);

// Increase the y value by 1.5 pixels by accessing the entire value at once
vector.y += 0x18000;

// Increase the x value by 2.5 pixels by accessing the whole and fractional parts separately
vector.x.whole += 2;     // Increase the whole by 2..
vector.x.frac  += 0x8000 // And increase the fractional component by 0.5

// Restore the x value to its original value, using floats instead of hexadecimal
vector.x -= 2.5f;
```

One powerful feature of the library is the ability to use C# functions within existing C++ object state machines. A function can be declared inside C#, and then simply assigned to a C++ object's state with the `Set` method. An example of giving the player a custom ability can be seen below, as well as inside the [Examples](#examples) folder.

```cs
private static void Custom_Peelout(void* entity)
{
	Player* player = (Player*)player;
	
	// Make the player perform a high jump instead of a Peelout
	player->state.Set(Player.State_Air);
	player->onGround = false;
	player->velocity.y = -0x80000;
	player->animator.SetAnimation(player->aniFrames, Player.Animation.SpringDiagonal, false, 0);
}

// [...]

// Get the player, and set their peelout function to our custom function
player->statePeelout.Set(Custom_Peelout);
```

(..TODO: Elaborate more, say some more cool stuff and make better examples too..)


## Usage

For developing a mod utilising this library, it is recommended to place this library in _Sonic Origins's_ mods work folder, which is located at `/mods/.hedgemm/work/Codes/`. From there, the library can be used in any codes with `#include "RSDKv5Helpers" noemit` for the core library, or `#import "Sonic3ku_[Object]"` for a specific _Sonic 3K_ object.

When releasing a mod, the relevant library files should be packaged with the mod. Multiple code files can be included in a `mod.ini` by simply splitting their filenames with a comma. For exammple, `CodeFile="Codes.hmm, RSDKv5.hmm, Sonic3Ku_Player.hmm"` would include the code files `Codes.hmm`, `RSDKv5.hmm`, and `Sonic3Ku_Player.hmm`.

> [!NOTE]
> In the future, this library may be included within HedgeModManager's built-in code libraries, so none of these steps would be required. Until that happens, however, the above steps are the best method.

## Examples

The [Examples](./Examples/) folder contains a several sample codes that demonstrate ways the API can be used. Refer to that folder for more information.

## Credits

- [The RSDKModding Team](https://github.com/RSDKModding) - The original GameAPI this project is based upon.
- [Jd](https://github.com/Jdaslepre) - The original foundation for this, from their own [RSDKv5-Projections](https://github.com/Jdaslepre/RSDKv5-Projections) C# bindings.
  - While the majority of the code was rewritten, the library's `StateMachine` and `Entity.GetEntities` are based on their original implementation.

<!-- 
# Sonic 3 & Knuckles Mappings

should this go in the Sonic3ku folder? Not sure where a good spot to mention it here is..

Along with the general RSDKv5 engine bindings, some object classes are defined inside the "Sonic3ku" folder. Each object's filename matches its internal object name, where the library name for that object is the same name with "Sonic3ku_" prefixed (ie `Sonic3ku_Player` for the `Player` object).

-->
