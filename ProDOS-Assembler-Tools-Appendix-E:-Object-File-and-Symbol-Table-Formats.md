*The Merlin REL file format is clearly based on this so I'm including it here*


# Object File Format

The Assembler generates two kinds of ProDOS object files: binary
memory-image (BIN) files and RELocatable binary code (REL) files.
Unless you use the REL Assembly directive at the start of your
assembly-language source file, the Assembler produces a BIN file using
the standard ProDOS binary format.  The INTERP directive can change the
BIN output file type to SYS for creating a ProDOS interpreter file.

You can use the BLOAD command to load Binary files produced by the
Assembler, or, if your program is properly coded, you can BRUN your
program from the normal BASIC/ProdDOS environment (not not from within
the Editor Assembler system).  To be executable by the BRUN command,
your program must being with executable code, not data, at the lowest
address for which object code is generated.

The RELocatable binary file type is recognized by ProDOS but not
explicitly supported by any ProDOS commands.  Table E-1 defines the
format of this file type.  The symbol => may be read as "indicates" in
this context.

## Table E-1. Relocatable File Format

|Block|Byte (Hex)|Contents of byte|
|-----|----------|----------------|
|0    | 0        | Length of code image, low byte |
|     | 1        | Length of code image, high byte |
| 0 to N | 2 to cl + 1 | Binary code image, of length in bytes 0 and 1 above |
|     | 2 to cl+2 | Begin relocation dictionary (Table E-2),  which consists of 4 N-byte entries. N is variable. Each four bytes repeat the structure shown in Table E-2. |


## Table E-2. Relocatable File Relocation Dictionary Format


| Byte | Contents of Byte |
|------|------------------|
| 1    | RLD-flags byte containing 4 flag bits as follows: |
|      | $80 bit Size of relocatable field |
|      | SET => 2 byte, Clear => 1 byte |
|      | $40 bit Upper/Lower 8 of a 16 bit value |
|      | SET => high 8, Clear => low 8 |
|      | $20 bit Norma/reversed 2 byte field |
|      | SET => hi-low, Clear => low-hi |
|      | (the DDB directive causes Set) |
|      | $10 bit Field is EXTRN 16-bit reference |
|      | SET => EXTRN, Clear => not EXRTN |
|      | $01 bit "NOT END OF RLD" flag bit always on for RLD entry Clear marks end of RLD |
| 2    | Field offset in code, low byte. |
| 3    | Field offset in code, high byte. |
| 4    | Low 8 buts of 16-bit value for an 8-bit field containing upper 8 bits, zero if $40 bit clear in RLD byte one.  Or, if the $10 bit is set, then this is the ESD symbol number. |
| N*4+1 | Binary 00 marks end of RLD. |
| N*4+2 | Beginning of optional external symbol directory (ESD). This area will only contain bytes if an EXRTN and/or ENTRY directive occurs in the the program. |
| 1 to sl | The EXTRN/ENTRY symbolic namf of length sl bytes. All bytes have their $80 but set except the last one. |
| sl+1    | Symbol type flag byte defines which type of symbol EXTRN/ENTRY. |
|         | $10 bit Set => EXRTN symbol type |
|         | $08 bit Set => ENTRY symbol type. |
| sl+2    | EXTRN/ENTRY symbol number referred to by an RLD entry wit the EXT but set on. |
| sl+3    | High byte of offset for ENTRY type symbol (low is in sl+2).|
| End mark | Binary xero byte marks end of the ESD entries, of which there may be zero. |

## Symbol Table Formats

This section describes the symbol table generated during pass one of the
assembly, and the table format as it remains after the symbol table has
been modified by the symbol-table sort and print routine (pass three).
The symbol table will be in its modified form, and the RLD may be
clobbered if the symbol table sort and dump is allowed to execute and it
overwrites the RLD with its sort index table.

The symbol table is a variable-length entry-format table with flag bits
to signal the end of the variable-length-name character string.

When the Symbol Sort and Dump routine executes, it modifies the symbol
table format to speed up the scanning of the table for its second phase.
The last character of each symbol has its high-order bit set on and the
Flagbyte is changed.  If the flagbyte has its $80 bit set its value is
changed by ORing it with $7E to set all bits on but the $01 bit, which
is retained; and the $80 bit is set off to mark the end of the Symbolic
name.  This if pass three is run, all Flagbytes will have their $80 bits
reset, and undefined symbols will have Flagbytes of $7E or $7f.

The basic format is

    (Symbolicname)(flagbyte)(Low value)(High value)

### Symbolicname

Consists of 1 to n characters, each with its $80 but set, except that
the last character's $80 but is reset.

### Flagbyte

Contains the bits that define the characteristics of the symbol and its
value and how it can be used to generate instructions, as described
below:

#### $80 bit (Undefined Symbol bit)

This flag means that the symbol was referenced but not defined.  This
flag is reset when a symbol is defined, and if it remains set at the end
of pass one, the symbol is undefined and will cause the NO SUCH LABEL
error during pass two.  Symbols with this bit set are printed by pass
three with an "*" next to the "address" (which is meaningless: it is
simply the value of the program counter at the first reference).

#### $40 bit (Unreferenced-Symbol bit)

The symbol was defined but never used as the operand of any instruction
in the program.  This bit causes a ? to be printed next to the address
value for an unreferenced symbol in the dump.

#### $20 bit (Relative-Symbol bit)

The symbol's value is a relative symbol rather than an absolute address.
Relative means relative to the beginning of the module.  It is used
internally by the assembler when generating the Relocatable type of
output file to cause an RLD entry to be created for any references to
the symbol.

#### $10 bit (EXTeRNal-Symbol bit)

The symbol was defined as an external symbol via the EXTRN directive.
This cause the symbol to be put into the ESD and prevents the symbol
from being considered undefined, even though no value is assigned to the
symbl.  Using such as symbol causes an RLD entry to be marked as EXT and
causes the external symbol number to be put in the RLD entry in place of
the relative offset.  EXTeRNal symbols can represent only undefined
16-biy values (not 8-bit or zero page values).

#### $08 bit (ENTRY-Symbol bit)

The symbol is an entry point in the module that can be referred to by
an EXRTN in another module.  This cause the symbol to be included in
the ESD for resolution by a linkage editor (no linkage editor has yet
been implemented).

#### $04 bit (MACRO bit)

This symbol is a macro name.  The value is the mark position in the
transient macro file of the beginning of the macro body's text.  This is
not yet implemented.

#### $02 bit (NO-Such-Label Error bit)

The symbol has caused on or more NO SUCH LABEL errors.  This is used to
prevent a duplication of a single error in the error summery table
during pass two.

#### $01 bit (Forward-Referenced bit)

A formward reference forced the symbol to be considered a 16-bit value.
Zero page labels print in the symbol dump with blanks for the first two
bytes.  They print with two zeros when this bit is set.  If the
definition is moved forward so that the symbol is defined before it is
referred to, reassembling the program will generate shorter, zero page
instructions.


***


References: [EDASM ProDOS Assembler Tools Manual](https://mirrors.apple2.org.za/ftp.apple.asimov.net/documentation/programming/6502assembly/EDASM-ProDOS%20Assembler%20Tools_Manual.pdf)