# Initialize your component
Who could better describe the creation of your application then you? You do not want to explain others how to do this? Even if you would: Would you like to read lengthy explanations of others? I do not think so.

Fortunately, there is design pattern for that: [Factory pattern](https://en.wikipedia.org/wiki/Factory_method_pattern). You provide code that sets up your applications. That code is in a factory object.

```java
public class YourComponentFactory implements SharkComponentFactory {
    @Override
    public SharkComponent getComponent() {
        YourComponent yourComponentInstance = …;
       // do your initialization / creation
        return yourComponentInstance;
    }
}
```