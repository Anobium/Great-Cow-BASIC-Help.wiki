<div class="section">

<div class="titlepage">

<div>

<div>

### <span id="other_directives"></span>Other directives

</div>

</div>

</div>

The built-in `#defines` are used to support the `#IFDEF` command set are
as follows. The table also shows which `#defines` are supported as
string in HSerPrint, SerPrint and other string related commands.

<div class="informaltable">

<table data-border="1">
<thead>
<tr class="header">
<th style="text-align: left;"><span class="strong"><strong>Directive</strong></span></th>
<th style="text-align: left;"><span class="strong"><strong>Description</strong></span></th>
<th style="text-align: left;"><span class="strong"><strong>Output Usage</strong></span></th>
<th style="text-align: left;"><span class="strong"><strong>Returns</strong></span></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">ChipADC</code></p></td>
<td style="text-align: left;"><p>String</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The number of A/D inputs on the current chip</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">ChipEEprom</code></p></td>
<td style="text-align: left;"><p>Number</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The number of Bytes in EEPROM memmory</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">ChipIO</code></p></td>
<td style="text-align: left;"><p>String</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The number of general purpose IO pins</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">ChipMHz</code></p></td>
<td style="text-align: left;"><p>String</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The microcontroller clock speed</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">ChipName</code></p></td>
<td style="text-align: left;"><p>Number</p></td>
<td style="text-align: left;"><p>#IFDEF Only</p></td>
<td style="text-align: left;"><p>The microcontroller type</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">ChipNameStr</code></p></td>
<td style="text-align: left;"><p>String</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The microcontroller name</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">ChipPins</code></p></td>
<td style="text-align: left;"><p>Number</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The number of microcontroller pins.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">ChipReserveHighProg</code></p></td>
<td style="text-align: left;"><p>Number</p></td>
<td style="text-align: left;"><p>#Scripts, #IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The value of the words reserved</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>ChipProgrammerNameStr</p></td>
<td style="text-align: left;"><p>String</p></td>
<td style="text-align: left;"><p>Name of the chip type to be used by a programmer</p></td>
<td style="text-align: left;"><p>The psuedo microcontroller type</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">ChipRam</code></p></td>
<td style="text-align: left;"><p>Number</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The RAM size</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">ChipFamily</code></p></td>
<td style="text-align: left;"><p>Number</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>See the table below</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">ChipWords</code></p></td>
<td style="text-align: left;"><p>Number</p></td>
<td style="text-align: left;"><p>#IFDEF &amp; Output commands</p></td>
<td style="text-align: left;"><p>The number of WORDS in Flash memmory</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">Var()</code></p></td>
<td style="text-align: left;"><p>Function</p></td>
<td style="text-align: left;"><p>Not applicable</p></td>
<td style="text-align: left;"><p>True if a register is declared (or false if not declared) in the currently specficied microcontroller’s .dat file.</p>
<p>Var(register_name)</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">NoVar()</code></p></td>
<td style="text-align: left;"><p>Function</p></td>
<td style="text-align: left;"><p>Not applicable</p></td>
<td style="text-align: left;"><p>True if a register is NOT declared (or false if declared) in the currently specficied microcontroller’s .dat file.</p>
<p>NoVar(register_name)</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">Bit()</code></p></td>
<td style="text-align: left;"><p>Function</p></td>
<td style="text-align: left;"><p>Not applicable</p></td>
<td style="text-align: left;"><p>True if a bit is declared (or false if not declared) in the currently specficied microcontroller’s .dat file.</p>
<p>Bit(bit_name)</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">NoBit()</code></p></td>
<td style="text-align: left;"><p>Function</p></td>
<td style="text-align: left;"><p>Not applicable</p></td>
<td style="text-align: left;"><p>True if a bit is NOT declared (or false if declared) in the currently specficied microcontroller’s .dat file.</p>
<p>NoBit(bit_name)</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code class="literal">Allof()</code></p></td>
<td style="text-align: left;"><p>Function</p></td>
<td style="text-align: left;"><p>Not applicable</p></td>
<td style="text-align: left;"><p>True if all defines are declared:</p>
<p><code class="literal">AllOf(define1, define2, …)</code></p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code class="literal">OneOf()</code></p></td>
<td style="text-align: left;"><p>Function</p></td>
<td style="text-align: left;"><p>Not applicable</p></td>
<td style="text-align: left;"><p>True if one of the defines is declared:</p>
<p><code class="literal">OneOf(define1, define2, …)</code></p></td>
</tr>
</tbody>
</table>

</div>

  
  
The table below shows two special directives that support the mapping
for one variable or bit to anoher variable or bit. This is useful when
creating portable code or libraries to ensure Great Cow BASIC  
  
  
  

<div class="informaltable">

<table data-border="1" width="100%">
<thead>
<tr class="header">
<th style="text-align: left;"><span class="strong"><strong>Directive</strong></span></th>
<th style="text-align: left;"><span class="strong"><strong>Explanation</strong></span></th>
<th style="text-align: left;"><span class="strong"><strong>Usage</strong></span></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>#samebit</p></td>
<td style="text-align: left;"><p>The compiler checks each item in the list to see which ones are implemented on the current microcontroller.<br />
If any of the bits do not exist, the compiler will create a constant mapping to the name of the first parameter in the list of parameters that does exist. + If none of the bits exist the no constant is created.</p></td>
<td style="text-align: left;"><p>  #samebit PLLEN, SPLLEN, SPLLMULT<br />
    Set SPLLEN On<br />
</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>#samevar</p></td>
<td style="text-align: left;"><p>The compiler checks each item in the list to see which ones are implemented on the current microcontroller.<br />
If any of the variables do not exist, the compiler will create a constant mapping to the name of the first parameter in the list of parameters that does exist. + If none of the variables exist the no constant is created.</p></td>
<td style="text-align: left;"><p>  #samevar CMCON, CMCON0, CMCONbob<br />
  #ifdef Var(CMCONbob)<br />
      CMCONbob = 7<br />
  #endif<br />
<br />
  Compiles to:<br />
  ;CMCONbob = 7<br />
  movlw 7<br />
  movwf CMCON,ACCESS<br />
<br />
</p></td>
</tr>
</tbody>
</table>

</div>

  
  

This table shows the ChipFamily constants mapped to the microcontroller
architecture.

<div class="informaltable">

| <span class="strong">**ChipFamily Value**</span> | <span class="strong">**Microcontroller Characteristics**</span>                                                                                                            |
|:-------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 100                                              | AVR core version V0E class microcontrollers                                                                                                                                |
| 110                                              | AVR core version V1E class microcontrollers                                                                                                                                |
| 120                                              | AVR core version V2E class microcontrollers                                                                                                                                |
| 121                                              | AVR core version AVR8L, also called AVRrc, reduced core class microcontrollers. ATTiny4-5-9-10 and ATTiny102-104 with only 16 GPR’s from r16-r31 and only 54 instructions. |
| 130                                              | AVR core version V3E class microcontrollers but essentially the mega32u6 only                                                                                              |
| 12                                               | Baseline devices. 12 Bit instruction set                                                                                                                                   |
| 15                                               | Mid-range core devices. 14 Bit instruction set with enhanced instruction set class                                                                                         |
| 15 plus familyVariant=1                          | Mid-range core devices. 14 Bit instruction set with enhanced instruction set and with large memory capability class                                                        |
| 16                                               | High end core devices. 16 Bit instruction set, memory addressing architecture and an extended instruction set.                                                             |

</div>

  
  

</div>
