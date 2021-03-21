# rand-picker - v1.0.2

## Table of contents

### Classes

- [Picker](../wiki/Class:%20Picker)

## Type aliases

### PickOptions

Ƭ **PickOptions**: *object*

#### Type declaration:

Name | Type |
:------ | :------ |
`sequential`? | *boolean* |
`unique`? | *boolean* |

Defined in: [PickOptions.ts:1](https://github.com/ByDSA/random-picker/blob/49e49ca/src/PickOptions.ts#L1)

___

### PickerOptions

Ƭ **PickerOptions**: *object*

#### Type declaration:

Name | Type |
:------ | :------ |
`removeOnPick`? | *boolean* |
`weighted`? | *boolean* |

Defined in: [PickerOptions.ts:1](https://github.com/ByDSA/random-picker/blob/49e49ca/src/PickerOptions.ts#L1)

## Functions

### newPicker

▸ **newPicker**<T\>(`data?`: T[], `options?`: [*PickerOptions*](../wiki/Home#pickeroptions)): [*Picker*](../wiki/Class:%20Picker)<T\>

#### Type parameters:

Name | Default |
:------ | :------ |
`T` | *any* |

#### Parameters:

Name | Type |
:------ | :------ |
`data` | T[] |
`options?` | [*PickerOptions*](../wiki/Home#pickeroptions) |

**Returns:** [*Picker*](../wiki/Class:%20Picker)<T\>

Defined in: [CreatePicker.ts:6](https://github.com/ByDSA/random-picker/blob/49e49ca/src/CreatePicker.ts#L6)
