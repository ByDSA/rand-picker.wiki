# Class: Picker<T\>

## Type parameters

Name |
:------ |
`T` |

## Constructors

### constructor

\+ **new Picker**<T\>(`_data`: T[], `options`: [*PickerOptions*](../wiki/Home#pickeroptions)): [*Picker*](../wiki/Class:%20Picker)<T\>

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

Defined in: [Picker.ts:5](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L5)

## Properties

### \_data

• `Protected` **\_data**: T[]

___

### onAfterPick

• `Protected` **onAfterPick**: *undefined* \| (`t`: T) => *void*

Defined in: [Picker.ts:14](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L14)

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

Defined in: [Picker.ts:16](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L16)

Defined in: [Picker.ts:16](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L16)

## Accessors

### data

• get **data**(): readonly T[]

**Returns:** readonly T[]

Defined in: [Picker.ts:10](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L10)

___

### length

• get **length**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:146](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L146)

___

### weight

• `Abstract`get **weight**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:42](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L42)

## Methods

### clear

▸ **clear**(): *void*

**Returns:** *void*

Defined in: [Picker.ts:138](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L138)

___

### duplicate

▸ **duplicate**(`options?`: [*PickerOptions*](../wiki/Home#pickeroptions)): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type |
:------ | :------ |
`options?` | [*PickerOptions*](../wiki/Home#pickeroptions) |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:117](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L117)

___

### getWeight

▸ **getWeight**(`obj`: T): *undefined* \| *number*

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *undefined* \| *number*

Defined in: [Picker.ts:123](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L123)

___

### innerRemove

▸ `Protected`**innerRemove**(`obj`: T, `index`: *number*): *null* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |
`index` | *number* |

**Returns:** *null* \| T

Defined in: [Picker.ts:142](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L142)

___

### pick

▸ **pick**(`n?`: *number*, `options?`: [*PickOptions*](../wiki/Home#pickoptions)): T[]

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`n` | *number* | 1 |
`options` | [*PickOptions*](../wiki/Home#pickoptions) | - |

**Returns:** T[]

Defined in: [Picker.ts:50](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L50)

___

### pickOne

▸ **pickOne**(): *undefined* \| T

**Returns:** *undefined* \| T

Defined in: [Picker.ts:18](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L18)

___

### put

▸ **put**(`element`: T, `weight?`: *number*): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`element` | T | - |
`weight` | *number* | 1 |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [Picker.ts:44](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L44)

___

### remove

▸ **remove**(`obj`: T): *null* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *null* \| T

Defined in: [Picker.ts:130](https://github.com/ByDSA/random-picker/blob/4284bca/src/Picker.ts#L130)
