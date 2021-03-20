[rand-picker](../README.md) / Picker

# Class: Picker<T\>

## Type parameters

Name |
:------ |
`T` |

## Table of contents

### Constructors

- [constructor](picker.md#constructor)

### Properties

- [\_data](picker.md#_data)
- [onAfterPick](picker.md#onafterpick)
- [options](picker.md#options)
- [throwDart](picker.md#throwdart)

### Accessors

- [data](picker.md#data)
- [length](picker.md#length)
- [weight](picker.md#weight)

### Methods

- [clear](picker.md#clear)
- [duplicate](picker.md#duplicate)
- [getWeight](picker.md#getweight)
- [innerRemove](picker.md#innerremove)
- [pick](picker.md#pick)
- [pickOne](picker.md#pickone)
- [put](picker.md#put)
- [remove](picker.md#remove)

## Constructors

### constructor

\+ **new Picker**<T\>(`_data`: T[], `options`: PickerOptions): [*Picker*](picker.md)<T\>

#### Type parameters:

Name |
:------ |
`T` |

#### Parameters:

Name | Type |
:------ | :------ |
`_data` | T[] |
`options` | PickerOptions |

**Returns:** [*Picker*](picker.md)<T\>

Defined in: [Picker.ts:5](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L5)

## Properties

### \_data

• `Protected` **\_data**: T[]

___

### onAfterPick

• `Protected` **onAfterPick**: *undefined* \| (`t`: T) => *void*

Defined in: [Picker.ts:14](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L14)

___

### options

• `Protected` **options**: PickerOptions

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

Defined in: [Picker.ts:16](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L16)

Defined in: [Picker.ts:16](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L16)

## Accessors

### data

• get **data**(): readonly T[]

**Returns:** readonly T[]

Defined in: [Picker.ts:10](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L10)

___

### length

• get **length**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:146](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L146)

___

### weight

• `Abstract`get **weight**(): *number*

**Returns:** *number*

Defined in: [Picker.ts:42](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L42)

## Methods

### clear

▸ **clear**(): *void*

**Returns:** *void*

Defined in: [Picker.ts:138](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L138)

___

### duplicate

▸ **duplicate**(`options?`: PickerOptions): [*Picker*](picker.md)<T\>

#### Parameters:

Name | Type |
:------ | :------ |
`options?` | PickerOptions |

**Returns:** [*Picker*](picker.md)<T\>

Defined in: [Picker.ts:117](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L117)

___

### getWeight

▸ **getWeight**(`obj`: T): *undefined* \| *number*

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *undefined* \| *number*

Defined in: [Picker.ts:123](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L123)

___

### innerRemove

▸ `Protected`**innerRemove**(`obj`: T, `index`: *number*): *null* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |
`index` | *number* |

**Returns:** *null* \| T

Defined in: [Picker.ts:142](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L142)

___

### pick

▸ **pick**(`n?`: *number*, `options?`: PickOptions): T[]

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`n` | *number* | 1 |
`options` | PickOptions | - |

**Returns:** T[]

Defined in: [Picker.ts:50](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L50)

___

### pickOne

▸ **pickOne**(): *undefined* \| T

**Returns:** *undefined* \| T

Defined in: [Picker.ts:18](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L18)

___

### put

▸ **put**(`element`: T, `weight?`: *number*): [*Picker*](picker.md)<T\>

#### Parameters:

Name | Type | Default value |
:------ | :------ | :------ |
`element` | T | - |
`weight` | *number* | 1 |

**Returns:** [*Picker*](picker.md)<T\>

Defined in: [Picker.ts:44](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L44)

___

### remove

▸ **remove**(`obj`: T): *null* \| T

#### Parameters:

Name | Type |
:------ | :------ |
`obj` | T |

**Returns:** *null* \| T

Defined in: [Picker.ts:130](https://github.com/ByDSA/random-picker/blob/bb84e59/src/Picker.ts#L130)
