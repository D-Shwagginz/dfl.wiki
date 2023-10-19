## .DFL file format layout

```
- DFL

    1. Header

        1. identifier
            - Position: 0x00
            - Length: 4
            - Type: String
            - Description: The UTF-8 characters ".DFL"

        2. portions
            - Position: 0x04
            - Length: 4
            - Type: U32
            - Description: The number of portions in the DFL

    2. Portions[data_num]

        1. type
            - Offset: 0
            - Size: 1
            - Type: U8
            - Description: The data type of the portion

        2. name_length
            - Offset: 1
            - Size: 1
            - Type: U8
            - Description: The length of the portion's name

        3. name
            - Offset: 2
            - Size: name_length
            - Type: String
            - Description: The name of the portion. The max name length is 255 characters

        4. data
            - Offset: 2 + name_length
            - Size: Data-Dependent
            - Type: Data
            - Description: The data of the portion
```

## Data types format layouts

### Empty
```
- Empty
    NULL
```

### Sound
```
- Sound

    1. sample_rate
        - Offset: 0
        - Size: 4
        - Type: U32
        - Description: The sample rate of the sound

    2. samples_num
        - Offset: 4
        - Size: 4
        - Type: U32
        - Description: The number of samples in the sound

    3. bits_per_sample
        - Offset: 8
        - Size: 2
        - Type: U16
        - Description: The number of bits per each sample

    4. 
        - samples | if bits_per_sample == 8
            - Offset: 10
            - Size: samples_num
            - Type: U8[samples_num]
            - Description: The array of samples

        - samples | if bits_per_sample == 16
            - Offset: 10
            - Size: 2 * samples_num
            - Type: U16[samples_num]
            - Description: The array of samples
```

### Graphic
```
- Graphic
    
    1. width
        - Offset: 0
        - Size: 4
        - Type: U32
        - Description: The width of the graphic

    2. height
        - Offset: 4
        - Size: 4
        - Type: U32
        - Description: The height of the graphic

    3. x_offset
        - Offset: 8
        - Size: 2
        - Type: I32
        - Description: The x offset of the graphic

    4. height
        - Offset: 10
        - Size: 2
        - Type: I32
        - Description: The y offset of the graphic

    5. colors_byte_size
        - Offset: 12
        - Size: 1
        - Type: U8
        - Description: The byte size of colors_size

    6. colors_size
        - Offset: 13
        - Size: colors_byte_size
        - Type: colors_byte_size-Dependent
        - Description: The size of colors

    7. colors
        - Offset: 13 + colors_byte_size
        - Size: colors_size
        - Type: color[colors_size]
        - Description: The array of colors

    8. pixel_data
        - Offset: 13 + colors_byte_size + colors_size
        - Size: pixel_data-Dependent
        - Type: pixel data[pixel data-Dependent]
        - Description: The array of pixel data

    - color

        1. r
            - Offset: 0
            - Size: 1
            - Type: U8
            - Description: The red value of the color

        2. g
            - Offset: 1
            - Size: 1
            - Type: U8
            - Description: The green value of the color

        3. b
            - Offset: 2
            - Size: 1
            - Type: U8
            - Description: The blue value of the color

    - pixel data

        1. has_data
            - Offset: 0
            - Size: 1
            - Type: U8
            - Description: 1 if the following pixel data contains color data

        2. same_color_len_byte_size
            - Offset: 1
            - Size: 1
            - Type: U8
            - Description: The byte size of same_color_len

        3. same_color_len
            - Offset: 2
            - Size: same_color_len_byte_size
            - Type: same_color_len_byte_size-Dependent
            - Description: The length of the duplicate data in a row

        4. 
            - color_index | if has_data == 1
                - Offset: 2 + same_color_len_byte_size
                - Size: color_byte_size
                - Type: color_byte_size-Dependent
                - Description: The index of the color into the array of colors

            - color_index | if has_data == 0
                NULL
```

### Palette
```
- Palette
    
    1. size_byte_size
        - Offset: 0
        - Size: 1
        - Type: U8
        - Description: The byte size of size

    2. size
        - Offset: 1
        - Size: size_byte_size
        - Type: size_byte_size-Dependent
        - Description: The size of colors

    3. size
        - Offset: 1 + size_byte_size
        - Size: size
        - Type: [color](https://github.com/D-Shwagginz/dfl/wiki/Data/#color)[size]
        - Description: The array of colors
```

### PalGraphic
```
- PalGraphic
    
    1. width
        - Offset: 0
        - Size: 4
        - Type: U32
        - Description: The width of the graphic

    2. height
        - Offset: 4
        - Size: 4
        - Type: U32
        - Description: The height of the graphic

    3. color_byte_size
        - Offset: 8
        - Size: 1
        - Type: U8
        - Description: The byte size of the colors in pixel_data

    4. pixel_data
        - Offset: 9
        - Size: pixel_data-Dependent
        - Type: pixel data[pixel data-Dependent]
        - Description: The array of pixel data
```