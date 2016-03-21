# Some tricks, traps and tips

## Shell 


In  a rule, you can use the **shell** or **run** fields to launch commands. 
In the shell case, you can for instance type:

    rule test
        shell:
            """
            bwa ...
            cp ...
            """

Using run, this would be equivalent:

    rule test
        run:
            shell("module load tools")
            shell("bwa ...")
            shell("cp ...")

Note though that the two shells are different. so, if yuo change the environment in the first shell call, then the second shell call does not know about it. You would then rather use:

    rule test
        run:
            shell("""
              module load tools
              bwa ..
              cp ...
              """)




