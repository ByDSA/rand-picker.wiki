[rand-picker v2.1.0](../wiki/Home) / Picker

# Class: Picker\<T\>

## Type parameters

• **T**

## Implements

- `Picker`\<`T`\>

## Properties

### onAfterPick

> **onAfterPick**: `undefined` \| (`t`) => `void`

#### Implementation of

`IPicker.onAfterPick`

#### Source

[SimplePicker/Picker.ts:45](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L45)

## Accessors

### data

> `get` **data**(): `T`[]

#### Returns

`T`[]

#### Source

[SimplePicker/Picker.ts:106](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L106)

***

### length

> `get` **length**(): `number`

#### Returns

`number`

#### Source

[SimplePicker/Picker.ts:91](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L91)

***

### options

> `get` **options**(): `Readonly`\<`Required`\<[`PickerOptions`](../wiki/Type.PickerOptions)\>\>

#### Returns

`Readonly`\<`Required`\<[`PickerOptions`](../wiki/Type.PickerOptions)\>\>

#### Source

[SimplePicker/Picker.ts:111](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L111)

## Methods

### clear()

> **clear**(): `void`

#### Returns

`void`

#### Implementation of

`IPicker.clear`

#### Source

[SimplePicker/Picker.ts:85](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L85)

***

### duplicate()

> **duplicate**(`options`?): [`Picker`](../wiki/Class.Picker)\<`T`\>

#### Parameters

• **options?**: [`PickerOptions`](../wiki/Type.PickerOptions)

#### Returns

[`Picker`](../wiki/Class.Picker)\<`T`\>

#### Source

[SimplePicker/Picker.ts:95](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L95)

***

### filter()

> **filter**(...`filters`): `T`[]

#### Parameters

• ...**filters**: `Filter`\<`T`\>[]

#### Returns

`T`[]

#### Implementation of

`IPicker.filter`

#### Source

[SimplePicker/Picker.ts:28](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L28)

***

### pick()

> **pick**(`n`, `options`): `T`[]

#### Parameters

• **n**: `number`= `1`

• **options**: [`PickOptions`](../wiki/Type.PickOptions)\<`T`\>= `DefaultPickOptions`

#### Returns

`T`[]

#### Implementation of

`IPicker.pick`

#### Source

[SimplePicker/Picker.ts:47](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L47)

***

### pickOne()

> **pickOne**(`options`?): `undefined` \| `T`

#### Parameters

• **options?**: [`PickOptions`](../wiki/Type.PickOptions)\<`T`\>

#### Returns

`undefined` \| `T`

#### Implementation of

`IPicker.pickOne`

#### Source

[SimplePicker/Picker.ts:65](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L65)

***

### put()

> **put**(`item`): [`Picker`](../wiki/Class.Picker)\<`T`\>

#### Parameters

• **item**: `T`

#### Returns

[`Picker`](../wiki/Class.Picker)\<`T`\>

#### Source

[SimplePicker/Picker.ts:69](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L69)

***

### remove()

> **remove**(`obj`): `undefined` \| `T`

#### Parameters

• **obj**: `T`

#### Returns

`undefined` \| `T`

#### Implementation of

`IPicker.remove`

#### Source

[SimplePicker/Picker.ts:76](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/SimplePicker/Picker.ts#L76)
