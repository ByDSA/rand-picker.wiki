# Class: Picker<T\>

## Type parameters

Name |
:------ |
`T` |

## Properties

### throwDart

• `Abstract` **throwDart**: (`dart`: *number*) => *undefined* \| T

#### Type declaration:

▸ (`dart`: *number*): *undefined* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`dart` | *number* |

**Returns:** *undefined* \| T

Defined in: [Picker.ts:25](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L25)

Defined in: [Picker.ts:25](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L25)

## Accessors

### data

• get **data**(): readonly T[]

**Returns:** readonly T[]

Defined in: [Picker.ts:18](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L18)

___

### length

• get **length**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:156](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L156)

___

### weight

• `Abstract`get **weight**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:51](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L51)

## Methods

### clear

▸ **clear**(): *void*

**Returns:** *void*

Defined in: [Picker.ts:147](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L147)

___

### duplicate

▸ **duplicate**(`options?`: [*PickerOptions*](../wiki/Home#pickeroptions)): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type |
:------ | :------ |
`options?` | [*PickerOptions*](../wiki/Home#pickeroptions) |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:126](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L126)

___

### getWeight

▸ **getWeight**(`obj`: T): *undefined* \| *number*

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *undefined* \| *number*

Defined in: [Picker.ts:132](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L132)

___

### pick

▸ **pick**(`n?`: *number*, `options?`: [*PickOptions*](../wiki/Home#pickoptions)): T[]

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`n` | *number* | 1 |
`options` | [*PickOptions*](../wiki/Home#pickoptions) | - |

**Returns:** T[]

Defined in: [Picker.ts:59](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L59)

___

### pickOne

▸ **pickOne**(): *undefined* \| T

**Returns:** *undefined* \| T

Defined in: [Picker.ts:27](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L27)

___

### put

▸ **put**(`element`: T, `weight?`: *number*): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`element` | T | - |
`weight` | *number* | 1 |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:53](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L53)

___

### remove

▸ **remove**(`obj`: T): *null* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *null* \| T

Defined in: [Picker.ts:139](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L139)
