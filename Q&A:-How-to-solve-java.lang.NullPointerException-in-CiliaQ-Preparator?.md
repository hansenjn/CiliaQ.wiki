# Q&A: How to solve java.lang.NullPointerException in CiliaQ Preparator?

<p align="center">
<i>Answer provided on 22nd of December 2022.</i>
</p>

## The problem

When running CiliaQ Preparator, I get the following error message:
```
java.lang.NullPointerException
	at ciliaQ_Prep_jnh.CiliaQPrepMain.run(CiliaQPrepMain.java:273)
	at ij.IJ.runUserPlugIn(IJ.java:217)
	at ij.IJ.runPlugIn(IJ.java:181)
	at ij.Executer.runCommand(Executer.java:137)
	at ij.Executer.run(Executer.java:66)
	at java.lang.Thread.run(Thread.java:750)
```

## The solution

**From CiliaQ Preparator v0.2.1 on,** this error no longer appears: the Preparator stops with the message "the active image is not saved as a file" instead. The cause and the solution are the same.

CiliaQ Preparator can only process an image which, in its state loaded into the plugin, is saved on the hard drive. Since CiliaQ Preparator will save output files automatically at the location where the input image is stored it cannot handle an image that is not stored on the hard drive since it does not have a "file location" property. To avoid this error make sure that the file you are running in CiliaQ Preparator is saved on the hard drive or only use the multi-task manager for selecting input files:

[![image](https://user-images.githubusercontent.com/27991883/209211775-e064ab48-37fc-4c83-a7c3-00dfbc48fca2.png)](https://user-images.githubusercontent.com/27991883/209211775-e064ab48-37fc-4c83-a7c3-00dfbc48fca2.png).