[rand-picker v1.1.0](../wiki/Home) / Picker

# Class: `abstract` Picker\<T\>

## Type parameters

• **T**

## Properties

### onAfterPick

> **onAfterPick**: `undefined` \| (`t`) => `void`

#### Source

[Picker.ts:21](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L21)

***

### throwDart()

> `abstract` **throwDart**: (`dart`) => `undefined` \| `T`

#### Parameters

• **dart**: `number`

#### Returns

`undefined` \| `T`

#### Source

[Picker.ts:23](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L23)

## Accessors

### data

> `get` **data**(): readonly `T`[]

#### Returns

readonly `T`[]

#### Source

[Picker.ts:17](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L17)

***

### length

> `get` **length**(): `number`

#### Returns

`number`

#### Source

[Picker.ts:174](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L174)

***

### weight

> `get` `abstract` **weight**(): `number`

#### Returns

`number`

#### Source

[Picker.ts:52](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L52)

## Methods

### clear()

> **clear**(): `void`

#### Returns

`void`

#### Source

[Picker.ts:164](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L164)

***

### duplicate()

> **duplicate**(`options`?): [`Picker`](../wiki/Class.Picker)\<`T`\>

#### Parameters

• **options?**: [`PickerOptions`](../wiki/Type.PickerOptions)

#### Returns

[`Picker`](../wiki/Class.Picker)\<`T`\>

#### Source

[Picker.ts:138](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L138)

***

### getWeight()

> **getWeight**(`obj`): `undefined` \| `number`

#### Parameters

• **obj**: `T`

#### Returns

`undefined` \| `number`

#### Source

[Picker.ts:148](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L148)

***

### pick()

> **pick**(`n`, `options`): `T`[]

#### Parameters

• **n**: `number`= `1`

• **options**: [`PickOptions`](../wiki/Type.PickOptions)= `DefaultPickOptions`

#### Returns

`T`[]

#### Source

[Picker.ts:61](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L61)

***

### pickOne()

> **pickOne**(): `undefined` \| `T`

#### Returns

`undefined` \| `T`

#### Source

[Picker.ts:25](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L25)

***

### put()

> **put**(`element`, `_weight`): [`Picker`](../wiki/Class.Picker)\<`T`\>

#### Parameters

• **element**: `T`

• **\_weight**: `number`= `1`

#### Returns

[`Picker`](../wiki/Class.Picker)\<`T`\>

#### Source

[Picker.ts:54](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L54)

***

### remove()

> **remove**(`obj`): `null` \| `T`

#### Parameters

• **obj**: `T`

#### Returns

`null` \| `T`

#### Source

[Picker.ts:155](https://github.com/ByDSA/rand-picker/blob/54da4774d54ed1647ab70e28e9e3b61f853b4fc8/src/Picker.ts#L155)
