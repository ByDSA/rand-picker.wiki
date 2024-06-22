[rand-picker v2.1.0](../wiki/Home) / WeightPicker

# Class: WeightPicker\<T\>

## Type parameters

• **T**

## Implements

- `Picker`\<`T`\>

## Constructors

### new WeightPicker()

> **new WeightPicker**\<`T`\>(`innerData`, `options`?): [`WeightPicker`](../wiki/Class.WeightPicker)\<`T`\>

#### Parameters

• **innerData**: `T`[]

• **options?**: [`PickerOptions`](../wiki/Type.PickerOptions)

#### Returns

[`WeightPicker`](../wiki/Class.WeightPicker)\<`T`\>

#### Source

[WeightPicker/Picker.ts:15](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L15)

## Properties

### onAfterPick

> **onAfterPick**: `undefined` \| (`t`) => `void`

#### Implementation of

`IPicker.onAfterPick`

#### Source

[WeightPicker/Picker.ts:55](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L55)

## Accessors

### data

> `get` **data**(): `T`[]

#### Returns

`T`[]

#### Source

[WeightPicker/Picker.ts:147](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L147)

***

### length

> `get` **length**(): `number`

#### Returns

`number`

#### Source

[WeightPicker/Picker.ts:25](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L25)

***

### options

> `get` **options**(): `Readonly`\<`Required`\<[`PickerOptions`](../wiki/Type.PickerOptions)\>\>

#### Returns

`Readonly`\<`Required`\<[`PickerOptions`](../wiki/Type.PickerOptions)\>\>

#### Source

[WeightPicker/Picker.ts:30](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L30)

***

### weight

> `get` **weight**(): `number`

#### Returns

`number`

#### Source

[WeightPicker/Picker.ts:90](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L90)

## Methods

### clear()

> **clear**(): `void`

#### Returns

`void`

#### Implementation of

`IPicker.clear`

#### Source

[WeightPicker/Picker.ts:151](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L151)

***

### duplicate()

> **duplicate**(`options`?): [`WeightPicker`](../wiki/Class.WeightPicker)\<`T`\>

#### Parameters

• **options?**: [`PickerOptions`](../wiki/Type.PickerOptions)

#### Returns

[`WeightPicker`](../wiki/Class.WeightPicker)\<`T`\>

#### Source

[WeightPicker/Picker.ts:133](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L133)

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

[WeightPicker/Picker.ts:34](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L34)

***

### fixWeights()

> **fixWeights**(...`fixers`): `void`

#### Parameters

• ...**fixers**: `WeightFixer`\<`T`\>[]

#### Returns

`void`

#### Source

[WeightPicker/Picker.ts:44](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L44)

***

### getWeight()

> **getWeight**(`obj`): `undefined` \| `number`

#### Parameters

• **obj**: `T`

#### Returns

`undefined` \| `number`

#### Source

[WeightPicker/Picker.ts:112](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L112)

***

### pick()

> **pick**(`n`, `options`?): `T`[]

#### Parameters

• **n**: `number`

• **options?**: [`PickOptions`](../wiki/Type.PickOptions)\<`T`\>

#### Returns

`T`[]

#### Implementation of

`IPicker.pick`

#### Source

[WeightPicker/Picker.ts:57](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L57)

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

[WeightPicker/Picker.ts:85](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L85)

***

### put()

> **put**(`item`, `weight`): [`WeightPicker`](../wiki/Class.WeightPicker)\<`T`\>

#### Parameters

• **item**: `T`

• **weight**: `number`= `1`

#### Returns

[`WeightPicker`](../wiki/Class.WeightPicker)\<`T`\>

#### Source

[WeightPicker/Picker.ts:102](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L102)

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

[WeightPicker/Picker.ts:121](https://github.com/ByDSA/rand-picker/blob/2ad687ea373ddbdeb06efb81b7e4447eb3a6bf72/src/WeightPicker/Picker.ts#L121)
