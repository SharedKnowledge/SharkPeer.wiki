# Initialize your component
Some software requires initialization, e.g. a database must be opened, some encryption key retrieved. Some software does not require any initialization process at all. That is not what we talk about.

We talk about means to allow others to use your component. You have to provide a factory ([Factory pattern](https://en.wikipedia.org/wiki/Factory_method_pattern) is a good thing). 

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