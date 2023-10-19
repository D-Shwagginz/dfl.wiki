# Data
## Types
Here is a list of all the data types with the head-type number they are:
| Name | Head-Type Number |
| --- | --- |
| Empty | 0 |
| Sound | 1 |
| Graphic | 2 |
| Palette | 3 |

## Empty
The Empty Data type doesn't contain any data.

## Sound
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| sample_rate | 0 | 4 | U32 | The sample rate of the sound |
| samples_num | 4 | 4 | U32 | The number of samples in the sound |
| bits_per_sample | 8 | 2 | U16 | The number of bits per each sample |
| | | | | |
| samples -- if bits_per_sample is 8 | 10 | samples_num | U8[samples_num] | The array of samples |
| samples -- if bits_per_sample is 16 | 10 | 2 * samples_num | U16[samples_num] | The array of samples |

## Graphic
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| width | 0 | 4 | U32 | The width of the graphic |
| height | 4 | 4 | U32 | The height of the graphic |
| x_offset | 8 | 2 | I16 | The x offset of the graphic |
| y_offset | 10 | 2 | I16 | The y offset of the graphic |
| colors_byte_size | 12 | 1 | U8 | The byte size of colors_size |
| colors_size | 13 | colors_byte_size | colors_byte_size-Dependent | The size of colors |
| colors | 13 + colors_byte_size | colors_size | [color](https://github.com/D-Shwagginz/dfl/wiki/Data/#color)[colors_size] | The array of colors | 
| pixel_data | 13 + colors_byte_size + colors_size | [pixel data](https://github.com/D-Shwagginz/dfl/wiki/Data/#pixel-data)-Dependent | [pixel data](https://github.com/D-Shwagginz/dfl/wiki/Data/#pixel-data)[[pixel data](https://github.com/D-Shwagginz/dfl/wiki/Data/#pixel-data)-Dependent] | The array of pixel data |

### color
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| r | 0 | 1 | U8 | The red value of the color |
| g | 1 | 2 | U8 | The green value of the color |
| b | 2 | 3 | U8 | The blue value of the color |

### pixel data
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| has_data | 0 | 1 | U8 | 1 if the following pixel data contains color data |
| same_color_len_byte_size | 1 | 1 | U8 | The byte size of same_color_len |
| same_color_len | 2 | same_color_len_byte_size | same_color_len_byte_size-Dependent | The length of the duplicate data in a row |
| | | | | |
| color_index if has_data = 1 | 2 + same_color_len_byte_size | color_byte_size | color_byte_size-Dependent | The index of the color into the array of colors |

## Palette
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| size_byte_size | 0 | 1 | U8 | The byte size of size|
| size | 1 | size_byte_size | size_byte_size-Dependent | The size of colors |
| colors | 1 + size_byte_size | size | [color](https://github.com/D-Shwagginz/dfl/wiki/Data/#color)[size] | The array of colors

## PalGraphic
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| width | 0 | 4 | U32 | The width of the graphic |
| height | 4 | 4 | U32 | The height of the graphic |
| color_byte_size | 8 | 1 | U8 | The byte size of the colors in pixel_data |
| pixel_data | 9 | [pixel data](https://github.com/D-Shwagginz/dfl/wiki/Data/#pixel-data)-Dependent | [pixel data](https://github.com/D-Shwagginz/dfl/wiki/Data/#pixel-data)[[pixel data](https://github.com/D-Shwagginz/dfl/wiki/Data/#pixel-data)-Dependent] | The array of pixel data |