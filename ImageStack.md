## ImageStack class

Class to represent time-series of 3D stacks. Should have flexibility to accommodate both xyz-t as well as xyt-z ordered data. Furthermore there should be the possibility for images to be either grey-scale or RGB. For color images we constrain the stack to one layout, probably by-pixel (R0-G0-B0-R1-G1-B1-...) rather than planar (R0-R1-R2-G0-G1-G2-B0-B1-B2).

To allow meaningful image calculations and ingestion of different common types, probably 8-bits/pixel/channel, 16-bits/pixel/channel as well as 32bit-float/pixel/channel should be supported. However, we will assume linearity in each space, i.e. that the linear addition of two intensities will get the desired effect of having the added output intensity.

To support different bit-depth with as little code-duplication as possible, the idea would be to implement an abstract base-class which has routines to perform required memory management and holds an `IntPtr` to the relevant data. Three derived classes will then manage image data with the different bit depth, by exposing the image data in the form of `byte*, ushort*, float*` as well as providing the necessary constructor logic to request the required amount of memory from the base-class. For convenience the base-class will expose a property indicating the image type. [[Plugin interfaces||Plugin Architecture]] will expose methods that have the abstract base-class as parameters/return values. At the same time plugins should be required to expose which types of images they are able to handle.


```C#

public abstract class ImageStack : IDisposable
{

  protected IntPtr _imageData;

  public ImageType ImType{get; private set;}
}

public class ImageStack8 : ImageStack
{
  public byte* ImageData
  {
    get{ return (byte*)_imageData;}
  }
  //...
}

//in some plugin
void FilterImage(ImageStack im)
{
  if(im.ImType == ImageType.8bit)
  {
    var im8 = im as ImageStack8;
  }
  //etc....
}

```
