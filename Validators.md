Validators 

## Usage



## Contains

```csharp
var template = "Name: { Name : Contains('B') }";
var input = "Name: Alice Name: Bob";

var result = new Tokenizer().Tokenize(template, input);

Assert.AreEqual("Bob", result.First("Name"));
```

## EndsWith

## IsDateTime

## IsDomainName

## IsEmail

## IsNotEmpty

## IsNot

## IsNumeric

## IsPhoneNumber

## IsUrl

## MaxLength

## MinLength

## StartsWith

## Creating Custom Validators