# An Example of Parsing
TuLiPA allows you to view your parse results including the derivation tree and derived tree, the elementary trees used in each derivation, the derivation steps and - for some of those elements - the corresponding semantic representations.
You can try this example yourself by running the script `run/test_pizza.sh`.
The default parsing mode is *CYKTAG*, which is a bottom-up parser for Tree Adjoining Grammars. You may also consider *TAG2RCG*, which converts the input grammar to a range concatenation grammar that is used for parsing. For details on the parsing modes and other options of the parser, run `java -jar TuLiPA-frames.jar -h`. You can also add additional command line options used for parsing in the *Additional options* text field.

![Start page of the parser](pic/TuLiPA_start.png)

## Output mode
You can output your parse results in 3 different ways. To save the output in a `.xml` file, specify a destination file in the *Output file* text field. If no file is specified but one of the XML output modes is selected, the XML code will be dumped to stdout.
1. **XML output in TuLiPA 2 format** The xml mode provided by the previous version of TuLiPA.
2. **XML output in XMG grammar format** saves your XML file in a format that is used by the XMG viewer and by the [XMG-WebGUI](http://xmg.phil.hhu.de/index.php/upload/upload_viewer). 
3. **Graphical output** selected by default.

### The Graphical Output

![Example parse result for 'John eats pizza'](pic/TuLiPA_parse.png)

In our example, the one and only parse result provided by our grammar is selected in the *parses* section on the top left. The tree viewer currently shows the derived tree because *Derived tree* is selected at the top. You can also view the derivation tree for each parse by selecting the parse on the left and clicking *derivation tree*.
At the bottom, the semantic representation is displayed. The semantic frame iis linked to the syntax by interface variables, read [our paper](http://www.lrec-conf.org/proceedings/lrec2018/summaries/567.html) for details. 

You can also view all elementary trees used in the derivation by selecting them in the *elementary trees* section on the left. 

If you selected the options *Show derivation steps in GUI*, you can view the derivation steps by clicking them on the bottom left, and incomplete derivations are shown as well. You can also select this option with the '-w' command line option.

Note that the display of the semantic representation for elementary trees and derivation steps is still under construction.
