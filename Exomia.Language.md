## `ITranslator`

ITranslator interface
```csharp
public interface Exomia.Language.ITranslator

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CurrentLanguage | get or set the current language | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Format(`String` format, `Object[]` args) | format a language string | 
| `void` | Load(`String` fileName) | load a translation file | 


## `Translator`

inheritdoc
```csharp
public class Exomia.Language.Translator
    : ITranslator

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CurrentLanguage | get or set the current language | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Format(`String` format, `Object[]` args) | format a language string | 
| `void` | Load(`String` fileName) | load a translation file | 


