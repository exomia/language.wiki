## `ITranslator`

Interface for translator.
```csharp
public interface Exomia.Language.ITranslator

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CurrentLanguage | get or set the current language. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Format(`String` format, `Object[]` args) | format a language string. | 
| `void` | Load(`String` fileName) | load a translation file. | 


## `Translator`

A translator. This class cannot be inherited.
```csharp
public class Exomia.Language.Translator
    : ITranslator

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | Translator(`String` translationDirectory, `String` language = en) | constructor. | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CurrentLanguage | get or set the current language. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Format(`String` format, `Object[]` args) | format a language string. | 
| `void` | Load(`String` fileName) | load a translation file. | 


