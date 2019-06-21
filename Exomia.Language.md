# <code>ITranslator</code>

Interface for translator.
```csharp
public interface Exomia.Language.ITranslator

```

## Properties

<details><summary><code>String</code> CurrentLanguage</summary><h3>Summary:</h3><p>get or set the current language.</p><hr /></details>

___
## Methods

<details><summary><code>String</code> Format(<code>String</code> format, <code>Object[]</code> args)</summary><h3>Summary:</h3><p>format a language string.</p><h3>Parameter:</h3><p><ul><li><code>format</code> - language string.</li><li><code>args</code> - arguments.</li></ul></p><hr /></details>
<details><summary><code>void</code> Load(<code>String</code> fileName)</summary><h3>Summary:</h3><p>load a translation file.</p><h3>Parameter:</h3><p><ul><li><code>fileName</code> - fileName.</li></ul></p><hr /></details>

___
# <code>Translator</code>

A translator. This class cannot be inherited.
```csharp
public class Exomia.Language.Translator
    : ITranslator

```

## Constructors

<details><summary><code>.ctor</code> Translator(<code>String</code> translationDirectory, <code>String</code> language = en)</summary><h3>Summary:</h3><p>constructor.</p><h3>Parameter:</h3><p><ul><li><code>translationDirectory</code> - translationDirectory.</li><li><code>language</code> - (Optional) language.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>String</code> CurrentLanguage</summary><h3>Summary:</h3><p>get or set the current language.</p><hr /></details>

___
## Methods

<details><summary><code>String</code> Format(<code>String</code> format, <code>Object[]</code> args)</summary><h3>Summary:</h3><p>format a language string.</p><h3>Parameter:</h3><p><ul><li><code>format</code> - language string.</li><li><code>args</code> - arguments.</li></ul></p><hr /></details>
<details><summary><code>void</code> Load(<code>String</code> fileName)</summary><h3>Summary:</h3><p>load a translation file.</p><h3>Parameter:</h3><p><ul><li><code>fileName</code> - fileName.</li></ul></p><hr /></details>

___
