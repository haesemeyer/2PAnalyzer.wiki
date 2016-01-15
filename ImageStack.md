## ImageStack class

Class to represent time-series of 3D stacks. Should have flexibility to accommodate both xyz-t as well as xyt-z ordered data. Furthermore there should be the possibility for images to be either grey-scale or RGB. For color images we constrain the stack to one layout, probably by-pixel (R0-G0-B0-R1-G1-B1-...) rather than planar (R0-R1-R2-G0-G1-G2-B0-B1-B2).

To allow meaningful image calculations and ingestion of different common types, probably 8-bits/pixel/channel, 16-bits/pixel/channel as well as 32bit-float/pixel/channel should be supported. However, we will assume linearity in each space, i.e. that the linear addition of two intensities will get the desired effect of having the added output intensity.

The question is how we deal with these differences in bit-depth on the implementation side. As far as intended basic operations for the image class are concerned, these would likely work the same for all bit-depths. Hence there should be a generic class that provides these operations **independent** of bit depth. At the same time there is no facility in place to restrict the generic type to `byte, ushort, float` or even numbers in general but image manipulations on arbitrary types are rather meaningless. The proposal would therefore be that the generic image class implements a property that identifies the bit-depth of the underlying image. This property could then be used by [[plugins|Plugin Architecture]] to interpret the image data, which will be referenced by a pointer. In this case the plugin interfaces would simply require implementation of a method accepting/returning generic image stacks. Alternatively, plugin interfaces (except for loading files) could always ask for the implementation of three overloaded methods ingesting instantiations of the template class with `byte, ushort, float` as the type parameters. However, this becomes rather complicated since it might indeed make sense for some plugins to allow passing of different image types as different function parameters. Therefore, the generic solution is currently preferred:

```C#

public class ImageStack<T>
{

  public IntPtr ImageData{get; private set;}

  public ImageType ImType{get; private set;}
}

//somewhere else
void AddC<T>(ImageStack<T> im, T c)
{
  if(im.ImType == ImageType.8bit)
  {
    byte* imageData = (byte*)im.ImageData;
    //loop over imageData adding c to each pixel
  }
  //etc....
}

```
