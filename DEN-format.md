Volume, projection and other types of data are typically stored in the format called DEN, that is format for storing 3D series of the raw little endian values of one of the following types: uint16_t, float32 or float64. There is 6byte header containing three uint16_t numbers representing dimy, dimx, dimz in this order. Then follows a series of the data. The value representing the position (ix,iy,iz) in the volume has flat index ix + iy*dimx + iz*dimy*dimz, therefore the data are in row major order.

This format is sometimes also called Dennerlein format, probably after the German CT researcher, Dr.Ing. Frank Dennerlein.

In the KCT we use the following extension to the original format:

In the original format, the file with the header (0,0,0) is valid as long as it has just 6bytes and no data part. This is used in extended version, that is able to represent data with larger dimension than uint16_t. The header in this format is 18bytes and it starts with (0,0,0) or (0,0,1) and continues by (dimy, dimx, dimz) of uint32_t values. Format with initial part of header (0,0,0) has the same row major alignment of the remaining sequence of data, while the format with initial part of header (0,0,1) will have a flat index 

![formula](https://render.githubusercontent.com/render/math?math=e^{i \pi}) 

$$iy + ix*dimy + iz*dimx*dimz$$ 

so that it represents column major alignment. 


