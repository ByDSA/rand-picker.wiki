# Class: Picker<T\>

## Type parameters

Name |
:------ |
`T` |

## Properties

### options

• `Protected` **options**: *Readonly*<[*PickerOptions*](../wiki/Home#pickeroptions)\>

Defined in: [Picker.ts:8](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L8)

___

### throwDart

• `Abstract` **throwDart**: (`dart`: *number*) => *undefined* \| T

#### Type declaration:

▸ (`dart`: *number*): *undefined* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`dart` | *number* |

**Returns:** *undefined* \| T

Defined in: [Picker.ts:22](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L22)

Defined in: [Picker.ts:22](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L22)

## Accessors

### data

• get **data**(): readonly T[]

**Returns:** readonly T[]

Defined in: [Picker.ts:15](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L15)

___

### length

• get **length**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:153](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L153)

___

### weight

• `Abstract`get **weight**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:48](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L48)

## Methods

### clear

▸ **clear**(): *void*

**Returns:** *void*

Defined in: [Picker.ts:144](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L144)

___

### duplicate

▸ **duplicate**(`options?`: [*PickerOptions*](../wiki/Home#pickeroptions)): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type |
:------ | :------ |
`options?` | [*PickerOptions*](../wiki/Home#pickeroptions) |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:123](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L123)

___

### getWeight

▸ **getWeight**(`obj`: T): *undefined* \| *number*

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *undefined* \| *number*

Defined in: [Picker.ts:129](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L129)

___

### pick

▸ **pick**(`n?`: *number*, `options?`: [*PickOptions*](../wiki/Home#pickoptions)): T[]

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`n` | *number* | 1 |
`options` | [*PickOptions*](../wiki/Home#pickoptions) | - |

**Returns:** T[]

Defined in: [Picker.ts:56](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L56)

___

### pickOne

▸ **pickOne**(): *undefined* \| T

**Returns:** *undefined* \| T

Defined in: [Picker.ts:24](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L24)

___

### put

▸ **put**(`element`: T, `weight?`: *number*): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`element` | T | - |
`weight` | *number* | 1 |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:50](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L50)

___

### remove

▸ **remove**(`obj`: T): *null* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *null* \| T

Defined in: [Picker.ts:136](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L136)
