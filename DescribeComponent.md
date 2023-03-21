# Shark Component Description
Let#s start with an example:

```java
@ASAPFormats(formats = {YourComponent.FORMAT_A, YourComponent.FORMAT_B})
public class YourComponent implements SharkComponent, YourFacade {
    public static final String FORMAT_A = "myApp://formatA";
    public static final String FORMAT_B = "myApp://formatB";
    ...
}
```

You component is described by a a single interface (```YourComponent```). It must implement ```SharkComponent``` but also offer all methods of your application (symbolized by ```YourFacade```). The list of your interfaces could be longer. In general, it is good idea to follow the [Facade Pattern](https://en.wikipedia.org/wiki/Facade_pattern) when sharing a software component, though.

The ```@ASAPFormats``` annotation is mandatory. All supported formats must be declared with the ```formats``` parameter. That's it. You have successfully declared your ASAP application as Shark Component. Other example(s): [CertificateExchange](https://github.com/SharedKnowledge/ASAPCertificateExchange/blob/master/src/net/sharksystem/SharkCertificateComponent.java)

That is actually a bad example. We strongly suggest to use a **single format for each application**. Nevertheless, in rare cases, more than one is necessary. Just one format is better, though.
