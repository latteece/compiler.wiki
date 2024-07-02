A rule is a sequence of [commands](Commands) with a given name that will be executed together in the DDNet client's map editor.

> [!NOTE]
> All of your rules must be defined after your last [macro definition](Macro). If you are not using macros, ignore this note.

The name of the rule must be given between brackets `[` `]` as in DDNet rules language. The the [commands](Commands) can be written under the name of the rule (instead of the suspension points) as follows:

```
[My rule name]

<command>

<command>

...
```

> [!TIP]
> The name of the rule should be short but explain what is the aimed result of it.
