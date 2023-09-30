# Data
## Types
Here is a list of all the data types with the head-type number they are:
| Name | Head-Type Number |
| --- | --- |
| Empty | 0 |
| Sound | 1 |
| Graphic | 2 |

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
| colors_byte_size | 8 | 1 | U8 | The byte size of colors_size |
| | | | | |
| colors_size -- if colors_byte_size is 1 | 9 | 1 | U8 | The size of colors |
| colors_size -- if colors_byte_size is 2 | 9 | 2 | U16 | The size of colors |
| colors_size -- if colors_byte_size is 4 | 9 | 4 | U32 | The size of colors |
| colors_size -- if colors_byte_size is 8 | 9 | 8 | U64 | The size of colors |
| | | | | |
| colors | 9 + Size of colors_size | colors_size | [color](https://github.com/D-Shwagginz/dfl/wiki/Data/#color)[colors_size] | The array of colors | 
color_data | 9 + Size of colors_size + colors_size | [color data](https://github.com/D-Shwagginz/dfl/wiki/Data/#color-data)-Dependent

### color
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| r | 0 | 1 | U8 | The red value of the color
| g | 1 | 2 | U8 | The green value of the color
| b | 2 | 3 | U8 | The blue value of the color

### color data
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| has_data | 0 | 1 | U8 | 1 if the following pixel data contains color data |
| same_color_len_byte_size | 1 | 1 | U8 | The byte size of same_color_len |
| | | | | |
| same_color_len -- if same_color_len_byte_size is 1 | 2 | 1 | U8 | The length of the duplicate data in a row |
| same_color_len -- if same_color_len_byte_size is 2 | 2 | 2 | U16 | The length of the duplicate data in a row |
| same_color_len -- if same_color_len_byte_size is 4 | 2 | 4 | U32 | The length of the duplicate data in a row |
| same_color_len -- if same_color_len_byte_size is 8 | 2 | 8 | U64 | The length of the duplicate data in a row |
| | | | | |

#### Color index if has_data = 1
#### if has_data == 0, this data would be (alpha = 0)/null/void to show transparency
| | | | | |
| --- | --- | --- | --- | --- |
| color_index -- if color_byte_size is 1 | 2 + Size of same_color_len | 1 | U8 | The index of the color into the array of colors |
| color_index -- if color_byte_size is 2 | 2 + Size of same_color_len | 2 | U16 | The index of the color into the array of colors |
| color_index -- if color_byte_size is 4 | 2 + Size of same_color_len | 4 | U32 | The index of the color into the array of colors |
| color_index -- if color_byte_size is 8 | 2 + Size of same_color_len | 8 | U64 | The index of the color into the array of colors |
| | | | | |