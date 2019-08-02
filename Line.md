The program changes the color of the single line of the border, but there are questions to be answered...

The line is not filled from the leftmost pixel - probably because there is a few cycles delay caused by the execution of instructions, which set the `$D020 - EXCTOL` VIC-II register. 

And the line number is weird.

![](https://github.com/RetroAsmDev/C64AsmGameJourney/blob/master/line/line1.png)

Git: https://github.com/RetroAsmDev/C64AsmGameJourney/blob/master/line/main.asm