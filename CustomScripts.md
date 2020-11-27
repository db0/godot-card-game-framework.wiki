<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CustomScripts

**Extends:** [Reference](../Reference)

## Description

This class contains very custom scripts definitionsa for objects that need them

The definition happens via object name

## Method Descriptions

### custom\_script

```gdscript
func custom_script(object, subject = null) -> void
```

This fuction executes custom scripts

It relies on the definition of each script being based the object's name
Therefore the only thing we need, is the object itself to grab its name
And to have a self-reference in case it affects itself

You can pass a predefined subject, but it's optional.