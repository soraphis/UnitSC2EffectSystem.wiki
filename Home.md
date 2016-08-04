Welcome to the UnitSC2EffectSystem wiki!

I'll try to describe a bit what I've done, what the problem is, what the alternatives are and so on.
I really hope it's understandable.

### The Problem this Project tries to Solve

So first, lets describe the problem, which this project tries to solve.

Imagine your working on a game with many different units, attacks and so on (like an RTS). Now Imagine your team has very few programmers but many designers. Where the designers want to create simple effects, like projectiles damaging on impact or whatever, but they have no clue from coding. 

So this project aims to create a unity-inspector interface where you can easily config things like visual effects, damage type, missile speed or whatever.

Ideally you'd want to have those things Serializable to create Prefabs or put them in an database or whateve.

### Why a simple Scriptable Object does not work

The first thought could be "Ok, lets create a class inheriting from ScriptableObject, lets call it 'DamageEffect' with a few fields for the parameters of the effect".

Well it is possible, but you need to be carefull:

You'd share references between the ScriptableObjects:

> Say you'd have a Damage effect for every unit. So if your Marauder attacks it applies the "Marauder (Damage)" effect. Now player 1 upgrades its Marauders, but since there is just 1 component for marauders which the enemy team uses as well they'd profite from the upgrade too! Lets say you Buff the damage of one of your units, same effect.
>
> What this means is: We need a way to separate the data from the ScriptableObjects, but we want to have the possibility to make some kind of Prefabs.

___
At this point, i should mention that is is indeed Possible to do waaaaay easier than i've done.
___

### Architecture

Ok, i'm tired, but i want to let you know what i've actually done:

So the logic can be found in 'Assets/Soraphis/EffectSystem/Effect.cs'. The file has less than 50 Lines of Code, but it nearly all you'd need. (But as said above: the aim is to provide a nice Inspector-Interface)

*note: there are parts of the code that are genetically grown to what they are now, since i had to fiddle a bit with unity's serialization limitations*

    Effects.cs > IEffectData

At first i created an abstract class `IEffectData`. it has to be serializable, and Clonable.

"Dafuq? Clonable? but don't you know you should not use that?". yeah i know, i know. Clonable should not be used, because you can't be sure if its a deep or a shallow copy, but i hope that someone who uses this will stick to my convention.

classes deriving from `IEffectData`, are pure data holder classes. When cloned, they should clone everything - except "Finished" (finished is an indicator if an effect was handled - should never be true for effect-prefabs).

    Effects.cs > Effect

Classes deriving from `Effect` will contain the actual logic, where you can work with the stuff in your EffectData, and you get always the "unit" (GameObject with `EffectHandlerComponent`) that processes the effect.

    Effects.cs > RuntimeEffect

To make these two classes (or better the subclasses of those two) a pair. There is the class RuntimeEffect. This is the core of this project because the most work was to implement a PropertyDrawer for it, and to serialize the attributes for Effect and IEffectData. (since both are abstract classes, you can't (per default) assign things in the inspector if its into an field of an abstract class or interface, and unity won't serialize it :/)

for convenient reasons this is cloneable too. it returns a new RuntimeEffect object, with the same Effect-reference (since its using an ScriptableObject we actually want to have the same reference), and a clone of the effectdata where I hope that a user will make EffectData.Clone() returning a deep copy :/

___

An implementation of this is shown in the Assets/Soraphis/EffectSystem/Example/ExampleDamageEffect.cs

   ExampleDamageEffect.cs > DamageEffectData

there is a class deriving from IEffectData, as we can see its fields hold pure data, and beside the clone method (which makes a deep copy (since all the fields are ValueTypes thers nothing more to do))

   ExampleDamageEffect.cs > DamageEffect

The class which derives from Effect needs two Attributes. The first one should be obvious [\[CreateAssetMenu\]](https://docs.unity3d.com/ScriptReference/CreateAssetMenuAttribute.html)

the second one is used in my above-mentioned propery drawer. [EffectData] has an attribute from type `Type`. Your ApplyEffect method should be able to handle all classes deriving from the type you put in there.

    EffectHandlerComponent.cs > EffectHandlerComponent

Well, the interesting part of this file is the Update and Apply method (barely 10 Lines of Code).
the rest is used to make the field "Effects" serializable (see interface ISerializationCallbackReceiver and [this](http://answers.unity3d.com/questions/783456/solution-how-to-serialize-interfaces-generics-auto.html#answer-783561)). 






