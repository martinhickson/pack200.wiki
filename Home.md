Pack200 v11.0.0 has now been released, which achieves compatibility with existing normalized jars.

This work is on the branch named "11", i.e. "git checkout 11" after cloning.  Eclipse project
files are included for convenience only, but the plan is to update the build to use Maven shortly.

To build the jar:  

```
cd bin && jar cf pack200-11.0.2-SNAPSHOT.jar *
```

Pack200 is useful for this JDK 17-compatible fork of IcedTea-Web: https://github.com/martinhickson/IcedTea-Web-1/tree/1.8

