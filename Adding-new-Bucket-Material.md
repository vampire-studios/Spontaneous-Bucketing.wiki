# Adding new Bucket Material

First you need to create an instance of BucketMaterial, you need to pass a minimum of 2 args : 
- the Bucket Material Id
- the Item the Bucket Material is made of.
- (Optional) a color for the material. (No color means vanilla like buckets)
- (Optional) Style, (need to finish this)

Then you simply register it, example using gold: 
```Registry.register(BucketRegistry.BUCKETS, new Identifier("gold"), new BucketMaterial(new Identifier("gold"), Items.GOLD_INGOT, 0xf5ef42));```

The only thing remaining to do is to add a translation key: item."namespace of the material id".bucket."path of the material id"