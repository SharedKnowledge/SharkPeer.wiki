# Shark Component Description
Let's start with an example:

```java
@ASAPFormats(formats = {YourComponent.FORMAT_A, YourComponent.FORMAT_B})
public class YourComponent implements SharkComponent, YourFacade {
    public static final String FORMAT_A = "myApp://formatA";
    public static final String FORMAT_B = "myApp://formatB";
    ...
}
```

You component is described by a a single interface (```YourComponent```). It must implement ```SharkComponent``` and will usually offer another interfaces that describes all specific methods offered by your application (```YourFacade```). [Facade Pattern](https://en.wikipedia.org/wiki/Facade_pattern) is really a good thing.

The ```@ASAPFormats``` annotation is mandatory. All supported formats must be declared with the ```formats``` parameter. That's it. You have successfully declared your ASAP application as Shark Component. 

# Example
SharkPKI project provides a Public Key Infrastrcuture as Shark Component. Its features are explained in a single interfaces, [SharkPKIComponent](https://github.com/SharedKnowledge/SharkPKI/blob/master/src/net/sharksystem/pki/SharkPKIComponent.java)

That is actually a bad example. We strongly suggest to use a **single format for each application**. Nevertheless, in rare cases, more than one is necessary. Just one format is better, though.
