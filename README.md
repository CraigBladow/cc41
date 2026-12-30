
# CC41 USER MANUAL 

## Version 0.46.06 Alpha

Copyright (C) 2026 Craig Bladow.  All rights reserved.

## Table of Contents
[1. Introduction](#introduction)

[2. Installation](#installation)

[3. Starting and Exiting CC41](#starting-and-exiting-cc41)

[4. Differences from HP 41CX commands](#differences-from-hp-41cx-commands)

[5. Numeric Functions](#numeric-functions)

[6. Alpha Register](#alpha-register)

[7. Stack, Data and Alpha Register Functions](#stack-data-and-alpha-register-functions)

[8. Display and Information Functions](#display-and-information-functions)

[9. Interactive Functions](#interactive-functions)

[10. Program and Flag Operations](#program-and-flag-operations)

[11. Program Development Functions](#program-development-functions)

[12. Extended Functions Memory and File Operations](#extended-functions-memory-and-file-operations)

[13. Mass Storage](#mass-storage)

[14. Flags](#flags)

[15. Error Numbers](#error-number-table)

[16. Error Messages](#error-messages)

[17. CC41 Functions Summary](#cc41-functions-summary)

## Introduction

### Why CC41?
CC41 is a re-creation of many of the functions of Hewlett Packard's HP-41CX calculator in software.  Most calculator programs recreate a graphical interface resembling a calculator requiring the user to either use a mouse to enter commands and numbers or use a somewhat non-intuitive keyboard mapping where one key on the PC's keyboard maps to a key on the graphical calculator. With CC41 you can quickly type a function such as "1/x" rather than having to memorize which keyboard key the function is mapped to.

CC41 contains 1,000 data memory registers, numbered 0 to 999, and 65,535 program memory registers as well as 64 flags, numbered 0 to 63. Each data file can hold up to 1,000,000 registers. A text file can hold up to 1,000 records of up to 254 bytes each.  See [Extended Functions Memory and File Operations](#extended-functions-memory-and-file-operations) for file limits and directory selection.

PATH specifies the directory used by mass-storage commands. READP and READSUB load program listings from PATH, or from the working directory when PATH is empty. SAVEP and WRTP write program listings. GETP, GETSUB and GETPR use the working directory regardless of PATH. CC41 can automatically load a program on launch and optionally begin running it.

The VIEW and AVIEW commands can output results to the command window as the program runs and the TRACE, WATCH, and SST commands enable program debugging.

While CC41 can be a touch typist’s calculator the two best features are that programs can be written in your favorite text editor which then run incredibly fast on your computer compared to the original HP-41CX. 

### Additional Reference Material
The Hewlett-Packard HP-41 CX Owner's Manual, volumes 1 and 2, is the recommended reference for most of the commands supported by CC41.  Differences, if any, between the HP-41CX commands and CC41 will be explained in this manual.

## Installation
There is no installer needed for CC41. Download the ZIP archive for your platform from the [CC41 releases page](https://github.com/CraigBladow/cc41/releases). Extract the executable and keep `beep41.wav` in the same directory for audio playback.

## Software Updates
Download the latest release: [https://github.com/CraigBladow/cc41/releases](https://github.com/CraigBladow/cc41/releases)

## Starting and Exiting CC41
Use `OFF` or `EXIT` to quit normally. While a program is running, press Ctrl+C to stop it and enter `RUN` to resume. At the prompt, Ctrl+C can terminate CC41 before it saves continuous memory and Ctrl+D will exit in MacOs and Linux.

## Enabling and Disabling Continuous Memory
Continuous memory is disabled by default. Enter `CF 59` to enable it or `SF 59` to disable it. With flag 59 clear, CC41 saves the calculator state in `cc41.mem` on `OFF`, `EXIT` or Ctrl+D will in MacOs and Linux. At normal startup, if this file exists, choose R to restore it, S to skip loading it, or D to delete it after confirmation.

Continuous memory uses the working directory regardless of PATH. To load a snapshot saved elsewhere, set PATH to its directory and enter `READA cc41.mem`.

### Opening a console

On Windows, press the Windows key, type `cmd` and press Return. On macOS, open Terminal from Spotlight. On Linux, open your terminal application. Many Linux desktops also support Ctrl+Alt+T.

On macOS and Linux, Ctrl+D at an empty prompt sends end of input and exits CC41.

### After Opening a Console Window
Open a console in the directory containing the executable. Enter `cc41.exe` on Windows or `./cc41` on macOS and Linux. CC41 displays its version and startup information. If no state was restored, it displays `MEMORY LOST` before showing the stack, LAST X and Alpha.

Enter `CAT 3` to list all commands or `CAT 9` to list programmable commands only.

Separate commands and operands with spaces and press Return to execute the line. Command names accept upper or lower case. Match the case of program labels.

In interactive mode, CC41 displays the stack and Alpha after each line by default. Use RUN to start at the current program step or `XEQ SQUARE` to start at the label SQUARE. You can also enter `GTO SQUARE` to position the program before using RUN.

Ordinary command input uses a 256-byte buffer, including the terminator. Keep each line to 254 bytes or fewer to leave room for Return. A required operand can follow on the next line. For example, enter `SF` and then `25`. Enter optional operands such as the line count for LIST on the same line as the command.

Enter each number completely with no internal spaces or spanning input lines. A number lifts the stack if stack lift is enabled, places the value in X and enables stack lift for the next number. ENTER duplicates X and disables stack lift so the next number replaces X. For example, `12 3 +` and `12 ENTER 3 +` both give 15.

CC41 rounds decimal input to 16 significant digits. In the Functions Summary, NUMBER denotes a decimal literal and HXNBR denotes a hexadecimal literal. Use `e` or `E` for a decimal exponent, as in `1.25e-3`. Flag 28 selects the decimal point when set and the decimal comma when clear. Use `0x` or `0X` followed by up to 16 hexadecimal digits for flag data, as in `0xFF`.

Enclose text in double quotes to put it in Alpha, as in `"Alphabet"`. A label can follow a command directly, with or without double quotes as in `GTO MYLABEL` or `GTO "MYLABEL"`.

### Command Line Options
CC41 starts in interactive mode if you supply no options. If you want to load and run a program at startup  then `./cc41 -x square.p41` will load and run the program `square.p41`.

| Option |  Description  |
| ------ | ------------- |
| -i or -I | Start CC41 in interactive mode.
| -l or -L filename | Load a program and enter interactive mode. |
| -x or -X filename | Load and run a program, then return to the prompt when it stops. |
| -r or -R filename | Restore a continuous memory file or a file saved with WRTA.  before the normal startup prompt.|
| -s or -S | Suppress the startup introduction message.|
| -v or -V | Output the software version and exit.

### Command Line History
Use the up and down arrows to recall previous commands in a Windows console. On macOS and Linux, install `rlwrap` and start CC41 with `rlwrap ./cc41` to use command history.

### Alpha keyboard input: AON and AOFF

`AON` activates Alpha keyboard input and sets flag 48. `AOFF` deactivates it
and clears flag 48. Both are programmable. They preserve the Alpha register
and stack, and do not pause a running program. The prompt displays `ALPHA>`
while flag 48 is set, alongside any USER, TRACE, TRACEX or BREAK indicators.

At an Alpha prompt, type text without quotes and press Return. Case, spaces,
punctuation, and digits are stored literally. Return submits the line without
adding a newline and leaves Alpha mode active; additional lines continue the
same character entry. An empty line changes nothing and does not resume a
paused program. The register holds 24 characters; overflow discards characters
from the left, keeping the final 24 even for a very long input line.

Start a line with `/` to execute ordinary CC41 commands while Alpha mode is
active. For example, `/aview` displays Alpha, `/cla` clears it, `/asto 00`
stores it, `/run` resumes a program, and `/aoff` returns to normal input.
A line beginning with `//` enters one literal slash followed by the rest of
the text. Thus `run` enters the word, `/run` executes the command, and `//run`
enters `/run`. Quoted strings and append syntax still work in command lines,
for example `/"Hello" +" world"`.

```text
> aon
ALPHA> Hello world
ALPHA> /aview
Hello world
ALPHA> /aoff
>
```

For program input, place AON before PROMPT or STOP and AOFF after it:

```text
LBL ASK
"NAME?"
AON
CF 23
PROMPT
AOFF
ASTO 00
AVIEW
STOP
END
```

Run this program, enter a name at `ALPHA>`, then enter `/run`. To accept the
existing Alpha contents without typing a replacement, enter `/run` directly.
Program files retain their normal command and quoted-string syntax regardless
of Alpha mode. Restoring saved state restores flag 48 and therefore the prompt;
the next literal character begins a fresh entry. CC41 retains its existing
ability to modify flag 48 directly through flag commands and saved state.

## Differences from HP 41CX commands
### CC41 Additional Commands
| CC41  |  Description  |
| ----- | ------------- |
| astol | Extended version of ASTO that stores 8 characters from the Alpha register in a memory instead of 6.
| aversion | Appends the CC41 software version to the Alpha register.
| arcll | Extended version of ARCL that recalls 8 alpha characters from a register instead of 6. Flag/hexadecimal values are recalled as their existing hexadecimal display text.
| ashfl | Extended version of ASHF that shifts 8 characters instead of 6 in the Alpha register.
| changes | Displays list of CC41 software changes.
| clerr | Set the error number to 0 indicating no error (see ERRNO).
| clall | Clears the stack, LAST X, Alpha, numbered registers and programs, and resets the flags and display settings. CLALL is not programmable. |
| dec | Converts an octal integer to decimal. Digits must be 0–7 and the magnitude must be at most 7,777,777,777,777,777. |
| dejavu | Clears the calculator and reloads the last program loaded.
| dir | Lists the contents of PATH, or the working directory when PATH is empty. PDIR and LS are aliases of DIR. |
| drop  | Deletes current X contents and moves stack contents down. L is not affected.
| dropl | Deletes current L contents and moves stack down. X contents are moved to L.
| dsel | Extended DSE with a six-digit counter, six-digit final value and three-digit step. See [extended loop control](#extended-loop-control-isgl-and-dsel). |
| errno | Recalls the last error number to the X register. See [Error Numbers](#error-number-table).
| exit | Quits CC41. Like OFF, it saves continuous memory in the working directory when flag 59 is clear. |
| exeq | Executes the system command, shell script, or batch file named in the alpha register using the current specified path.
| fview | Displays the flags register as a hexadecimal number.
| getpr | Loads the program named in Alpha from the working directory and runs it from the first line. Ignores PATH. |
| gto. |Go to the following program line number. Replaces 'GTO .'
| gto.. | Goes to the end of program memory and adds END to the last program if needed. |
| isgl | Extended ISG with a six-digit counter, six-digit final value and three-digit step. See [extended loop control](#extended-loop-control-isgl-and-dsel). |
| oct | Converts a decimal integer to octal. The magnitude must not be greater than 281,474,976,710,655. |
| os?   | Returns the name of the OS to the alpha register.
| path | Sets PATH to the directory in Alpha and clears the current file selection. Clear Alpha before PATH to use the working directory. |
| path? | Displays PATH. A blank result means the working directory is in use. |
| path+ | Appends Alpha to PATH and clears the current file selection. Keep the full path within 230 characters, including its trailing separator.
| purge | Deletes the file named in Alpha from PATH, or from the working directory when PATH is empty. |
| rand | Generates a pseudorandom integer from 0 through 2³² − 1 using the Mersenne Twister MT19937. |
| reada | Restores calculator status, programs and memory from a file in PATH. Enter the filename without quotes after READA. |
| readp | Loads the program listing from PATH using the filename in Alpha, replacing the last program in memory. |
| reads filename | Restores calculator status from a WRTS file under PATH. Enter the filename without quotes after READS. |
| readsub | Appends the program listing from PATH using the filename in Alpha and preserves the current program position. |
| rclst | Restores LAST X, X, Y, Z and T in that order from five consecutive registers. See STOST. |
| run   | Begins running the current program at the current step. Clears the last error (see ERRNO).
| sst   | Must be followed by RETURN key or an optional number N, executing one or N number of steps respectively. 
| stost | Stores LAST X, X, Y, Z and T in that order in five consecutive registers. For example, `STOST 10` saves them in R10–R14 and `RCLST 10` restores them. |
| trace | Display program step information as a program runs.
| usage | Prints how to call the CC41 executable.|
| user | Toggles flag 27 which enables USER Mode.
| version | Outputs software build, library, and operating system information.
| wrta filename | Saves calculator status, programs and memory in PATH or the working directory if PATH is empty. Confirm with Y or YES to replace an existing file. |
| wrts filename | Saves the stack, LAST X, Alpha, flags, statistics register base and data register allocation. Enter an unquoted filename of up to eight characters in a program. |
| xail | Executes one or more commands contained in the Alpha register in line. All instructions in the Alpha register are executed. Branching due to a conditional in the Alpha register is delayed until xail completes. If any single conditional fails then the instruction following XAIL is skipped. The following commands are not allowed to be executed by XAIL: LBL, GTO, XEQ, EXEQ, RTN, STOP, PCLPS, PSE, PROMPT, END, XAIL and non-programmable commands. If an error is detected in the string of commands execution of the commands in the alpha register ceases.  If a program is running, the program is stopped unless flag 25 is set.
| xtoa | Doesn't replicate the special characters displayed for some codes on HP-41CX.

### Hexadecimal Commands
| CC41  |  Description  |
| ----- | ------------- |
| and | Logical AND of two hexadecimal (flag data) numbers.
| ad-h | Converts the absolute value of the decimal integer in Alpha to hexadecimal text. Both `"255" AD-H` and `"-255" AD-H` give `FF`. |
| ah-d | Converts the absolute value of the hexadecimal integer in Alpha to decimal text. Both `"FF" AH-D` and `"-FF" AH-D` give `255`. For example, `"-255" AH-D` gives `597`. |
| d-h | Converts the absolute integer part of X to hexadecimal flag data. For example, `255 D-H` gives `0xFF`. |
| h-d | Converts the low 54 bits of hexadecimal data in X to decimal. Entering a value greater than `0x2386F26FC0FFFF` results in DATA ERROR. |
| h- | Subtracts the hexadecimal value in X from Y. A borrow sets flag 0. |
| h+ | Adds the hexadecimal values in Y and X. A carry sets flag 0. |
| harcl | Appends the hexadecimal digits of a register to Alpha. For example, `"FF" HASTO 00 0x0 CLA HARCL 00` leaves `FF` in Alpha. Use hexadecimal data in X when executing HARCL. |
| hasto | Stores the hexadecimal value in Alpha as flag data in the specified register. For example, `"FF" HASTO 00` stores 255 as flag data in R00. |
| not | Logical NOT of the hexadecimal (flag data) number in X.
| or  | Logical OR of two hexadecimal (flag data) numbers.
| shfl | Shifts the hexadecimal value in X left by the specified number of bits. Flag 0 receives the original high bit. |
| shfr | Shifts the hexadecimal value in X right by the specified number of bits. Flag 0 receives the original low bit. |
| xor  | Logical XOR of two hexadecimal (flag data) numbers.


### Different Command Behavior
All memory, registers 0 through 999, may be directly referenced by STO, RCL, and other commands. Indirect access works also.

SIZE and PSIZE have no effect as data memory size is fixed to 1,000.

SIZE? always returns 1000.

CC41 has 64 flags, numbered 0–63. See [Flags](#flags) for their uses.

Stack indirection, STO IND ST X and STO IND X will both work exactly the same.  CC41 will list commands referencing stack registers without ‘ST’.

Programs are edited in your favorite text editor. Alpha text can be entered directly between double quotes, or interactively using AON and AOFF as described in [Alpha keyboard input](#alpha-keyboard-input-aon-and-aoff).

Use RUN to start or resume a program. Use STOP in a program to pause it.

There are no key assignments in CC41.

PRSTK displays the stack, LAST X and Alpha when flag 63 is set. Flag 62 displays X separately. See [Console Display Flags](#console-display-flags).

BEEP prints `BEEP!` and plays a sound through the host audio system. Clear flag 26 to suppress both.

RCLFLAG recalls the status of flags 00–63 to X, lifting the stack if enabled.

STOFLAG restores flag data saved by RCLFLAG. With flag data in X, it restores all flags 00–63. With flag data in Y and a numeric control value `bb.ee` in X, it restores flags `bb` through `ee` inclusive per the HP-41CX User Manual.

Numeric operations on flag data result in a FLAG/HEX DATA error.

TIME loads the local time into X with millisecond resolution. In interactive mode it also prints the time to the nearest second.

FIX, SCI and ENG accept digit counts from 0 to 15. For example, `FIX 4` selects four decimal places.

SIN, COS and TAN return 0 for `|X| >= 1e300`.

CC41 uses 16 significant decimal digits internally. Set flag 60 to request maximum display precision. Clear it to return to the selected FIX, SCI or ENG setting.

CLD clears the message-displayed flag (50), so the next PSE displays X or Alpha. Previous console output remains in the terminal history.

With MDY date format, `10.161582 -1 DATE+` returns October 15, 1582 in CC41. The HP-41CX reports OUT OF RANGE for this calculation.

### Labels
CC41 supports global labels up to 8 characters in length while HP-41CX supports 7 characters.  Global labels are case sensitive.  Valid local alpha labels for CC41 are labels a-z and A-Z except for l,x,y,z,t and L,X,Y,Z,T. Valid numeric labels are 0 through 999.

### Comments
Comments in programs may start anywhere and are prefaced by a '@' or a ';' character.  All text on a line following a comment character will be ignored.

### Entry Using Upper and Lower Case
Command names and shortcuts are case insensitive. Program labels are case sensitive. Filename and directory case depend on the host filesystem.

### Shortcut Commands
Use `s` for SST and `b` for BST.
Prefacing a global label with '.' is a shortcut for XEQ. No intervening space is required.  For example, instead of XEQ TVM, typing .TVM will execute the label. This shortcut works with both local and global labels. This shortcut works in programs as well, but is expanded by LIST, SAVEP or WRTP.

### User Mode
USER toggles flag 27. With USER mode on, enter a case-sensitive global label such as `SQUARE` to run that program. Built-in command names take precedence. Use `XEQ SQUARE` to call the label explicitly.

### Text Entry

Enclose text in straight double quotes to replace Alpha. Prefix the opening quote with `+`, `>` or `|-` to append. For example, `"Hello" +" world"` leaves `Hello world` in Alpha. Labels after LBL, GTO and XEQ work with or without being double quoted.

Enter filenames after READS, WRTS, WRTA and READA without quotes.

For example, `WRTA cc41.mem` saves a snapshot in the directory named by PATH. With PATH empty, it saves in the working directory. If the file exists, enter `Y` or `YES` to replace it. Any other response or end of input keeps the existing file. If you decline to replace the working directory's `cc41.mem`, CC41 also skips the automatic save to that file when you exit. A subsequent successful WRTA to that file allows automatic saving again.

Use an unquoted label after CLP, as in `CLP SQUARE`. Quoted text goes into Alpha.

CC41 uses typed command names for HP-41CX keyboard symbols.  Some of the command names contain symbols that do not commonly appear on computer keyboards.  The following is a list of those commands and the text equivalent.  Either command will be accepted in a program file. Numerous other symbols produced by online RAW file decoders will also be translated or ignored.

Notes:

1. "x<>y" is the CC41 command to swap the contents of the X and Y registers.

2. Exponentiation is denoted by the '^' character e.g., x^2, y^x, e^x, 10^x, e^x-1.

3. In an HP-41CX listing, the append marker appears inside the quotes. When typing the listing into CC41, place the append prefix before the opening quote.


| HP-41CX | CC41   |
| ------- | ------ |
| CLΣ     | cls  |
| ENTER↑  | enter   |
| R↑      | rup    |
| Σ+      | s+   |
| Σ-      | s-   |
| ΣREG    | sreg |
| ΣREG?   | sreg? |
| X≠0?    | x<>0? or x!=0? |
| X≠Y?    | x<>y? or x!=y? |

### Unimplemented Commands
CC41 does not currently support HP-41CX stopwatch or alarm functions, clock setting or adjustment, physical module operations, or programmable key assignments (ASN, PASN and CLKEYS). The HP-41CX ED text editor command is also unavailable.

## Numeric Functions
Unless noted, these commands function as described in the HP-41CX Owner’s Manual (see [Additional Reference Material](#additional-reference-material)).

Because CC41 uses 16 digit decimal math, which is more digits than the HP-41CX calculator uses, the outputs of arithmetic operations may be slightly different.

| Name  | Description                                       |
| ----- | ------------------------------------------------- |
| +     | y + x                                             | 
| -     | y - x                                             | 
| *     | y * x                                             | 
| /     | y / x                                             | 
| 1/x   | Reciprocal                                        | 
| 10^x  | Common exponential                                | 
| abs   | Absolute value                                    | 
| acos  | Arc cosine                                        | 
| asin  | Arc sine                                          | 
| atan  | Arc tangent                                       | 
| chs   | Change sign                                       | 
| cos   | Cosine                                            | 
| d-r   | Degrees to radians conversion                     | 
| dec   | Octal to decimal conversion                      |
| e^x   | Natural exponential                               | 
| e^x-1 | e raised to X, minus 1, for X near zero   |
| fact  | Factorial                                         | 
| frc   | Fractional part                                   | 
| hms   | Decimal hours to hours-minutes-seconds conversion | 
| hms+  | Hours-minutes-seconds addition                    | 
| hms-  | Hours-minutes-seconds subtraction                 | 
| hr    | Hours-minutes-seconds to decimal hours conversion | 
| int   | Integer part                                      | 
| ln    | Natural logarithm                                 | 
| ln1+x | Natural logarithm of 1 + X for X near zero        |
| log   | Common logarithm                                  | 
| mean  | Means of accumulated x and y values               | 
| mod   | y mod x                                           | 
| oct   | Decimal to octal conversion                       | 
| p-r   | Polar to rectangular conversion                   | 
| %     | x percent of y                                    | 
| %ch   | Percent change from y to x                        | 
| pi    | Pi                                                | 
| r-d   | Radians to degrees conversion                     | 
| r-p   | Rectangular to polar conversion                   | 
| rnd   | Round                                             | 
| sdev  | Standard deviations of accumulated x and y values | 
| sum+ or s+ | Adds X and Y to the statistics registers. |
| sum- or s- | Removes the X and Y contribution from the statistics registers. |
| sin   | Sine                                              | 
| sign  | Sign of x                                         | 
| sqrt  | Square root                                       | 
| tan   | Tangent                                           | 
| x^2   | Square                                            | 
| y^x   | y raised to the x power                           |


## Alpha Register

Alpha holds up to 24 characters. At the prompt, `"Hello"` replaces its contents. Use `+" world"`, `>" world"` or `|-" world"` to append text. Each program step holds up to 16 characters. Use successive append instructions to build a longer string.

Use [AON and AOFF](#alpha-keyboard-input-aon-and-aoff) for literal keyboard entry. In the Functions Summary, TEXT and APPEND refer to quoted program strings and append instructions.

## Stack, Data and Alpha Register Functions

| Name  | Description                      |
| ----- | -------------------------------- |
| adate | Append date in X register to Alpha register.
| aleng | Loads x with the number of characters in the Alpha register.
| anum  | Constructs a number from the first string of number characters in the Alpha register. Sets flag 22 if a number is found. 
| arcl  | Appends up to six characters from an Alpha register. Numeric values use formatted display text and flag data uses six Alpha positions. |
| arcll | Appends up to eight characters from an Alpha register. Numeric and flag/hex data use their formatted display representation. |
| arot  | Rotates alpha register contents by X, left if X is positive, right if X is negative.
| ashf  | Shift Alpha register left 6 characters.
| ashfl | Shift Alpha register left 8 characters.
| asto  | Copies the left 6 characters from the Alpha register to memory.  | 
| astol | Copies the left eight characters from the Alpha register to memory. |
| atime | Append time in X register to Alpha register.
| atime24 | Append time in X register to Alpha register in 24 hour format.
| atox | Places the unsigned character code (0–255) of the leftmost Alpha character in X, then shifts Alpha left one character. Returns 0 when Alpha is empty. |
| cla   | Clear the Alpha register.
| cld   | Clears flag 50, the message-displayed flag. Previous console output remains visible. |
| clrg  | Clear all numbered memory registers 
| clrgx | Clear registers starting at bbb, through eee incrementing by ii as specified in X by bbb.eeeii.
| cls | Clear statistics registers.  
| clst  | Clear the stack registers x, y, z, and t.
| clx   | Clear the x register.
| date  | Loads number for current date into the x register.
| date+ | Adds days in x register to date in y register.
| ddays | Difference in days between dates in the y and x registers.
| dow  | Returns the day of the week.
| dse | Decrements the counter and skips the next instruction if the new counter is at or below the final value. |
| dsel | Decrements the six-digit counter in `aaaaaa.bbbbbbeee` and skips the next instruction if the new counter is at or below the final value. |
| enter |  Will lift the stack, duplicating x on the stack and disabling stack lift. 
| isg | Increments the counter and skips the next instruction if the new counter exceeds the final value. |
| isgl  | Increment a six-digit loop counter and skip the next program instruction if the counter is greater than the final value. Uses `aaaaaa.bbbbbbeee`.
| lastx | Recall register l  to x, lifting the stack.
| posa | Searches Alpha for the character code or Alpha string in X. Returns the zero-based position of the first match in X, or −1 if absent. |
| psize | Accepts the HP-41CX program instruction for setting data memory size. CC41 keeps all 1,000 registers available regardless. |
| rup   | rotate the stack up, bringing t into x. 
| rcl | Recall a memory value to the x register.
| rc+ | Adds the referenced register to X and stores the sum in X. |
| rc- | Subtracts the referenced register from X and stores the result in X. |
| rc* | Multiplies X by the value in the referenced register and stores the product in X. |
| rc/ | Divides X by the value in the referenced register and stores the quotient in X. |
| rdn |  rotate the stack down, putting x into t.
| regmove | Copies a block of registers. In X, `sss.dddnnn` specifies the source, destination and count. For example, `10.020003 REGMOVE` copies R10–R12 to R20–R22. |
| regswap | Exchanges two blocks of registers using the same `sss.dddnnn` format as REGMOVE. |
| sreg or sumreg | Sets the base of the statistics registers. |
| sreg? or sumreg? | Returns the statistics register base in X. |
| size | Accepts a register count at the prompt. CC41 keeps all 1,000 registers available regardless. |
| size? | Returns 1,000 in X. |
| st+ | Adds X to the referenced register and stores the sum there. |
| st- | Subtracts X from the referenced register and stores the difference there. |
| st* | Multiplies the referenced register by X and stores the product there. |
| st/ | Divides the referenced register by X and stores the quotient there. |
| sto | Store x in the referenced memory location.
| time | Loads the current local time into X with millisecond resolution. |
| xtoa | Appends the character represented by the value in X, or the string of alpha characters in X, to the right end of the contents of the Alpha register.
| x<> | Swap the x register with the referenced memory register.
| x<>f | Exchanges flags 0–7 with the low eight bits of the absolute integer part of X. X receives the previous flag value. A magnitude above 255 reports DATA ERROR. |
| x<>y | Swap the x and y registers.

### Extended loop control (ISGL and DSEL)

ISGL and DSEL accept an ordinary register, a stack register, or an indirect
register operand (for example, `isgl 10`, `dsel x`, or `isgl ind 12`). The
referenced register contains a decimal control number `aaaaaa.bbbbbbeee`.

| Field | Meaning | Range |
| --- | --- | --- |
| `aaaaaa` | Current counter | −999999 to 999999 |
| `bbbbbb` | Final counter value | 000000 to 999999 |
| `eee` | Step size | 000 to 999 |

A step of `000` means 1. A leading minus sign applies to the current counter.
The six-digit final value and three-digit step are preserved when the counter
changes, including when it crosses zero. The updated control number is stored in
the referenced register. ISGL skips the next program instruction when the
updated counter exceeds the final value. DSEL skips when the updated counter
is at or below the final value.

For example, starting at 123456 and counting up by 2 through 123460:

```text
123456.123460002 sto 10
lbl 01
@ loop body
isgl 10
gto 01
```

For a countdown from 123459 toward 123456 with a step of 2, DSEL skips
the GTO when the counter falls from 123457 to 123455:

```text
123459.123456002 sto 10
lbl 02
@ loop body
dsel 10
gto 02
```

Control numbers can have up to nine fractional decimal places. Nonzero digits
beyond those places cause `DATA ERROR`. A counter outside the six-digit range
or an update that would exceed that range causes `OUT OF RANGE`. The control
register retains its previous value when an error occurs.

## Display and Information Functions
| Name  | Description                            
| ----------- | ---------------------------------------|
| about | Displays information about CC41 and a short summary to get started.
| adv   | Outputs a blank line. Unaffected by flags 21 or 55.
| aview | Displays Alpha and sets flag 50. With flag 21 set, AVIEW also stops a running program. |
| cat | CAT 1 lists global labels and program ends. CAT 3 lists commands and CAT 9 lists programmable commands. CAT 4 lists files in the working directory, regardless of PATH. CAT 6 lists global labels in USER mode. CAT 2, CAT 5 and CAT 6 outside USER mode report NOT IMPLEMENTED. |
| changes | Displays recent software change information.
| clk12 | 12 hour clock display.
| clk24 | Selects the 24-hour clock display. |
| clkt  | Only display clock time.
| clktd | Set clock to display time and date.
| clock | Displays the local time using CLK12 or CLK24. CLKT shows time with seconds and CLKTD shows time and date. CLOCK stops a running program. |
| deg | Set the angle units to degrees.
| dmy | Set Day Month Year date format.
| eng | Selects engineering notation. |
| exit | Quits CC41. See [Continuous Memory](#enabling-and-disabling-continuous-memory). |
| fix | Set the display format to fixed.
| grad | Set the angle units to grads.
| mdy | Set Month Day Year date format.
| os?   | Returns the name of the OS to the alpha register.
| pra | Outputs Alpha to the console when flag 21 is set. |
| prstk | Displays watched registers. Flag 63 enables the stack, LAST X and Alpha display. Flag 62 independently enables a separate display of X. |
| rad | Set the angle units to radians
| sci | Set the display format to scientific.
| trace | Display program step information as a program runs.
| usage | Displays command line parameters for loading and running programs.
| version | Outputs software build, library, and operating system information.
| view | Displays the referenced register and sets flag 50. With flag 21 set, VIEW also stops a running program. |


## Interactive Functions
| Name  | Description                                  
| ----- | ----------- | 
| beep | Prints BEEP! and plays the sound when flag 26 is set. Clear flag 26 to suppress both. |
| exit  | Exits CC41. If flag 59 is clear, saves continuous memory to `cc41.mem` in the working directory. |
| getkey | Waits up to ten seconds for a single key and returns its HP-41CX keycode to X. Returns 0 on timeout or end of input. Programmable. |
| getkeyx | Waits for the signed interval in X and returns a character code in X and HP-41CX keycode in Y. Intervals outside −99.9 to +99.9 seconds report DATA ERROR. Returns 0 in both registers on timeout or end of input. Programmable. |
| off   | Exits CC41 with the same continuous-memory behavior as EXIT. |
| prompt | Displays Alpha and pauses the program. Enter the requested data and type RUN to continue. In Alpha keyboard mode, use `/run`. |
| pse   | Pauses program execution for one second of inactivity, accepting numeric and Alpha entry during the pause. A function key stops the program and executes the function.
| tone  | Plays tone 0–9, specified directly or indirectly. Clearing flag 26 suppresses audio. TONE is programmable and uses the host audio system. |

### PSE interactive pause

PSE displays the current calculator message, if flag 50 is set, otherwise
the Alpha register when the Alpha keyboard is active, or X. AVIEW, VIEW and
PROMPT set flag 50. CLD clears it.

During the pause, type numeric digits or Alpha characters directly without
pressing Return. Each input restarts the one-second timeout. The first
numeric entry respects stack lift. Numeric entry sets flag 22, Alpha entry
sets flag 23, and the stack is enabled for lifting when PSE finishes.

- In the numeric keyboard, enter digits and the decimal radix character.
  Use O for CHS, P for EEX (or E after numeric entry), and Backspace to edit.
- In the Alpha keyboard, enter characters and spaces directly. Use Backspace
  to edit and Shift+K to append to existing Alpha. F4 toggles the keyboard.
- Function keys use the GETKEY key-position table, including arithmetic
  operators, Escape or F5 for SHIFT, and F7 for R/S. A function ends the pause
  and stops the running program before executing the function. Operand-taking
  functions use the ordinary CLI input mechanism. USER mode supports local
  A–J and shifted a–e labels when they are present.
- F1, F7 or Ctrl-C stops execution. Enter RUN to resume a stopped program.

At the end of a pause, the input group is complete and program execution
continues automatically. With redirected input, PSE accepts available input
and waits for the full inactivity interval when the input stream ends.
PSE supports terminal input, including rlwrap, and Windows console input.

### GETKEY keyboard input

GETKEY waits for a single key, for up to ten seconds, without requiring Return.
It returns the HP-41CX key position in X. For example, both `Y` and `y`
return 71, and both `N` and `n` return 41. The stack lifts if enabled,
LAST X and Alpha are preserved, and program execution resumes after the key
or timeout. An input error reports DATA ERROR, and Ctrl-C interrupts the
command (and stops a running program). Unmapped keys are ignored while waiting.

Use AVIEW before GETKEY to show a question or menu. The numeric result can
also select a local numeric label using `GTO IND X` or `XEQ IND X`. For example:

```text
LBL ASK
"CONTINUE? Y/N" AVIEW
GETKEY
71 X=Y? GTO 01
"NO" AVIEW RTN
LBL 01
"YES" AVIEW RTN
END
```

The following table maps PC input to the HP-41CX key positions shown in
Volume 2, pp. 157 and 316. Letters work regardless of case or flag 48.
Numbers and symbols select their corresponding physical HP keyboard position.

| PC keys | Keycodes (in order) |
| --- | --- |
| F1, F2, F3, F4 (ON, USER, PRGM, ALPHA) | 1, 2, 3, 4 |
| A B C D E | 11, 12, 13, 14, 15 |
| F G H I J | 21, 22, 23, 24, 25 |
| Escape or F5 (SHIFT) | 31 |
| K L M, F6 (SST) | 32, 33, 34, 35 |
| N or Return, O, P, Backspace | 41, 42, 43, 44 |
| Q or `-`, R or 7, S or 8, T or 9 | 51, 52, 53, 54 |
| U or `+`, V or 4, W or 5, X or 6 | 61, 62, 63, 64 |
| Y or `*`, Z or 1, `=` or 2, `?` or 3 | 71, 72, 73, 74 |
| `/` or `:`, Space or 0, `.` or `,`, F7 (R/S) | 81, 82, 83, 84 |

With redirected input, supply the keys consecutively without
adding a line ending after each key unless an ENTER keycode is desired. End of
input returns zero immediately. Function keys are supported on Windows consoles
and by common terminal escape sequences on macOS and Linux. Escape alone
can also select SHIFT. GETKEY works with the `rlwrap` command-line wrapper.

### GETKEYX extended keyboard input

GETKEYX takes a signed interval in seconds from X, with a maximum magnitude
of 99.9 seconds. A negative interval detects a pressed key, including a key
which remains held on a Windows console. A nonnegative interval returns on
key release on Windows. An interval of zero polls for an event without waiting.
On macOS and Linux terminals and with redirected input, either sign
responds to a keypress. Holding a key may repeat the character, but
these inputs cannot distinguish a held key from a released key.

The result in Y is the HP-41CX key position from the GETKEY table. The result
in X is the corresponding calculator character code, or zero for a key
without a character. Escape or F5 selects SHIFT, restarts the interval, and
causes the next key's position to be returned as a negative number. If the
second key is not received within the restarted interval, both results are zero.

Flag 48 selects the character layout. In Alpha mode GETKEYX uses the Alpha
keyboard, including its shifted character positions. In Normal mode the digit
keys, CHS and radix key have character codes. The other normal keys and shifted
normal functions return zero as the character code. Flag 28 selects period
(46) or comma (44) for the radix key. The PC letter's case does not select HP
SHIFT; use Escape or F5 explicitly.

| Input | Flag 48 | Y (keycode) | X (character code) |
| --- | --- | ---: | ---: |
| R or 7 | Set | 52 | 82 (R) |
| R or 7 | Clear | 52 | 55 (7) |
| A | Set | 11 | 65 (A) |
| SHIFT then A | Set | -11 | 97 (a) |
| A | Clear | 11 | 0 |
| O (CHS position) | Clear | 42 | 45 (-) |
| F1 (ON) | Either | 1 | 0 |
| No input | Either | 0 | 0 |

The Alpha layout's shifted characters are listed in the HP-41CX Owner's
Manual, Volume 2, pp. 157 and 310. In particular, shifted F, H, K, N and O
return calculator character codes 126, 29, 127, 94 and 13, respectively.

GETKEYX saves the original signed interval in LAST X. Old Z moves to T, and
old Y moves to Z, regardless of the previous stack-lift state. The keycode and
character code replace Y and X, and stack lift is enabled. Alpha and keyboard
flags are preserved. An interval outside −99.9 to +99.9 seconds reports
DATA ERROR before reading a key and preserves the stack and LAST X. Both
endpoints are valid. An input error also reports DATA ERROR. Ctrl-C interrupts
the running command. EOF returns zero immediately in both result registers.

For example, `aon -10 getkeyx` waits for Alpha-key input and returns the key
and character codes.

## Program and Flag Operations

During program execution, local label searches start at the branch instruction
and wrap at the end of the current program. Repeated local labels therefore
resolve to the next matching label in execution order, as on the HP-41CX.

Flag test operations will print 'yes' or 'no' when commanded in interactive mode. See [Flags](#flags) for flag definitions.

| Name  | Description | 
| ----- | ----------- |
| bst   | Step back one program line.
| cf    | Clear flag.
| clp | Deletes the program containing the specified global label, as in `CLP SQUARE`. Enter the label without quotes. With no label, CLP deletes the current program. |
| end   | End of program. 
| fc?   | Test if flag is clear.
| fc?c  | Test if flag is clear. Then clear the flag.
| fs?   | Test if flag is set.
| fs?c  | Test if flag is set. Then clear the flag.
| gto   | Go to a program label.
| gto.  | Go to a program line number.
| gto.. | Go to the end of program memory and append and END statement to the last program if none is present.
| lbl   | Program label. Valid numeric labels are 0 through 999. Alpha-numeric labels can be up to 8 characters in length. Invalid labels are x, y, z, t, l, X, Y, Z, T, and L. Numeric only and single alpha labels are local in scope to the current program, all other labels are globally accessible from any program in memory.
| list | Lists the program from the current step. Use `LIST 5` to list up to five lines. Set flag 58 to omit line numbers. |
| pclps| Programmable version of CLP.  Clears a program with the label as identified in the Alpha register.
| rclflag | Recalls the status of flags 00–63 to X, lifting the stack if enabled. |
| rtn   | Directs program to return to the calling program or exit.
| run   | Start running the program at the current program step.
| sf | Sets the specified flag. For example, `SF 21` enables PRA output. |
| sst   | Execute one step of the program. When followed by an optional number N, executes N number of steps.
| stoflag | Restores all flags 00–63 from flag data in X, or flags bb–ee from flag data in Y with bb.ee in X. |
| stop  | Command in the running program to stop.
| x=0?  | Test if x is equal to 0.
| x<>0? | Test if x is not equal to 0.
| x<0?  | Test if x is less than 0.
| x<=0? | Test if x is less than or equal to 0.
| x>0?  | Test if x is greater than 0.
| x=y?  | Test if x is equal to y.
| x<>y? | Test if x is not equal to y.
| x<=y? | Test if x is less than or equal to y.
| x<y?  | Test if x is less than y.
| x>y?  | Test if x is greater than y.
| x=nn? | Test if x is equal to the contents of register NN in y.
| x<>nn? | Test if x is not equal to the contens of register NN in y.
| x<nn? | Test if x is less than to the contens of register NN in y.
| x<=nn? | Test if x is less than or equal to the contens of register NN in y.
| x>nn? | Test if x is greater than to the contens of register NN in y.
| x>=nn? | Test if x is greater than or equal to the contens of register NN in y.
| xeq   | Execute a program starting at the given program label. XEQ does not clear errors (see ERRNO).


## Program Development Functions

Use WATCH and UNWATCH with the same register operands as VIEW. CC41 can monitor up to 25 registers and displays their values when it prints the stack. For example, `WATCH 00` monitors R00 and `UNWATCH 00` removes it.

| Name  | Description                                       
| ----- | ------------ |
| clwatch | Clear the list of watch registers.
| unwatch (0 to 999, ind, st)| Unwatch the referenced storage register   
| watch (0 to 999, ind, st)| Watch the referenced storage register. 
| check labelname | Enables CHECK mode and calls the named subroutine after each program step. Use a global label and end the subroutine with RTN. CHECK is a prompt command. |
| clcheck | Disables CHECK mode. |
| break labelname | Requests a stop at RTN when executed inside the CHECK subroutine. Supply a label as the operand. Execution continues through the remaining instructions in the subroutine. |
| trace | Toggles tracing of program steps and stack output. |
| tracex | Starts tracing with the CHECK subroutine’s steps hidden. Enter it with tracing off. Use TRACE to stop tracing. |

For example, put this subroutine in program memory to stop when R00 equals 10. It uses R90–R94 to preserve LAST X and the stack.

```text
LBL LIMIT
STOST 90
RCL 00
10 X=Y? BREAK LIMIT
RCLST 90
RTN
```

Enter `CHECK LIMIT` at the prompt before running the program you want to inspect. Enter `RUN` to continue after a stop or `CLCHECK` to turn off checking.

## Extended Functions Memory and File Operations

CC41 utilizes extended-memory files in CC41's working directory. See [Mass Storage](#mass-storage) for working with files in other directories.

### Data file limits

A data file can hold **1 to 1,000,000 registers**, numbered from zero. Use CRFLD or CREATE to make a file and RESZFL to resize it. These commands take the absolute integer part of the requested count in X. A count of zero reports DATA ERROR, and a count above 1,000,000 reports NO ROOM. For data files, a negative RESZFL value also permits discarding nonzero registers when shrinking.

New data files start with numeric zeros and a pointer of zero. FLSIZE
reports the number of allocated registers. Transfers preserve numeric,
HMS, Alpha and hexadecimal values.

GETR and SAVER start at file register zero. GETR reads up to 1,000
registers and leaves the rest of main memory intact. SAVER writes all
1,000 main-memory registers (0–999), so the file must have at least
1,000 registers. Any additional registers in the file are preserved.

GETX and SAVEX transfer one register at the current pointer. GETRX and
SAVERX transfer the inclusive range of main-memory registers specified
in X. Each transfer advances the pointer by the number of registers
copied. If the requested block does not fit, CC41 reports END OF FL
without transferring part of it.


For example, create a two-register data file, save a numeric value and an Alpha value, then read them back:

```text
2 "values" CRFLD
42 SAVEX
"HELLO" ASTO X
SAVEX
0 SEEKPT
GETX
GETX
RCLPT
```

The first GETX returns 42 and the second returns HELLO as Alpha data. RCLPT returns 2, the position just after the last register.

CC41 text files hold up to 31,876 registers and 1,000 records. Each
register holds eight bytes in CC41 and seven on the HP-41CX. A new
one-register file therefore has seven bytes available in CC41 and six
on the HP-41CX. Use ASROOM to check the space before appending text.
A SAVEAS destination must fit within the text-file limit.

### File locations and PATH

The **default directory** for extended-memory files is the operating system's working directory, usually the directory from which CC41 was launched. It can differ from the directory containing the CC41 executable. Relative filenames are interpreted from this directory.

The PATH command sets the directory for mass storage, programs and explicit snapshots. It does not change the operating system's working directory. PATH is initially empty and can be cleared by executing `CLA PATH`. An empty PATH uses the working directory for mass storage as well. A relative PATH starts at the working directory. Include a trailing directory separator (`/` on macOS and Linux, or `\` on Windows), when you set PATH. PATH and PATH+ also clear the current extended-memory file selection, so select a file again before using a current-file command. PATH? displays the configured value.

| File location | Commands and behavior |
| -------------------- | -------------------------------------------------- |
| Default directory, continuous memory | CC41 checks for `cc41.mem` in the working directory at startup and saves it there on exit when flag 59 is clear. |
| Default directory, named extended-memory file | CRFLD, CRFLAS, CLFL, CURFL and PURFL resolve names in Alpha relative to the working directory. FLSIZE, RCLPTA, SEEKPTA, GETR and SAVER do so when a name is provided, and use the current file when Alpha is blank. Explicit relative or absolute filenames can identify files elsewhere. |
| Default directory listing | EMDIR and EMDIRX always use the working directory. EMDIRX selects the specified file from that directory. |
| Current extended-memory file | APPCHR, APPREC, ARCLREC, ASROOM, DELCHR, DELREC, GETREC, GETRX, GETX, INSCHR, INSREC, POSFL, RCLPT, RESZFL, SAVERX, SAVEX and SEEKPT operate on the selected filename directly. CURFL? recalls that filename. These commands do not prepend PATH. |
| Mass-storage files under PATH | CREATE allocates a data file. WRTR, WRTRX, READR, READRX, SEEKR and ZERO operate on data files. RENAME changes a filename and PURGE deletes a file. SAVEAS reads a local text file and writes to the destination under PATH. |
| Mass-storage source under PATH | GETAS reads the file under PATH and writes to a preallocated local text file. |
| Default directory, program listings | GETP, GETSUB and GETPR resolve the filename in Alpha relative to the working directory regardless of PATH. |
| Programs and saved sessions under PATH | READP, READSUB, SAVEP, WRTP, READA, READS, WRTA and WRTS use PATH for the source or destination filename. DIR lists that directory. |

For example, with an existing `backup` subdirectory, `"backup/" PATH` followed by `1000000 "local" CRFLD` creates `local.dat` in the working directory. `1000000 "archive" CREATE` creates `backup/archive.dat` using the same register allocation. CRFLD selects its new extended-memory file, whereas CREATE preserves the existing selection.

### Filenames and extensions

CC41 identifies files by their complete filenames, including extensions. Files sharing a basename can coexist in a directory. For example, `report.dat`, `report.asc` and `report.p41` are separate filenames.

| Command | Extension | File contents |
| --- | --- | --- |
| CRFLD | `.dat` | Data file |
| CRFLAS | `.asc` | Text file |
| CREATE | `.dat` | Mass-storage data file |

These three commands take the filename from Alpha, using at most its 24 characters and ignoring the first comma and anything after it. If the final path component has no extension, the command appends its default extension. A dot in a directory name does not affect this decision. An explicit extension is preserved. CREATE can therefore preallocate `report.asc` as a data file for later conversion by SAVEAS.

Creating a file that already exists under the complete destination filename reports DUP FL and leaves its contents unchanged. CRFLD and CRFLAS select the existing file when reporting DUP FL. CREATE preserves the current extended-memory selection. With PATH set, CREATE takes a relative filename, optionally including relative subdirectories, resolved against the configured path. Keep the complete path, including the extension, within 255 bytes.

Use the full filename to select a specific file. You can omit the extension if only one eligible file matches. If several files match, CC41 reports DUP FL and keeps the current selection. Filename case follows the host filesystem.

This rule applies to CURFL, CLFL, FLSIZE, RCLPTA, SEEKPTA, GETR, SAVER, PURFL, PURGE, GETP, GETPR, GETSUB, READP and READSUB, and to each source and destination of GETAS and SAVEAS. It also applies to the named mass-storage register commands and the source of RENAME. Current-file operations use the previously selected filename directly. Program loads with omitted extensions require a recognized program file. Use the full name for a program with another extension, such as `demo.src`. When a data or text file already uses the same basename, give SAVEP or WRTP an explicit program filename.

For example:

```text
5 "report" CRFLD
7 "report" CRFLAS
"report" FLSIZE
"report.dat" FLSIZE
"report.asc" FLSIZE
"report" PURFL
"report.dat" PURFL
```

The first two commands create `report.dat` and `report.asc`. The bare FLSIZE and PURFL commands report DUP FL. The explicitly named size queries return 5 and 7 respectively, and the final command deletes only `report.dat`. A subsequent `"report" PURFL` can remove the uniquely matching `report.asc`.

The extension alone does not determine how to use a file. For example,
CREATE makes a data file even if you name it `report.asc`. After SAVEAS
copies text into it, you can use text commands on that file. Use EMDIRX
to check its type.

Give each file a name that works on all supported systems. Avoid control characters, `< > : " | ? *`, trailing spaces or periods, and reserved names such as CON, PRN, AUX, NUL, COM1–COM9 and LPT1–LPT9, even with an extension. A Windows drive prefix and directory navigation components are permitted in paths. Invalid filenames report NAME ERR. PURFL rejects directories and other nonregular targets with FL TYPE ERR. An ambiguous or invalid PURFL request leaves the current selection intact, and a successful deletion clears it.

### File commands

| Name  | Description                                       
| ----- | ------------ |
| appchr | Append Alpha contents to the current record. If the ASCII file is empty and its pointer is zero (as after CRFLAS or CLFL), nonempty Alpha creates the first record and positions the pointer just past the appended characters. Empty Alpha succeeds without changing the file, pointer or available space, including within an existing record. A subsequent GETREC on an empty file reports END OF FL. |
| apprec | Appends Alpha as a new record. Empty Alpha adds an empty record. |
| arclrec | Append characters from the current record to Alpha. The pointer stays immediately after the last character copied. A subsequent read at the end of a nonempty record advances to the next record, even when Alpha is full, or reports END OF FL after the final record. Flag 17 indicates unread characters in the current record. An empty record advances the pointer to the next record when Alpha has room. |
| asroom | Returns the unused space in the current text file in bytes. A new file with N registers has 8N − 1 bytes available. Allow one extra byte per record in addition to its characters. An empty record uses two bytes. A missing file reports FL NOT FOUND. An unreadable file or the wrong file type reports DATA ERROR. |
| clfl | Clears and selects the data or text file named in Alpha, relative to the working directory. Resets its pointer to zero and keeps its allocation. |
| crflas | Create and select a text (ASCII) file named in Alpha, relative to the working directory, with zero records and a zero pointer. The default extension is `.asc`. X specifies the number of registers, up to 31,876. A file can hold up to 1,000 records numbered 0 through 999, with up to 254 bytes per record. APPREC and INSREC report END OF FL at the record limit even if bytes remain. |
| create | Create a mass-storage data file in PATH (or the current directory if PATH is empty). Alpha supplies the filename up to the first comma; `.dat` is added if no extension is supplied. X supplies the number of registers, as for CRFLD (absolute integer part, 1 to 1,000,000). The file starts with a zero pointer and numeric zero registers. CREATE preserves Alpha, the stack, LAST X and the current extended-memory file, and enables stack lift. An existing destination reports DUP FL. Use an explicit matching filename with SAVEAS to convert the allocation to a text file. |
| crfld | Create and select a data file named in Alpha, relative to the working directory. X specifies 1 to 1,000,000 registers. The file starts with numeric zero registers and a zero pointer. The default extension is `.dat`. |
| delchr | Delete characters from the current record. |
| insrec | Inserts Alpha as a new record before the current record in the current text file. Ignores the character pointer. The pointer moves just past the inserted text. At the end of the file, INSREC appends the record. A larger record pointer reports END OF FL. Empty Alpha inserts an empty record. |
| delrec | Deletes the current record from the current text file and shifts later records backward. Ignores the character pointer, leaves the record pointer number unchanged, and resets its character portion to zero. Deleting the last record leaves the pointer at end of file; deleting the only record leaves an empty file with pointer zero. Deleting at or beyond end of file reports END OF FL. |
| curfl | Makes the file named in Alpha the current extended-memory file. Relative names are resolved from the working directory.
| curfl? | Places the current file name in the Alpha register.
| dir | Lists files in PATH, or the working directory when PATH is empty. Use `"files/" PATH DIR` to list the files directory and `CLA PATH DIR` to return to the working directory. PDIR and LS are aliases. DIR preserves all stack registers and LAST X and enables stack lift. |
| emdir | List files in the working directory and return the compatibility value of 600 in X.
| emdirx | Selects the Nth file in the working-directory listing (N in X), recalls its filename including the extension (up to 24 characters) to Alpha and returns its type as Alpha data in X (DA, AS, PR or UN). If the entry does not exist, clears Alpha, returns numeric zero and preserves the current file. |
| emroom | Returns the compatibility value of 600. Actual file allocation is governed by the per-file limits and available disk space.
| flsize | Returns the number of registers in the data or text file named in Alpha. Clear Alpha to use the current file. For a program listing, the result is in bytes. An ambiguous filename reports DUP FL. |
| getp  | Reads the program named in Alpha from the working directory, replacing the last program in memory. Ignores PATH. If the extension is omitted, GETP requires a unique matching program file with an extension beginning with `p` or `P`. Multiple matches raise `DUP FL`. An explicit extension selects the filename directly. Data and text files cannot be loaded as program listings. If the program has line numbers, every line must have a number, the line numbers do not have to be in any order and can be duplicated.  This is useful if you add comments to an existing program with line numbers.
| getpr | Loads the program named in Alpha from the working directory, replacing the last program, and runs it from the first line. Ignores PATH. |
| getr | Copies up to 1,000 registers from the beginning of the data file named in Alpha (relative to the working directory), or the current file if Alpha is clear, to the corresponding main-memory registers.
| getrec | Clears Alpha and reads up to 24 characters from the current text record. Flag 17 signals unread characters. The next read after a complete record advances to the next record or reports END OF FL. |
| getas | Copy a text file from PATH to an existing text file in the working directory. |
| getrx | Copies registers from the current data file, starting at its file pointer, into main-memory registers `bbb` through `eee` specified by `bbb.eee` in X. Advances the file pointer. |
| getsub | Appends the program named in Alpha from the working directory. Ignores PATH. If a running program executes GETSUB, execution resumes at the next instruction. |
| getx | Copies the current data-file register and its type to X, advancing the pointer by one. |
| inschr | Insert Alpha contents at the character pointer. |
| path | Sets PATH to the directory in Alpha and clears the current file selection. Clear Alpha before PATH to use the working directory. |
| path? | Displays PATH. A blank result means the working directory is in use. |
| path+ | Appends Alpha to PATH and clears the current extended-memory file selection. Keep the full path within 230 characters, including its trailing separator. |
| posfl | Searches the current text file from the pointer for the string in Alpha. Returns the position in X and moves the pointer to the match. A miss returns −1 and leaves the pointer unchanged. |
| purfl | Deletes the file named in Alpha from the working directory. An ambiguous name reports DUP FL. PURFL rejects directories. |
| purge | Deletes the file named in Alpha from PATH or the working directory when PATH is empty. The command is programmable and deletes the file immediately without confirmation. |
| rclpt | Return the current file's pointer, or program size in bytes. |
| rclpta | Selects the file named in Alpha relative to the working directory and returns its pointer or program size in bytes. With Alpha clear, uses the current file. |
| reada | Restores calculator status, programs and memory from a file in PATH. Enter the filename without quotes after READA. |
| readp | Replaces the last program in memory with the listing named in Alpha. If the current position was in the replaced program, CC41 positions the calculator at the first line of the new program. |
| readr | Reads the data file named in Alpha from file register zero into R00 onward, stopping at the end of the file or R999. |
| readrx | Reads from the positioned data file into the registers specified by X. |
| reads filename | Restores the calculator status saved by WRTS. Enter the filename without quotes after READS. |
| readsub | Appends the listing named in Alpha after the last program in memory. The current program position is preserved. |
| rename | Renames a file in PATH. Enter the old and new filenames in Alpha, separated by a comma. |
| reszfl | Resize the current data or text file to the allocation specified in X. The data file limit is 1,000,000 registers. |
| saver | Copies all 1,000 main-memory registers to a preallocated data file named in Alpha, relative to the working directory, or to the current file if Alpha is clear. |
| saveas | Copy a text file from the working directory to an existing text or preallocated data file under PATH. |
| savep | Saves a program with the designated global label to the named file. For example, `"label,filename" SAVEP` saves the program containing that label in PATH. If 'label' is omitted then the current program is saved. Omit the extension to reuse a unique program filename or create a new `.p41` file. If the name is ambiguous or conflicts with a data file, specify the full filename. Set flag 58 to omit line numbers. SAVEP listings can be used with comp41 and 41uc.
| saverx | Copies main-memory registers `bbb` through `eee`, specified by `bbb.eee` in X, to the current data file starting at its file pointer. Advances the file pointer. |
| savex | Copies X and its register type to the current data-file register, advancing the pointer by one. |
| seekpt | Set the current file's pointer using X. |
| seekpta | Set the pointer using X for the file named in Alpha, relative to the working directory, or the current file if Alpha is clear. |
| seekr | Positions the mass-storage data file named in Alpha at the file register specified by X. |
| wrta filename | Saves calculator status, programs and memory in PATH or the working directory if PATH is empty. Enter the filename without quotes. Confirm with Y or YES to replace an existing file. |
| wrtp | Saves a program listing using the same Alpha arguments as SAVEP. For example, `"SQUARE,square.p41" WRTP` saves the program containing SQUARE. Use `",square.p41" WRTP` to save the current program. |
| wrtr | Writes R00–R999 to the existing data file named in Alpha, beginning at file register zero. |
| wrtrx | Writes the registers specified by X to the positioned data file. |
| wrts filename | Saves the stack, LAST X, Alpha, flags 0–63, statistics register base and data register allocation. Enter the filename without quotes. In a program, use up to eight characters. |
| zero | Sets all registers in the existing data file named in Alpha to numeric zero and resets its pointer to zero. |

INSREC and DELREC preserve Alpha, the stack, LAST X and the current
file selection. Both enable stack lift. INSREC accepts all 24 Alpha
characters. If the record will not fit, INSREC reports END OF FL and
leaves the file unchanged. Both commands report FL NOT FOUND if the
current file is missing or unset, FL TYPE ERR for the wrong file type
and DATA ERROR for a damaged file.

CURFL and CURFL? preserve the stack and LAST X and enable stack lift. Failed ASROOM
and FLSIZE queries preserve all stack registers and LAST X and enable stack lift.

EMDIR and EMROOM return 600 for HP-41CX compatibility. Use FLSIZE to
check the allocation of a particular file and ASROOM to check free
space in a text file.

SEEKPT and SEEKPTA use the absolute value of X, truncating data addresses to
whole registers and text addresses to three decimal places. For example, `1.002 SEEKPT` selects the
third character of the second record. Both numbers start at zero.

A missing record reports END OF FL. Seeking to or beyond the end of
a nonempty record reports END OF REC. An empty file accepts only
address zero. An empty record accepts only character zero. GETREC can
leave the pointer just past the last character of a record.

POSFL includes the character at the current pointer in its search. It matches case and searches within each record. To find a later occurrence, advance the pointer before searching again.

For example, create a new text file, append one record and search from its beginning:

```text
5 "search" CRFLAS
"red blue" APPREC
0 SEEKPT
"blue" POSFL
GETREC
AVIEW
```

POSFL returns `0.004` in X, the fifth character of record zero. GETREC reads from that position, so AVIEW displays `blue`. A search for `"BLUE"` from the start of the record returns −1.

If SEEKPTA finds the named file but rejects the address, it selects
the file and leaves its pointer unchanged.

GETAS and SAVEAS take `source,destination` in Alpha, or one name to use at
both ends. SAVEAS reads from the working directory and writes under PATH.
GETAS reads under PATH and writes to the working directory. A relative PATH
starts at the working directory. An empty PATH uses that directory for both
ends. Both names use the filename lookup rules above, independently in their respective directories. With PATH set, the mass-storage name must be relative. If either name is ambiguous, the command reports DUP FL without modifying the destination. If both names refer to the same file, its pointer and contents stay unchanged.

For example, with the directory `backup` already present and the named files not yet created, enter:

```text
2 "log.asc" CRFLAS
"sample" APPREC
"backup/" PATH
2 "log.asc" CREATE
"log.asc" SAVEAS
2 "copy.asc" CRFLAS
"log.asc,copy.asc" GETAS
```

CRFLAS creates `log.asc` in the working directory, and APPREC writes the sample record. CREATE preallocates `backup/log.asc` as a data file. SAVEAS copies the text into it and converts it to a text file. The second CRFLAS preallocates the local `copy.asc`, and GETAS copies the backup into that file. Explicit extensions are helpful for transfers when several files share a basename. An omitted extension is also accepted when each name has a unique match in its respective directory.

When copying between different files, both commands retain the destination's
allocation and reset its pointer to zero. Both commands preserve Alpha,
the stack registers, LAST X, and the current file selection.

If the destination fills up, the commands save the portion that fits, including
a shortened final record if there is room for its length and at least one
character. They then report END OF FL, which flag 25 can suppress. A missing
file reports FL NOT FOUND. Other errors leave the destination unchanged.

SAVEP and WRTP are programmable. See [Saving and loading programs](#saving-and-loading-programs) for an example. Both use PATH or the working directory when PATH is empty.
At the keyboard, either command prompts before overwriting an existing file.
Answering N or reaching end of input declines the overwrite.
A running program can create a new destination, and an existing destination reports
DUP FL without prompting. File output failures report DATA ERROR. Both commands preserve the stack and LAST X and enable stack lift.
A missing GETP, GETSUB, GETPR, READP or READSUB input reports FL NOT FOUND and leaves existing program
memory intact. Flag 25 suppresses that error and lets the running program continue;
without flag 25, ordinary program error handling stops execution.

### Loading programs from the working directory

GETP, GETSUB and GETPR use the filename in Alpha and ignore PATH. For example, after `"backup/" PATH`, `"main.p41" GETP` loads `main.p41` from the working directory. `"main.p41" READP` loads `backup/main.p41`. To specify a subdirectory explicitly, use a relative filename such as `"examples/main.p41" GETP`.

GETP replaces the last program in memory. GETSUB appends a program and preserves the current position. GETPR replaces the last program and starts execution at the first line after a successful load. A failed load preserves the previous program and its saved filename for DEJAVU.

## Mass Storage

CC41 implements 17 commands from Section 3, “Mass Storage Operations,” of the [HP 82160A HP-IL Module Owner’s Manual](https://literature.hpcalc.org/community/hp82160a-om-en.pdf#page=33), printed pages 31–41. CC41 uses ordinary files in a directory on your computer.

### Selecting and listing a directory

All 17 commands use PATH. When PATH is empty, they use the working directory, usually the directory where you started CC41. For the examples below, create an empty folder named `backup` in that directory. Enter these commands at the CC41 prompt.

```text
"backup/" PATH
PATH?
DIR
```

PATH? displays the configured path. DIR lists the contents of `backup`. PDIR and LS are aliases for DIR. To list the working directory, enter `CLA PATH DIR`. Set `"backup/" PATH` again before continuing. Changing PATH clears the mass-storage file position.

### Creating a data file and copying all registers

CREATE takes the filename from Alpha and the register count from the absolute integer part of X. It accepts 1 to 1,000,000 registers and adds `.dat` when you omit the extension. A new file contains numeric zeros and starts at register zero. An existing destination reports DUP FL.

To back up all 1,000 data registers, store a value in R00, create a file and write the registers with WRTR. Then change R00 and restore the registers with READR.

```text
42 STO 00
1000 "SAVE" CREATE
"SAVE" WRTR
0 STO 00
"SAVE" READR
RCL 00
```

X now contains 42. READR replaces the corresponding calculator registers, so save any values you want to keep first. Use DIR to see `SAVE.dat` in the selected directory.

### Transferring selected registers

WRTR, READR, WRTRX, READRX, SEEKR and ZERO operate on existing data files. Their file position is independent of the extended-memory file selected by CURFL. These commands preserve Alpha, the stack and LAST X, and enable stack lift.

WRTR copies R00–R999 to file registers 0–999. The file must hold at least 1,000 registers. Any additional registers retain their values. READR copies from file register zero into R00 onward, stopping at the end of the file or R999. Registers beyond a short file retain their values. Both commands take the filename from Alpha and leave the file positioned after the last register copied.

SEEKR takes the filename from Alpha and the zero-based file register from the absolute integer part of X. WRTRX and READRX continue from the current file position, even if Alpha changes. If no file is positioned, CC41 also accepts a filename in Alpha and uses that file’s stored pointer. Without either, the command reports FL TYPE ERR.

For WRTRX and READRX, X specifies the inclusive main-memory range `bbb.eee`. For example, `4.006` selects R04–R06. If the ending register is smaller than the starting register, only the first register is transferred. An integer such as `2` selects R02 alone. Each successful transfer advances the file pointer by the number of registers copied.

The following example uses a new file. It writes three values, positions the file at register 1 and reads that value into R02.

```text
14 STO 04
25 STO 05
36 STO 06
10 "NUM" CREATE
0 SEEKR
4.006 WRTRX
1 SEEKR
2 READRX
RCL 02
```

X now contains 25. Use `"NUM" ZERO` to fill the same file with numeric zeros and reset its pointer without changing its size. If the requested block does not fit, CC41 reports END OF FL and leaves the file and calculator registers intact. A register outside R00–R999 reports NONEXISTENT. See the HP 82160A HP-IL Module Owner’s Manual, section 3, pages 34–36, and appendix B, pages 66–67.

### Renaming a mass-storage file

Enter `"oldname,newname" RENAME` to rename a file in PATH or in the working directory when PATH is empty. Both names must be single filenames. If the new name omits the extension, CC41 retains the original extension. For example, `"NUM,ARCHIVE" RENAME` renames `NUM.dat` to `ARCHIVE.dat`. The contents and file pointer are preserved. An existing destination reports DUP FL. See the HP 82160A HP-IL Module Owner’s Manual, section 3, page 38.

### Deleting a mass-storage file with PURGE

Set PATH to the directory and put a single filename in Alpha. For example, `"backup/" PATH` followed by `"report.dat" PURGE` deletes `backup/report.dat` without prompting. If `report.dat` also exists in the working directory, that copy stays intact. Use `CLA PATH` to select the working directory. See the HP 82160A HP-IL Module Owner’s Manual, section 3, pages 38–39, and appendix B, pages 66–67.

Use the full filename for an exact match. If you omit the extension, CC41 looks for a unique match under its usual filename rules. An ambiguous name reports DUP FL. An empty or invalid name, wildcard or directory component reports NAME ERR. A missing file reports FL NOT FOUND. Directories and symbolic links report FL TYPE ERR. Read-only files and permission failures report FL SECURED.

PURGE preserves Alpha, PATH, the stack and LAST X, and enables stack lift. It clears the current file selection only when it deletes the selected file. If PURGE deletes the working directory’s `cc41.mem`, CC41 skips the automatic save on exit so the file stays deleted.

### Saving and loading programs

WRTP saves a text listing using the same Alpha arguments as SAVEP. Put the global label and destination filename in Alpha, separated by a comma. Use `",square.p41" WRTP` to save the current program, or `"SQUARE" WRTP` to use the label as the filename. Set flag 58 to omit line numbers.

For example, with a program containing `LBL SQUARE`, `X^2` and `RTN` in memory, enter:

```text
"SQUARE,square.p41" WRTP
DIR
```

DIR shows `square.p41` in `backup`. At the prompt, WRTP asks before replacing an existing file. A running program reports DUP FL instead.

To load the listing and run it, start with empty program memory or use `GTO..` to select an empty program slot.

```text
"backup/" PATH
"square.p41" READP
12 XEQ SQUARE
```

X now contains 144. To add a second listing without replacing the last program, use `"sub1.p41" READSUB` after preparing the two files below.

#### Loading programs with READP and READSUB

READP and READSUB load files from PATH or from the working directory when PATH is empty. Both commands are programmable. Put the filename in Alpha before executing the command. For example, `"backup/" PATH` followed by `"main.p41" READP` loads `backup/main.p41`. Use `CLA PATH` to return to the working directory. Both commands preserve Alpha, the stack and LAST X.

READP replaces the last program. To keep all existing programs, execute `GTO..` before READP to select an empty program slot. READSUB always appends. When the caller remains in memory, execution continues at the instruction after the load. When READP replaces the running program, execution begins at the first instruction of the new program.

Save the following program as `sub1.p41` in `backup`. In the same directory, create `sub2.p41` with `LBL SUB2`, `7` and `RTN` on separate lines. Match the case of the labels.

```text
LBL SUB1
4
"sub2.p41" READSUB
XEQ SUB2
+
RTN
```

Enter `"sub1.p41" READSUB` and then `XEQ SUB1`. SUB1 loads SUB2 with READSUB, calls it and adds 7 to 4. X now contains 11.

See the HP 82160A HP-IL Module Owner’s Manual, section 3, pages 33–34 and 39–40. CC41 reads text listings. These files carry no HP-IL key assignments, privacy flags or automatic execution settings. At the prompt, use `RUN` or `XEQ` to start the loaded program.

### Saving and restoring calculator status

WRTS saves the stack, LAST X, Alpha, flags 0–63, the statistics register base and the data register allocation. READS restores that status from a file under PATH or from the working directory when PATH is empty. Enter the filename after the command without quotes. Both commands are programmable. Use a filename of up to eight characters in a program.

```text
25
WRTS state.st
99
READS state.st
```

X returns to 25. WRTS replaces an existing status file without prompting. To save the contents of the data registers and program memory as well, use WRTA.

### Saving and restoring a complete session

WRTA saves calculator status, data registers and programs. READA restores them from the named snapshot, replacing the current contents. Use these commands at the prompt with an unquoted filename.

```text
73 STO 01
WRTA work.mem
0 STO 01
READA work.mem
RCL 01
```

X now contains 73. If `work.mem` already exists, enter Y or YES to replace it. Any other reply or end of input keeps the existing file. A failed restore preserves the current calculator state.

The example uses `backup/work.mem`. Automatic [continuous memory](#enabling-and-disabling-continuous-memory) uses `cc41.mem` in the working directory regardless of PATH.

## Flags

CC41 has 64 flags numbered 0–63. Use SF to set a flag and CF to clear it. FS? and FC? test the flag. For example, `SF 26` enables sound and `FC? 26` tests whether sound is disabled.
CC41 allows you to set, clear and test system flags as well as user flags. Reserved flags have no assigned behavior in this release.

### Flag Overview

| Flag No.  | Description                                       
| --------- | -------------------------------------------------- |
| 0-10  | User flags. Hexadecimal arithmetic and shifts also use flag 0 for carry or borrow. |
| 11-29 | Control Flags
| 30-59 | System flags |
| 60-63 | Console display flags |

### Control Flags

| Flag No.  | Description                                       
| --------- | -------------------------------------------------- |
| 11    | Reserved (Automatic Execution)
| 12-16, 18-20 | Reserved (External Device Control) |
| 17 | Text-record continuation. GETREC and ARCLREC set this flag while unread characters remain in the current record. |
| 21 | Enables PRA output. With this flag set, VIEW, AVIEW and FVIEW also stop a running program. |
| 22 | Numeric entry. Set by numeric input, including PSE, and by ANUM when it finds a number. |
| 23 | Alpha entry. Set by literal keyboard input, including PSE, and can be cleared to detect new input. |
| 24 | Suppresses OUT OF RANGE errors. ERRNO still records error 2. |
| 25 | Suppresses the next error and lets a running program continue. CC41 clears the flag when it handles the error. Use ERRNO to inspect the error number. |
| 26 | Enables BEEP and TONE. Set by default. |
| 27    | User Mode enabled when set.
| 28-29 | Flag 28 selects a decimal point when set and a decimal comma when clear. Flag 29 enables digit grouping. Both are set by default. |

### System Flags

| Flag No.  | Description                                       
| --------- | -------------------------------------------------- |
| 31 | DMY sets this flag for day-month-year order. MDY clears it for month-day-year order. |
| 36-39 | Encode the digit count selected by FIX, SCI or ENG. Flag 36 is the low bit. |
| 40-41 | FIX sets flag 40 and clears flag 41. SCI clears both flags. ENG clears flag 40 and sets flag 41. |
| 42-43 | Angular mode. GRAD sets flag 42, RAD sets flag 43 and DEG clears both. |
| 44 | Reserved (Continuous On)
| 48    | Alpha keyboard active. AON sets it and AOFF clears it. |
| 49    | Reserved (Low Battery)
| 50 | Message displayed. AVIEW, VIEW and PROMPT set this flag. CLD clears it. PSE uses it to select its initial display. |
| 55 | Reserved (Printer present)


### Miscellaneous CC41 System Flags

CC41 uses these flags for program listings and continuous memory.

| Flag No.  | Description                                       
| --------- | -------------------------------------------------- |
| 56 | Reserved CC41 system flag
| 57 | Reserved. Use CHECK and BREAK for conditional stops and CLCHECK to disable checking. |
| 58 | Omits line numbers from LIST, SAVEP and WRTP output when set. |
| 59 | Disables automatic continuous memory when set. CC41 sets this flag on initialization. Use CF 59 to enable continuous memory. |

### Console Display Flags

Console display flags determine what is displayed as console output as a result of user interaction. These flags can be set, cleared and tested by the user.

| Flag No.  | Description                                       
| --------- | -------------------------------------------------- |
| 60 | When set will display the 16th digit in the number regardless of the current FIX, ENG and SCI setting.  This flag is clear on startup.
| 61 | When set suppresses "Reading/Writing filename.ext" messages when reading or writing files. This flag is clear on startup.
| 62 | Displays just the X register contents instead of the entire stack when set. This flag is clear on startup.
| 63 | Display stack, LAST X and alpha register contents when set. This flag is set on startup. Clearing this flag results in no output. 

## Error Number Table

ERRNO recalls the last error number into X. CLERR resets it to zero. For example, `CLERR SF 25 "missing.p41" READP ERRNO` returns 12 if the file is missing. Flag 25 allows execution to continue after the error.

| Error No. | Description |
| --- | --- |
| 0 | No Error |
| 1 | DATA ERROR |
| 2 | OUT OF RANGE |
| 3 | NONEXISTENT |
| 4 | ALPHA DATA |
| 5 | FLAG/HEX DATA |
| 6 | MEMORY LOST |
| 7 | XAIL ERROR |
| 8 | DATA ERROR Y |
| 9 | DATA ERROR X |
| 10 | DATA ERROR Z |
| 11 | NAME ERR |
| 12 | FL NOT FOUND |
| 13 | DUP FL |
| 14 | NO ROOM |
| 15 | END OF FL |
| 16 | FL SIZE ERR |
| 17 | FL TYPE ERR |
| 18 | END OF REC |
| 19 | REC TOO LONG |
| 20 | FL SECURED |
| 99 | UNKNOWN |

## Error Messages

These tables map the HP-41CX owner's manual messages to CC41 error numbers.
See the HP-41CX Owner’s Manual, Volume 2, Appendix A, printed pages 354–359.

Messages marked “Not Implemented” have no corresponding CC41 error
number. Informational messages appear separately below.

| Error message | CC41 error number |
| --- | --- |
| ALPHA DATA | 4 |
| DATA ERROR | 1 |
| DATA ERROR X | 9 |
| DATA ERROR Y | 8 |
| DATA ERROR Z | 10 |
| DUP FL | 13 |
| END OF FL | 15 |
| END OF REC | 18 |
| FL NOT FOUND | 12 |
| FL SECURED | 20 |
| FL SIZE ERR | 16 |
| FL TYPE ERR | 17 |
| MEMORY LOST | 6 |
| NAME ERR | 11 |
| NONEXISTENT | 3 |
| NO ROOM | 14 |
| OUT OF RANGE | 2 |
| REC TOO LONG | 19 |

### Not Implemented Messages

| Error message | Status in CC41 |
| --- | --- |
| CHKSUM ERR | Not Implemented |
| KEYCODE ERR | Not Implemented |
| NO DRIVE | Not Implemented |
| NO SUCH ALM | Not Implemented |
| PRIVATE | Not Implemented |
| RAM | Not Implemented |
| ROM | Not Implemented |

### Informational Messages

| Informational message | Status in CC41 |
| --- | --- |
| ERROR=Dnn | Not Implemented |
| ERROR=Rnn | Not Implemented |
| NO | Implemented (displayed as no) |
| NULL | Not Implemented |
| PACKING | Not Implemented |
| TRY AGAIN | Not Implemented |
| YES | Implemented (displayed as yes) |



### Additional CC41 Errors

CC41 also defines these numbered errors beyond the manual's Appendix A list:

| Error message | CC41 error number |
| --- | --- |
| FLAG/HEX DATA | 5 |
| XAIL ERROR | 7 |
| UNKNOWN | 99 |

## CC41 Functions Summary

**Version 0.46.06 Alpha**

This table combines CC41 commands with the built-in HP-41CX function set, including the HP-41C base functions. Optional-module and printer-module functions are included when CC41 implements them, with the HP availability columns referring to built-in support. User programs, individual Alpha characters, and subsidiary text-editor/stopwatch keystrokes are outside the scope. ADV remains included because it is built into the calculator. Individual digit, decimal-point, comma, and quote entry rows are omitted. Core keyboard operations and the EEX exponent-entry key are included for completeness.

**Legend:** In the Programmable column, `Y` means yes and `N` means no. In the CC41, HP-41C and HP-41CX columns, `Y` means supported and `-` means unavailable or inapplicable. The CC41 column indicates a registered command with the same purpose. HP-41C means the unexpanded base calculator; HP-41CX includes its built-in extended, memory, clock, alarm, and stopwatch functions. Different spellings are combined; materially different operations remain separate.

**HP reference:** HP stands for Hewlett-Packard. In the Notes column, “HP table p.” refers to the Function Tables in Hewlett-Packard's [HP-41CX Owner's Manual, Volume 2: Operation in Detail (local transcription)](hp41cx-om-vol2-en-transcription.md), printed pages 414–438. These are the manual's printed page numbers, not the PDF page numbers shown in the transcription headings. A range such as “HP table p. 416–438” identifies the relevant group of tables rather than a single entry's exact page; “§” means a section of the same manual. References to HP behavior and HP program bytes describe the physical HP-41 calculators, not CC41.

**Mass Storage** uses `Y` for commands listed under Mass Storage Operations in the HP 82160A function index and `-` for other commands. See Section 3, “Mass Storage Operations,” in the [HP 82160A HP-IL Module Owner’s Manual](https://literature.hpcalc.org/community/hp82160a-om-en.pdf#page=33), printed pages 31–41.

**Programmable** refers to CC41 when a CC41 command exists, otherwise to HP-41CX. Notes identify platform differences. A stored numeric/text literal is programmable even though its individual entry keys or mode toggle may not be. Byte counts always describe physical HP program memory, never CC41 storage. They remain applicable to HP instructions even where CC41 disallows programming the corresponding command.

**Path** describes directory selection in CC41.

- `follows` uses PATH, or the working directory when PATH is empty.
- `default` uses the working directory for relative filenames or directory listings, regardless of PATH.
- `both` uses both locations for a transfer or can reload a program from either location. See GETAS, SAVEAS and DEJAVU.
- A blank cell means the command makes no directory choice. Current-file commands use the selected filename directly.

### Functions

| Function / Command | Programmable | CC41 | HP-41C | HP-41CX | Mass Storage | HP-41 Program Bytes | Path | Notes |
| --- | :---: | :---: | :---: | :---: | :---: | --- | :---: | --- |
| % | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| %CH | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| * | Y | Y | Y | Y | - | 1 | | HP keyboard: ×. HP table p. 423–424. |
| + | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| - | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| / | Y | Y | Y | Y | - | 1 | | HP keyboard: ÷. HP table p. 423–424. |
| 1/X | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| 10^X | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| ABOUT | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| ABS | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| ACOS | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| AD-H | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| ADATE | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| ADV | Y | Y | Y | Y | - | 1 | | CC41 emits a newline; HP advances printer paper when a printer is present. HP table p. 416–438. |
| AH-D | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| ALENG | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| ALMCAT | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| ALMNOW | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| ALPHA | N | - | Y | Y | - | - | | HP keyboard mode toggle; CC41 `alpha` is a text instruction, listed under TEXT. HP table p. 416–432. |
| AND | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| ANUM | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| AOFF | Y | Y | Y | Y | - | 1 | | Ends Alpha keyboard input and clears flag 48. HP table p. 416–438. |
| AON | Y | Y | Y | Y | - | 1 | | Activates Alpha keyboard input and sets flag 48. HP table p. 416–438. |
| APPCHR | Y | Y | - | Y | - | 2 | | Appends nonempty Alpha to the current record or creates record zero in an empty file at pointer zero. Empty Alpha preserves the pointer and contents, as verified on V41. HP manual p. 224. |
| APPEND | Y | Y | Y | Y | - | 1+m [T] | | CC41: `append text`; HP: stored text beginning with the append character (included in m). HP table p. 196, 436. |
| APPREC | Y | Y | - | Y | - | 2 | | Appends a new record. Empty Alpha adds an empty record. HP table p. 425–428. |
| ARCL | Y | Y | Y | Y | - | 2 | | Recalls up to six Alpha characters, a formatted number or six positions of flag data. Use HARCL for hexadecimal text. HP table p. 416–438. |
| ARCLL | Y | Y | - | - | - | - | | Recalls up to eight Alpha characters. Flag data appears as hexadecimal text. |
| ARCLREC | Y | Y | - | Y | - | 2 | | Appends record text to Alpha and leaves the pointer just past the last character copied. Flag 17 signals more text in this record. The next read after a completed record advances or reports END OF FL. HP manual p. 226. |
| AROT | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| ASHF | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| ASHFL | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| ASIN | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| ASN | N | - | Y | Y | - | - | | HP table p. 416–432. |
| ASROOM | Y | Y | - | Y | - | 2 | | Returns unused text space in bytes. Each CC41 register holds eight bytes, compared with seven on the HP-41CX. HP table p. 425–428. |
| ASTO | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| ASTOL | Y | Y | - | - | - | - | | Stores the first eight Alpha characters in a register. |
| ATAN | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| ATIME | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| ATIME24 | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| ATOX | Y | Y | - | Y | - | 2 | | Returns an unsigned character code. HP table p. 417–438. |
| AVERSION | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| AVIEW | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| BACKSPACE | N | - | Y | Y | - | - | | HP ← key: context-sensitive entry deletion, line deletion, or message clearing. HP table p. 416–432. |
| BEEP | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| BREAK | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| BST | N | Y | Y | Y | - | - | | CC41 aliases: `b`, `bst`. HP table p. 416–432. |
| CAT | N | Y | Y | Y | - | - | default | Only CAT 4 lists files in the working directory. CAT 1 lists global labels, CAT 3 lists commands and CAT 9 lists programmable commands. CAT 6 lists global labels in USER mode. CAT 2, CAT 5 and CAT 6 outside USER mode report NOT IMPLEMENTED. HP-41C supports catalogs 1–3 and HP-41CX supports 1–6. HP table p. 416–432. |
| CF | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| CHANGES | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| CHECK | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| CHS | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| CLA | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| CLALL | N | Y | Y | Y | - | - | | CC41: `clall`; HP: memory-clear key sequence. Reset scope differs; HP preserves clock time/date. HP table p. 416–432. |
| CLALMA | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| CLALMX | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| CLCHECK | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| CLD | Y | Y | Y | Y | - | 1 | | Clears the message-displayed flag (50). Previous terminal output remains visible. HP table p. 416–438. |
| CLERR | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| CLFL | Y | Y | - | Y | - | 2 | default | Clears and selects the named data or text file. HP table p. 425–428. |
| CLK12 | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| CLK24 | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| CLKEYS | N | - | - | Y | - | - | | HP table p. 416. |
| CLKT | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| CLKTD | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| CLOCK | Y | Y | - | Y | - | 2 | | CC41 displays host time; both implementations stop a running program. HP table p. 429–431. |
| CLP | N | Y | Y | Y | - | - | | HP table p. 416–432. |
| CLRALMS | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| CLRG | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| CLRGX | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| CLS | Y | Y | Y | Y | - | 1 | | HP spelling: CLΣ. HP table p. 416–438. |
| CLST | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| CLWATCH | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| CLX | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| COPY | N | - | Y | Y | - | - | | Copies a ROM program into main memory; HP editing operation. HP table p. 416–432. |
| CORRECT | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| COS | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| CREATE | Y | Y | - | - | Y | - | follows | Creates a data file in PATH. On the HP-41, this function requires the optional HP-IL module. |
| CRFLAS | Y | Y | - | Y | - | 2 | default | Creates and selects a text file with up to 31,876 registers and 1,000 records. HP table p. 425–428. |
| CRFLD | Y | Y | - | Y | - | 2 | default | Creates and selects a data file with 1 to 1,000,000 registers. HP table p. 425–428. |
| CURFL | Y | Y | - | - | - | - | default | Selects the file named in Alpha. |
| CURFL? | Y | Y | - | - | - | - | | Recalls the current filename into Alpha. |
| D-H | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| D-R | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| DATE | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| DATE+ | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| DDAYS | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| DEC | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| DEG | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| DEJAVU | N | Y | - | - | - | - | both | Clears the calculator and reloads the last program from its saved location, even if PATH has changed. |
| DEL | N | - | Y | Y | - | - | | HP table p. 416–432. |
| DELCHR | Y | Y | - | Y | - | 2 | | Deletes characters from the pointer in the current record. HP table p. 425–428. |
| DELREC | Y | Y | - | Y | - | 2 | | Deletes the current record and moves later records back one position. HP table p. 425–428. |
| DIR | Y | Y | - | - | Y | - | follows | Lists the contents of PATH, or the working directory when PATH is empty. PDIR and LS are aliases. |
| DMY | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| DOW | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| DROP | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| DROPL | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| DSE | Y | Y | Y | Y | - | 2 | | Decrements the counter and skips the next instruction when the new counter is at or below the final value. HP table p. 416–438. |
| DSEL | Y | Y | - | - | - | - | | Decrements the counter in `aaaaaa.bbbbbbeee` and skips the next instruction when the new counter is at or below the final value. |
| E^X | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| E^X-1 | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| ED | Y | - | - | Y | - | 2 | | HP table p. 425–430; §§14, 17. |
| EEX | N | Y | Y | Y | - | within [N] | | Numeric-entry key, not a standalone stored instruction; contributes one byte within [N]. |
| EMDIR | Y | Y | - | Y | - | 2 | default | Lists files in the working directory and returns 600 for HP-41CX compatibility. HP table p. 425–428. |
| EMDIRX | Y | Y | - | Y | - | 2 | default | Selects the Nth file in the working directory and returns its name in Alpha and type in X. HP table p. 425–428. |
| EMROOM | Y | Y | - | Y | - | 2 | | Returns 600 for HP-41CX compatibility. Use ASROOM to check free space in a text file. HP table p. 425–428. |
| END | Y | Y | Y | Y | - | 3 | | HP table p. 432; §12. |
| ENG | Y | Y | Y | Y | - | 2 | | Selects engineering notation, clears flag 40 and sets flag 41. HP table p. 416–438. |
| ENTER | Y | Y | Y | Y | - | 1 | | HP spelling: ENTER↑. HP table p. 416–438. |
| ERRNO | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| EXEQ | Y | Y | - | - | - | - | follows | Runs the system command or script named in Alpha using PATH. |
| FACT | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| FC? | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| FC?C | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| FIX | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| FLSIZE | Y | Y | - | Y | - | 2 | default | Returns the number of registers in a data or text file, or bytes for a program listing. With Alpha clear, uses the current file. HP table p. 425–428. |
| FRC | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| FS? | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| FS?C | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| FVIEW | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| GETAS | Y | Y | - | Y | - | 2 | both | Copies a text file from PATH into an existing text file in the working directory. The HP-41CX uses external mass storage. HP table p. 425–428. |
| GETKEY | Y | Y | - | Y | - | 2 | | Returns an HP keycode in X without waiting for Return. Returns zero after ten seconds without input or at end of input. See manual pp. 316–317. |
| GETKEYX | Y | Y | - | Y | - | 2 | | Uses the interval in X. A magnitude above 99.9 seconds reports DATA ERROR. Returns a keycode in Y and a character code in X. On Windows consoles, negative intervals detect a press and positive intervals wait for release. Terminals respond to a press for either sign. HP table p. 438. |
| GETP | Y | Y | - | Y | - | 2 | default | Loads a program from the working directory, replacing the last program in memory. HP table p. 425–428. |
| GETPR | N | Y | - | - | - | - | default | Loads a program from the working directory and runs it from the first line. |
| GETR | Y | Y | - | Y | - | 2 | default | Reads up to 1,000 registers starting at file register zero. With Alpha clear, uses the current file. HP table p. 425–428. |
| GETREC | Y | Y | - | Y | - | 2 | | Clears Alpha and reads record text. Uses the same pointer and flag 17 behavior as ARCLREC. HP manual p. 226. |
| GETRX | Y | Y | - | Y | - | 2 | | Reads the range of registers specified in X from the current file pointer. HP table p. 425–428. |
| GETSUB | Y | Y | - | Y | - | 2 | default | Appends a program from the working directory to program memory. HP table p. 425–428. |
| GETX | Y | Y | - | Y | - | 2 | | Reads the current file register into X and advances the pointer by one. HP table p. 425–428. |
| GRAD | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| GTO | Y | Y | Y | Y | - | 2–3 or 2+m [G] | | HP table p. 433. |
| GTO. | N | Y | Y | Y | - | - | | HP table p. 416–432. |
| GTO.. | N | Y | Y | Y | - | - | | HP table p. 416–432. |
| H+ | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| H- | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| H-D | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| HARCL | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| HASTO | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| HMS | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| HMS+ | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| HMS- | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| HR | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| HXNBR | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| INSCHR | Y | Y | - | Y | - | 2 | | Inserts Alpha at the current character position. HP table p. 425–428. |
| INSREC | Y | Y | - | Y | - | 2 | | Inserts Alpha as a new record before the current record. HP table p. 425–428. |
| INT | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| ISG | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| ISGL | Y | Y | - | - | - | - | | Increments the counter in `aaaaaa.bbbbbbeee` and skips the next instruction when the counter exceeds the final value. |
| LASTX | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| LBL | Y | Y | Y | Y | - | 1–2 or 4+m [L] | | HP table p. 433. |
| LIST | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| LN | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| LN1+X | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| LOG | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| MDY | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| MEAN | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| MOD | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| NOT | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| NUMBER | Y | Y | Y | Y | - | variable [N] | | CC41: `nbr` / numeric program literal. See [N]. HP table p. 196. |
| OCT | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| OFF | N | Y | Y | Y | - | 1 | default | CC41 aliases `exit` and `off` quit the application. With flag 59 clear, CC41 saves `cc41.mem` in the working directory. HP OFF is programmable. HP table p. 416–438. |
| ON | N | - | Y | Y | - | - | | HP continuous-on function / power key; no stored instruction. HP table p. 416–432. |
| OR | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| OS? | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| P-R | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| PACK | N | - | Y | Y | - | - | | HP table p. 416–432. |
| PASN | Y | - | - | Y | - | 2 | | HP table p. 417–438. |
| PATH | Y | Y | - | - | - | - | | Sets PATH from Alpha and clears the current file selection. Use `CLA PATH` to reset it. |
| PATH+ | Y | Y | - | - | - | - | | Appends Alpha to PATH and clears the current file selection. |
| PATH? | Y | Y | - | - | - | - | | Displays PATH. A blank result means the working directory is in use. |
| PCLPS | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| PI | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| POSA | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| POSFL | Y | Y | - | Y | - | 2 | | Searches the current text file for the string in Alpha. HP table p. 425–428. |
| PRA | Y | Y | - | - | - | - | | Optional HP printer/HP-IL function. CC41 outputs Alpha to the console when flag 21 is set. |
| PRGM | N | - | Y | Y | - | - | | HP table p. 416–432. |
| PROMPT | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| PRSTK | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| PSE | Y | Y | Y | Y | - | 1 | | Pauses until one second of inactivity. Accepts numeric and Alpha input. A function key stops the program and executes the function. HP manual pp. 315, 319, 438. |
| PSIZE | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| PURFL | Y | Y | - | Y | - | 2 | default | Deletes the named file. An ambiguous name reports DUP FL. HP table p. 425–428. |
| PURGE | Y | Y | - | - | Y | 2 | follows | Deletes the file named in Alpha. HP 82160A manual pp. 38–39. |
| R-D | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| R-P | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| RAD | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| RAND | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| RC* | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| RC+ | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| RC- | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| RC/ | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| RCL | Y | Y | Y | Y | - | 1–2 [R] | | HP table p. 421–422. |
| RCLAF | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| RCLALM | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| RCLFLAG | Y | Y | - | Y | - | 2 | | Recalls flags 00–63 into X. HP table p. 417–438. |
| RCLPT | Y | Y | - | Y | - | 2 | | Returns the current file pointer or program size in bytes. HP table p. 425–428. |
| RCLPTA | Y | Y | - | Y | - | 2 | default | Returns the named file’s pointer or program size in bytes. With Alpha clear, uses the current file. HP table p. 425–428. |
| RCLST | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| RCLSW | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| RDN | Y | Y | Y | Y | - | 1 | | HP spelling: RDN / R↓. HP table p. 416–438. |
| READA | N | Y | - | - | Y | - | follows | Restores the calculator session saved by WRTA. |
| READP | Y | Y | - | - | Y | 2 | follows | Replaces the last program with the listing from PATH using the filename in Alpha. HP 82160A manual pp. 33, 40. |
| READR | Y | Y | - | - | Y | 2 | follows | Reads a data file from register zero into R00 onward. HP 82160A manual pp. 35. |
| READRX | Y | Y | - | - | Y | 2 | follows | Reads the positioned file into the range specified by X. HP 82160A manual pp. 35–36. |
| READS | Y | Y | - | - | Y | - | follows | Restores calculator status from a WRTS file under PATH. |
| READSUB | Y | Y | - | - | Y | 2 | follows | Appends the listing from PATH using the filename in Alpha and preserves program position. HP 82160A manual pp. 34, 40. |
| REGMOVE | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| REGSWAP | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| RENAME | Y | Y | - | - | Y | 2 | follows | Renames a file using old and new filenames in Alpha. HP 82160A manual pp. 38. |
| RESZFL | Y | Y | - | Y | - | 2 | | Changes the number of registers in the current file. HP table p. 425–428. |
| RND | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| RTN | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| RUN | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| RUNSW | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| RUP | Y | Y | Y | Y | - | 1 | | HP spelling: R↑. HP table p. 416–438. |
| S+ | Y | Y | Y | Y | - | 1 | | HP spelling: Σ+. HP table p. 423–424. |
| S- | Y | Y | Y | Y | - | 1 | | HP spelling: Σ−. HP table p. 423–424. |
| SAVEAS | Y | Y | - | Y | - | 2 | both | Copies a text file from the working directory to an existing text or data file under PATH. The HP-41CX uses external mass storage. HP table p. 425–428. |
| SAVEP | Y | Y | - | Y | - | 2 | follows | Saves a program listing under PATH. A running program reports DUP FL if the destination exists. HP table p. 425–428. |
| SAVER | Y | Y | - | Y | - | 2 | default | Writes all 1,000 main-memory registers starting at file register zero. The file must already have at least 1,000 registers. With Alpha clear, uses the current file. HP table p. 425–428. |
| SAVERX | Y | Y | - | Y | - | 2 | | Writes the range of registers specified in X starting at the current file pointer. HP table p. 425–428. |
| SAVEX | Y | Y | - | Y | - | 2 | | Writes X at the current file pointer and advances it by one register. HP table p. 425–428. |
| SCI | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| SDEV | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| SEEKPT | Y | Y | - | Y | - | 2 | | Sets the current file pointer. A missing record reports END OF FL. A character at or beyond the end of a nonempty record reports END OF REC. HP table p. 425–428. |
| SEEKPTA | Y | Y | - | Y | - | 2 | default | Selects the named file and sets its pointer. A rejected address leaves the pointer unchanged and the file selected. With Alpha clear, uses the current file. HP table p. 425–428. |
| SEEKR | Y | Y | - | - | Y | 2 | follows | Positions the data file named in Alpha at the register specified by X. HP 82160A manual pp. 34–36. |
| SETAF | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| SETDATE | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| SETIME | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| SETSW | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| SF | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| SHFL | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| SHFR | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| SIGN | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| SIN | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| SIZE | N | Y | Y | Y | - | - | | HP table p. 416–432. |
| SIZE? | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| SQRT | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| SREG | Y | Y | Y | Y | - | 2 | | HP spelling: ΣREG. HP table p. 416–438. |
| SREG? | Y | Y | - | Y | - | 2 | | HP spelling: ΣREG?. HP table p. 417–438. |
| SST | N | Y | Y | Y | - | - | | CC41 aliases: `s`, `sst`. HP table p. 416–432. |
| ST* | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| ST+ | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| ST- | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| ST/ | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| STO | Y | Y | Y | Y | - | 1–2 [R] | | HP table p. 421–422. |
| STOFLAG | Y | Y | - | Y | - | 2 | | HP table p. 417–438. CC41 extends full and selective flag restoration to flags 00–63. |
| STOP | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| STOPSW | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| STOST | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| SW | Y | - | - | Y | - | 2 | | HP table p. 425–430; §§14, 17. |
| SWPT | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| T+X | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| TAN | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| TEXT | Y | Y | Y | Y | - | 1+m [T] | | CC41: `alpha text`; HP: stored Alpha literal, distinct from the ALPHA mode key. HP table p. 196, 436. |
| TIME | Y | Y | - | Y | - | 2 | | HP table p. 429–431. |
| TONE | Y | Y | Y | Y | - | 2 | | CC41 plays one of ten tones (0–9) through host audio when flag 26 is set. HP table p. 438. |
| TRACE | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| TRACEX | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| UNWATCH | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| USAGE | N | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| USER | Y | Y | Y | Y | - | - | | CC41 USER mode permits direct execution of global labels; HP toggles the assigned User keyboard. CC41 programmable; HP mode key is not. HP table p. 416–432. |
| VERSION | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| VIEW | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| WATCH | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| WRTA | N | Y | - | - | Y | - | follows | Saves calculator status, programs and memory. Prompts before replacing an existing file. |
| WRTP | Y | Y | - | - | Y | - | follows | Saves a program listing like SAVEP. A running program reports DUP FL if the destination exists. |
| WRTR | Y | Y | - | - | Y | 2 | follows | Writes R00–R999 to the named data file from register zero. HP 82160A manual pp. 35. |
| WRTRX | Y | Y | - | - | Y | 2 | follows | Writes the range specified by X to the positioned data file. HP 82160A manual pp. 35–36. |
| WRTS | Y | Y | - | - | Y | - | follows | Saves calculator status for READS. |
| X<0? | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| X<=0? | Y | Y | Y | Y | - | 1 | | HP spelling: X≤0?. HP table p. 416–438. |
| X<=NN? | Y | Y | - | Y | - | 2 | | HP spelling: X≤NN?. HP table p. 417–438. |
| X<=Y? | Y | Y | Y | Y | - | 1 | | HP spelling: X≤Y?. HP table p. 416–438. |
| X<> | Y | Y | Y | Y | - | 2 | | HP table p. 416–438. |
| X<>0? | Y | Y | Y | Y | - | 1 | | HP spelling: X≠0?. HP table p. 416–438. |
| X<>F | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| X<>NN? | Y | Y | - | Y | - | 2 | | HP spelling: X≠NN?. HP table p. 417–438. |
| X<>Y | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| X<>Y? | Y | Y | Y | Y | - | 1 | | HP spelling: X≠Y?. HP table p. 416–438. |
| X<NN? | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| X<Y? | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| X=0? | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| X=NN? | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| X=Y? | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| X>0? | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| X>=NN? | Y | Y | - | Y | - | 2 | | HP spelling: X≥NN?. HP table p. 417–438. |
| X>NN? | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| X>Y? | Y | Y | Y | Y | - | 1 | | HP table p. 416–438. |
| X^2 | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| XAIL | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| XEQ | Y | Y | Y | Y | - | 2–3 or 2+m [E] | | HP table p. 435. |
| XOR | Y | Y | - | - | - | - | | CC41 extension; no built-in HP-41C/CX equivalent. |
| XTOA | Y | Y | - | Y | - | 2 | | HP table p. 417–438. |
| XYZALM | Y | - | - | Y | - | 2 | | HP table p. 429–431. |
| Y^X | Y | Y | Y | Y | - | 1 | | HP table p. 423–424. |
| ZERO | Y | Y | - | - | Y | 2 | follows | Fills the named data file with numeric zeros. HP 82160A manual pp. 35. |

### Byte-count notes

- **[R] RCL/STO:** one byte for direct registers 00–15; two bytes for other direct registers, stack registers, or indirect addressing.
- **[G] GTO:** two bytes for numeric labels 00–14 or indirect addressing; three for other local labels; `2+m` for a global Alpha label of m characters.
- **[L] LBL:** one byte for numeric labels 00–14; two for other local labels; `4+m` for a global Alpha label of m characters.
- **[E] XEQ:** two bytes for indirect addressing; three for local labels; `2+m` for global Alpha labels. XEQ of a built-in function stores that function's instruction, not a separate XEQ wrapper.
- **[N] Numbers:** one byte per digit, decimal point, exponent-entry marker, and entered sign marker. Consecutive numeric literals may require a separating null byte; insertion padding is not part of the instruction size.
- **[T] Text:** one byte plus the number of stored characters. Appending includes the append marker among those characters. Physical HP Alpha program lines have a 15-character payload limit; longer text needs multiple lines.
- END uses three bytes. The global-label and END overhead is program memory, distinct from the calculator's seven-byte register allocation granularity.
- A dash in the byte column means no HP instruction exists for that CC41 extension, or the HP operation is nonprogrammable. Numeric-entry key rows refer to their contribution to a stored number, rather than claiming a separate command instruction.

### Sources and reconciliation

1. [CC41 command registry](../src/cc_commands.c), `CmdList`: current command names, aliases, and `PGM`/`NPGM` flags. [Command structure](../src/cc_commands.h) identifies the Programmable field; [execution/parser logic](../src/calc_core.c) checks it when entering programs and executing Alpha commands.
2. [CC41 User Manual](#cc41-user-manual): command behavior, program development, and extended-memory operations.
3. [HP-41CX Owner's Manual, volume 2 transcription](hp41cx-om-vol2-en-transcription.md): printed pp. 196–197 (instruction storage), 398–402 (comparison with HP-41C/CV), 414–438 (Function Tables), and inside back cover (Function Index). Printed page numbers differ from the transcription's PDF page headings. The companion [plain-text transcription](hp41cx-om-vol2-en-transcription.txt) is the same reference, not independent corroboration.

HP availability denotes built-in presence, not support obtained by adding an Extended Functions or Time module to an HP-41C. HP typography is normalized to CC41 spellings where there is a match (for example Σ+ → S+, R↑ → RUP, and ≠ → <>). CC41 `alpha` is TEXT, not the HP ALPHA toggle. `b`/`bst`, `s`/`sst`, and `exit`/`off` are each represented once.

The notes describe differences that affect calculator use, including register limits, precision, printing and keyboard input.

The table lists 299 functions and operations. CC41 supports 269 of these entries.
