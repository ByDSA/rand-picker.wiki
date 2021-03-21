# Class: Picker<T\>

## Type parameters

Name |
:------ |
`T` |

## Constructors

### constructor

\+ **new Picker**<T\>(`_data`: T[], `options`: [*PickerOptions*](../wiki/Home#pickeroptions)): [*Picker*](../wiki/Class:%20Picker)<T\>

**`internal`** 

#### Type parameters:

Name |
:------ |
`T` |

#### Parameters:

Name | Type |
:------ | :------ |
`_data` | T[] |
`options` | [*PickerOptions*](../wiki/Home#pickeroptions) |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:5](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L5)

## Properties

### \_data

• `Protected` **\_data**: T[]

___

### onAfterPick

• `Protected` **onAfterPick**: *undefined* \| (`t`: T) => *void*

**`internal`** 

Defined in: [Picker.ts:16](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L16)

___

### options

• `Protected` **options**: [*PickerOptions*](../wiki/Home#pickeroptions)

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

Defined in: [Picker.ts:18](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L18)

Defined in: [Picker.ts:18](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L18)

## Accessors

### data

• get **data**(): readonly T[]

**Returns:** readonly T[]

Defined in: [Picker.ts:11](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L11)

___

### length

• get **length**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:149](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L149)

___

### weight

• `Abstract`get **weight**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:44](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L44)

## Methods

### clear

▸ **clear**(): *void*

**Returns:** *void*

Defined in: [Picker.ts:140](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L140)

___

### duplicate

▸ **duplicate**(`options?`: [*PickerOptions*](../wiki/Home#pickeroptions)): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type |
:------ | :------ |
`options?` | [*PickerOptions*](../wiki/Home#pickeroptions) |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:119](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L119)

___

### getWeight

▸ **getWeight**(`obj`: T): *undefined* \| *number*

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *undefined* \| *number*

Defined in: [Picker.ts:125](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L125)

___

### innerRemove

▸ `Protected`**innerRemove**(`obj`: T, `index`: *number*): *null* \| T

**`internal`** 

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |
`index` | *number* |

**Returns:** *null* \| T

Defined in: [Picker.ts:145](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L145)

___

### pick

▸ **pick**(`n?`: *number*, `options?`: [*PickOptions*](../wiki/Home#pickoptions)): T[]

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`n` | *number* | 1 |
`options` | [*PickOptions*](../wiki/Home#pickoptions) | - |

**Returns:** T[]

Defined in: [Picker.ts:52](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L52)

___

### pickOne

▸ **pickOne**(): *undefined* \| T

**Returns:** *undefined* \| T

Defined in: [Picker.ts:20](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L20)

___

### put

▸ **put**(`element`: T, `weight?`: *number*): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`element` | T | - |
`weight` | *number* | 1 |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:46](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L46)

___

### remove

▸ **remove**(`obj`: T): *null* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *null* \| T

Defined in: [Picker.ts:132](https://github.com/ByDSA/random-picker/blob/584076b/src/Picker.ts#L132)
