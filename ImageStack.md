## ImageStack class

Class to represent time-series of 3D stacks. Should have flexibility to accommodate both xyz-t as well as xyt-z ordered data. Furthermore there should be the possibility for images to be either grey-scale or RGB. For color images we constrain the stack to one layout, probably by-pixel (R0-G0-B0-R1-G1-B1-...) rather than planar (R0-R1-R2-G0-G1-G2-B0-B1-B2).

A bigger question is how we deal with differences in bit-depth. To allow meaningful image calculations and ingestion of different common types, probably 8-bits/pixel/channel, 16-bits/pixel/channel as well as 32bit-float/pixel/channel should be supported. However, we will assume linearity in each space, i.e. that the linear addition of two intensities will get the desired effect of having the added output intensity. The question then becomes if we provide 3 different public image classes, with a common internal generic base-class (to avoid code duplication) or one public generic class. Since there is no way to constrain generic type parameters to numeric types, the latter solution is far from ideal. The former solution however requires, that each [[plugin|Plugin Architecture]] type interface provides three methods for the three different image stack classes which is especially problematic for load plugins. So maybe some hybrid architecture, with an ImageStackInterface that informs about type and that can be passed as a function parameter works best, albeit looking a bit messy:

```C#

internal class IMStackBase<T>
{
  //general code here
}

public interface IImageStack
{
  ImageType ImType {get;}
}

public class ImageStack8 : IMStackBase<byte>, IImageStack
{
  public ImageType ImType
  {
    get{return ImageType.8bit;}
  }
}

//somewhere else
IImageStack LoadImage(string filename)
{
  //open and process file
  return image as IImageStack;
}

```
