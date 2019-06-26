To ease development of a new operator class, use our tools `sakura-op-skeleton` and `sakura-sandbox`.
Here is a sample run.

```console
$ sakura-op-skeleton ./my-operator
How many inputs should this operator class accept? 1
How many outputs should this operator class have? 1
How many parameters should this operator class have? 1
What kind of parameter is parameter 1? [1|2|3|4|5|help] help
Possible parameter kinds currently are:
1: tag-based input column selection (combobox)
2: numeric input column selection (combobox)
3: text (string) input column selection (combobox)
4: float input column selection (combobox)
5: other kind of combobox
What kind of parameter is parameter 1? [1|2|3|4|5|help] 1
How many custom parameter tabs will your operator provide? 1

Working...
Operator class skeleton was generated in directory: ./my-operator
$
```

At this step, you get a fully functional operator skeleton, that you may
already expose with a sandbox:

```console
$ sakura-sandbox ./my-operator
Found operator.py in top-level directory.
Remote sakura platform is: https://sakura-platform.liglab.fr
Declaring operator "OpSkeleton123465" on remote sakura platform... done.
You can now use Web GUI at https://sakura-platform.liglab.fr to test you operator(s).
You can modify the source code in another terminal, and use the operator instance
reload button on the web GUI to test your changes.
Hit ^C to stop this sandbox. 
```