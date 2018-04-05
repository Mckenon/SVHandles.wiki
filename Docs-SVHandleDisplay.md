## `SVHandleDisplay`

Abstract class which can be inherited in order to add ``[SVHandle]`` functionality to any Type.
```csharp
public abstract class SVHandleDisplay
```

> Properties

| Type | Name     | Summary                                    |
|------|----------|--------------------------------------------|
| `int`  | Priority | Int used when no specific type is defined. |
|`Type`|ExecutingType|The type in which this display is responsible for drawing.|

> Methods

|Type|Name|Summary|Arguments|
|----|----|-------|---------|
|`void`|Draw|The actual method that will be called to draw the object.|`SVArgs` args, `ref object` value|