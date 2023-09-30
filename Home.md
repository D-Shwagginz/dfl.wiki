A DFL file contains two things, a header, and portions.

Portions are made up of two parts, the head, and the [data](https://github.com/D-Shwagginz/dfl/wiki/Data). 

# DFL Format:
## Header
| Name | Position | Length | Type | Description |
| --- | --- | --- | --- | --- |
| identifier | 0x00 | 4 | String | The UTF-8 characters ".DFL" |
| data_num | 0x04 | 4 | U32 | The number of portions in the DFL |

## Portion
### Head
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| type | 0 | 1 | U8 | The data type of the portion |
| name_length | 1 | 1 | U8 | The length of the portion's name |
| name | 2 | name_length | String | The name of the portion. The max name length is 255 characters |
### Data
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| data | 2 + name_length | [Data](https://github.com/D-Shwagginz/dfl/wiki/Data)-Dependent | [Data](https://github.com/D-Shwagginz/dfl/wiki/Data) | The data of the portion |