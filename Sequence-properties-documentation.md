#### This documentation is aimed at modders. It displays all sequence types with their properties and their default values plus developer commentary.
#### Please do not edit it directly, but add new `[Desc("String")]` tags to the source code.
#### This file has been automatically generated for version `{DEV_VERSION}` of OpenRA.

#

## OpenRA.Mods.Cnc.Graphics

### ClassicSpriteSequence
#### This is a classic sprite sequence.
Inherits from: [`DefaultSpriteSequence`](#defaultspritesequence).


| Property | Default Value | Type | Description |
| -------- | ------------- | ---- | ----------- |
| UseClassicFacings | False | Boolean | blabla |
| Start | 0 | Integer |  |
| Length | 1 | Integer |  |
| Stride | 0 | Integer |  |
| Facings | 1 | Integer |  |
| Tick | 40 | Integer |  |
| ZOffset | 0 | Integer |  |
| ZRamp | 0 | Real Number |  |
| ShadowStart | -1 | Integer |  |
| ShadowZOffset | 0 | Integer |  |
| Frames | None | Collection of Integer |  |
| IgnoreWorldTint | False | Boolean |  |
| Scale | 1 | Real Number |  |
| FlipX | False | Boolean |  |
| FlipY | False | Boolean |  |
| Offset | 0,0,0 | float3 |  |
| BlendMode | Alpha | BlendMode |  |
| Alpha | None | Collection of Real Number |  |
| DepthSprite | None | String |  |

#

### ClassicTilesetSpecificSpriteSequence
#### This is a classic sprite sequence that is specific to a tileset.
Inherits from: [`ClassicSpriteSequence`](#classicspritesequence), [`DefaultSpriteSequence`](#defaultspritesequence).


| Property | Default Value | Type | Description |
| -------- | ------------- | ---- | ----------- |
| TilesetOverrides | None | Object | blabla |
| UseTilesetCode | False | Boolean | blabla |
| AddExtension | True | Boolean | blabla |
| UseTilesetExtension | False | Boolean | blabla |
| UseClassicFacings | False | Boolean | blabla |
| Start | 0 | Integer |  |
| Length | 1 | Integer |  |
| Stride | 0 | Integer |  |
| Facings | 1 | Integer |  |
| Tick | 40 | Integer |  |
| ZOffset | 0 | Integer |  |
| ZRamp | 0 | Real Number |  |
| ShadowStart | -1 | Integer |  |
| ShadowZOffset | 0 | Integer |  |
| Frames | None | Collection of Integer |  |
| IgnoreWorldTint | False | Boolean |  |
| Scale | 1 | Real Number |  |
| FlipX | False | Boolean |  |
| FlipY | False | Boolean |  |
| Offset | 0,0,0 | float3 |  |
| BlendMode | Alpha | BlendMode |  |
| Alpha | None | Collection of Real Number |  |
| DepthSprite | None | String |  |

#

## OpenRA.Mods.Common.Graphics

### FileNotFoundSequence
#### This is an implementation for internal use.

#

### DefaultSpriteSequence
#### This is a default sprite sequence.

| Property | Default Value | Type | Description |
| -------- | ------------- | ---- | ----------- |
| Start | 0 | Integer |  |
| Length | 1 | Integer |  |
| Stride | 0 | Integer |  |
| Facings | 1 | Integer |  |
| Tick | 40 | Integer |  |
| ZOffset | 0 | Integer |  |
| ZRamp | 0 | Real Number |  |
| ShadowStart | -1 | Integer |  |
| ShadowZOffset | 0 | Integer |  |
| Frames | None | Collection of Integer |  |
| IgnoreWorldTint | False | Boolean |  |
| Scale | 1 | Real Number |  |
| Reverses | False | Boolean |  |
| Transpose | False | Boolean |  |
| FlipX | False | Boolean |  |
| FlipY | False | Boolean |  |
| Offset | 0,0,0 | float3 |  |
| BlendMode | Alpha | BlendMode |  |
| Combine | None | Object |  |
| Alpha | None | Collection of Real Number |  |
| AlphaFade | False | Boolean |  |
| DepthSprite | None | String |  |
| DepthSpriteFrame | 0 | Integer |  |
| DepthSpriteOffset | 0,0 | 2D Real Number |  |
| EmbeddedPalette | None | String |  |

#

### TilesetSpecificSpriteSequence
#### This is a sprite sequence specific to a tileset.
Inherits from: [`DefaultSpriteSequence`](#defaultspritesequence).


| Property | Default Value | Type | Description |
| -------- | ------------- | ---- | ----------- |
| TilesetOverrides | False | Boolean |  |
| UseTilesetCode | False | Boolean |  |
| AddExtension | False | Boolean |  |
| UseTilesetExtension | False | Boolean |  |
| Start | 0 | Integer |  |
| Length | 1 | Integer |  |
| Stride | 0 | Integer |  |
| Facings | 1 | Integer |  |
| Tick | 40 | Integer |  |
| ZOffset | 0 | Integer |  |
| ZRamp | 0 | Real Number |  |
| ShadowStart | -1 | Integer |  |
| ShadowZOffset | 0 | Integer |  |
| Frames | None | Collection of Integer |  |
| IgnoreWorldTint | False | Boolean |  |
| Scale | 1 | Real Number |  |
| FlipX | False | Boolean |  |
| FlipY | False | Boolean |  |
| Offset | 0,0,0 | float3 |  |
| BlendMode | Alpha | BlendMode |  |
| Alpha | None | Collection of Real Number |  |
| DepthSprite | None | String |  |

#

