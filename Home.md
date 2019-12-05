## Welcome to the WLForms wiki!

Here is a small example for a start. It is not very compact but for initial iterations I am focusing on functionality and flexibility rather than syntactic sugar.

```Mathematica

<< WLForms`

$customFieldInterpreter = Interpreter[
  "String",
  StringFreeQ["a"],
  Function  @ Failure["ConditionFailure", <|"MessageTemplate" -> "Can not contain 'a'."|>]
];

form=Form[
<|
  "number"   -> <|"Interpreter" -> "Number", "Input" -> 1|>,
  "selection"-> <|"Interpreter" -> {1->"first",2->"second"}, "Input" -> 1|>,
  "custom"     -> <|"Interpreter" -> $customFieldInterpreter|>
|>
];


Panel @ Column[{
  FieldController @ Slider @ Dynamic @ form @ "number",
  FieldController @ PopupMenu[Dynamic @ form @ "selection", form[[1, "selection", "Interpreter"]]],
  FieldController @ InputField[ Dynamic @ form @ "custom", String, ContinuousAction->True],
  FieldController @ InputField[ Dynamic @ form @ "number", Expression]
}, Spacings->1]
```

Now go to the first controller and type anything that contains an 'a' character:

![](https://i.stack.imgur.com/PsfWm.png)

We can control the form programmatically as well, try `form["custom"] = "test"` the warning should be gone. 



