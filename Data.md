# Data
## Types
Here is a list of all the data types with the head-type number they are:
| Name | Head-Type Number |
| --- | --- |
| Empty | 0 |
| Sound | 1 |

## Empty
The Empty Data type doesn't contain any data.

## Sound
| Name | Offset | Size | Type | Description |
| --- | --- | --- | --- | --- |
| sample_rate | 0 | 4 | U32 | The sample rate of the sound |
| samples_num | 4 | 4 | U32 | The number of samples in the sound |
| bits_per_sample | 8 | 2 | U16 | The number of bits per each sample |
| samples if bits_per_sample is 8 | 10 | samples_num | U8 | The array of samples |
| samples if bits_per_sample is 16 | 10 | 2 * samples_num | U16 | The array of samples |