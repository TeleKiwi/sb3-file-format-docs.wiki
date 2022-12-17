This page will contain documentation on attributes shared between the Stage and Sprites.

## isStage
Type: boolean
 
Is true if the object represents the stage. Here, it is always true.

## name
Type: string

Is the name of the stage, as seen in Scratch's editor.

## variables
Type: object

Contains information about global variables. Internally, global variables are defined in the stage.

### variables.[md5 encrypted name]
Type: any[]

Contains information about a variable.

Entry 0 is the variable's name. Entry 1 is always 0.

## lists
Type: object

Contains information about global lists. Internally, global lists are defined in the stage.

### lists.[md5 encrypted name]
Type: any[]

Contains information about a list.

Entry 0 is the list's name. Entry 1 is always an empty array.

## broadcasts
Type: object

Contains information about broadcasts.

### broadcasts.[md5 encrypted name]
Type: string

Contains information about a broadcast; in particular, the broadcast's name, as seen in the Scratch editor.

## blocks
Type: object

Contains information about blocks.

### blocks.[sequential number/letter]
Type: object

Contains information about a block. Block 0/a is always the first block placed in a project.

#### opcode
Type: string

Is the opcode of the block, as referenced in the Scratch VM. Is in the format CATEGORY_(BLOCK_NAME). 

#### next
Type: string

The name, not opcode, of the block directly below it. If there is no next block (e.g this block is a cap block), this field is null.

#### parent
Type: string

The name, not opcode, of the block that this operator is an argument of. If this block is unable to be used as an argument, or is not an argument at all, this field is null.

#### inputs
Type: object

An object containing information about the arguments passed to this block. If the block doesn't accept any arguments (e.g `stop this script`), this object is empty.

##### inputs.[type of argument passed]
Type: any[]

A list representing an argument passed. 

Entry 0 is either its name as in the Scratch editor or a numeric/string input.

Entry 1 is either a reference to the corresponding argument via its name/number, or null.

#### fields
Type: object

An object containing information about a variable/list a block is referencing.

##### inputs.[type of argument passed]
Type: any[]

A list representing a variable/list.  

Entry 0 is either its name as in the Scratch editor or a generic name e.g "LIST". 

Entry 1 is the variable's md5-encoded name.

### shadow
Type: boolean

A boolean dictating if the block should have a visual border in the Scratch editor (e.g for dropdown menus).

### topLevel
Type: boolean

This boolean is true if the block is the first in a stack.

### comment
Type: string

This contains a reference to an attached comment. If no comment is attached, this field does not exist.

## comments
Type: object

Contains information about comments.

### comments.[random letter]
Type: string[]

Contains information about a comment. Has multiple fields.

#### blockID
Type: string | null

The ID of the block the comment is attached to. If attached to no block, this field is null.

#### x
Type: number

The exact x position of the comment in the block editor.

#### y
Type: number

The exact y position of the comment in the block editor.

#### width
Type: number

The exact width of the comment in the block editor.

#### height
Type: number

The exact height of the comment in the block editor.

#### minimized
Type: boolean

Records if the comment has been minimized in the block editor.

#### text
Type: string | null

The text in the comment. If no text is present, this field is null.

## costumes
Type: object[]

A list of objects that represent costumes. The objecs themselves are unnamed. This field represents backdrops for the stage, but for convenience, they will be referred to as "costumes" nonetheless.

### costumes.[unnamed object]
Type: object

An object representing a costume.

#### name
Type: string

The name of the costume in the Scratch editor.

#### bitmapResolution
Type: number

If the costume should be treated as a "vector", this field is 1. Otherwise, if it should be treated as a "bitmap", this field is 2.

#### dataFormat
Type: string

Is either "svg" or "png", depending if the costume is a "vector" or a "bitmap".

#### assetID
Type: string

A md5-encoded string. Is presumably the costume name + a salt.

#### md5ext
Type: string

The name of the costume's file. Is the `assetID` field, with the extension from the `dataFormat` field appended (with a dot).

#### rotationCenterX
Type: number

Currently unknown exactly what it is, but is presumably the x-center of the costume, used for rotation.

#### rotationCenterY
Type: number

Currently unknown exactly what it is, but is presumably the y-center of the costume, used for rotation.

## sounds
Type: object[]

Contains information about the sounds in a project. The objects themselves are unnamed.

### sounds.[unnamed object]
Type: object

An object representing a sound.

#### name
Type: string

The name of the sound in the Scratch editor.

#### dataFormat
Type: string

The data format the sound is stored as. Always a .wav, even if the sound imported isn't.

#### format
Type: string

Currently unknown. Defaults to an empty string. Possibly a leftover from Scratch 2 or earlier.

#### rate
Type: number

The sample rate of the sound.

#### sampleCount
Type: number

Dividing this number by the sample rate results in the length of the song in seconds.

#### md5ext
Type: string

The name of the costume's file. Is the `assetID` field, with the extension from the `dataFormat` field appended (with a dot).

## volume
Type: number

The volume of sounds played in the sprite, where 100 = max volume. Used in the editor.

## layerOrder
Type: number

The layer the sprite is on. The stage is always on layer 0.
