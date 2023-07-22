
This token type is more or less the base of this language. Code containers kinda describe themselfes, just a container for code. This code can then be interpreted in different interpretation modes, but the most common one is the "InterpretNormalMode". A code container is build up out of curly brackets, "{" marks the beginning of a code container, while "}" marks the end. Here is an example for a code container token:
```
{
    code;
}
```
Code containers can contain every type of token. E.g. can a code container contain another code container.

```
{									
    code;										
    {										
        code inside a code container inside a code container;		
    }										
}										
```

