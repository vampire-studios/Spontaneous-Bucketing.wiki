# Mod Compatibility : Bucket Type

## My mod add a fluid, how do I add it as a bucket type?

**namespace** = namespace of the id of your fluid.

**path** = path of the id of your fluid.

You need to add a Translation key for your fluid "block.**namespace**.**path**".

You will also need to add a texture at "assets/**namespace**/texture/item/buckets/vanilla/**path**.png". Examples : [here](https://github.com/vampire-studios/Spontaneous-Bucketing/tree/master/src/main/resources/assets/minecraft/textures/item/buckets/vanilla)

That's all of your bucket act like a vanilla one.