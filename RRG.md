# RRG and TuLiPA

TuLiPA can be used to parse Role and Reference Grammar (RRG, Van Valin 2005). TuLiPA for RRG implements the formalization of RRG described by Kallmeyer and Osswald (2017). 
The involved tree composition operations are *substitution* (as in TAG), *wrapping substitution*, and *sister adjunction*.

The example demonstrates a simple derivation, where the argument trees for *Asterix* and *fondue* are substituted and the modifier *sometimes* is added via sister adjunction.

![](pic/RRG-example-sisadj-subst.png)

## Creating RRG resources

RRG resources can be described either with XMG or in a bracketed, tab-separated format. 
Describing syntactic trees in XMG is explained briefly [here](https://github.com/spetitjean/TuLiPA-frames/wiki/Creation-Of-Resources#creating-a-grammar) and in more detail [here](https://github.com/spetitjean/XMG-2/wiki/3:-Dimensions#syn-a-tree-description-language).
An example for the bracketed format can be found [here](https://github.com/spetitjean/TuLiPA-frames/blob/master/resources/test_rrg/smash.tsv).

Describing elementary trees for RRG requires a fixed set of node types. 
These are described by node properties in XMG and by a set of symbols in bracketed trees.

Substitution nodes are leaf nodes that are not lexical nodes. They are the nodes at which subtrees are added via substitution.
The splitting point for elementary trees used for wrapping substitution is indicated by a dominance edge (*d-edge*). The daughter node of that edge is called the *d-daughter*. Either the d-edge is drawn as a dashed line, or the ddaughter is marked by a subscript *d*.
Auxiliary trees are all elementary trees that are added to the derivation via sister adjunction. Their root nodes are marked by a \*. 
All other trees are initial trees.
The following table shows the node types used to describe RRG resources.

|                          | XMG              | bracketed                                          |
|--------------------------|------------------|----------------------------------------------------|
| lexical nodes            | (mark=flex)      | lexItem\t(... <>...)                               |
| substitution nodes       | (mark=subst)     | *whitespace:* dropped\t(CL (CO (NP ) (NUC ...)))   |
| d-daughters              | (mark=ddaughter) | *_d:* smashed(CL ...(CL_d (CO (RP )(NUC (V <>))))) |
| root nodes of aux. trees | (mark=star)      | to\t(CORE* (CLM <>))                               |
| standard nodes           |                  | John\t(NP <>)                                      |

To describe all RRG node types in XMG, the following header needs to be added to the metagrammar file:

```
type MARK = {flex,subst,star,ddaughter}
property mark : MARK
```

Node types are declared together with the node category. 
The modifier elementary tree from the resource toy grammar `test-sisadj.mg` serves as an example. A commented version of this grammar can be found [here](https://github.com/spetitjean/TuLiPA-frames/blob/master/resources/test_rrg/test_sisadj.mg).  
```
class advmod_1
declare ?Co ?Adv ?Anch
{ <syn>{
  node ?Co (mark=star)[cat=CO];
  node ?Adv [cat=ADV];
  node ?Anch (mark=flex)[cat=quickly];
  ?Co -> ?Adv; ?Adv -> ?Anch
  }
}
```
![](./pic/RRG-example-quickly.png)

## Lexical elements 
For resources in the bracketed format, the number of lexical elements per tree is restricted to 1.
However, RRG trees created using XMG can contain any number of lexical elements, and the separation of syntax and lexicon is possible.
Lexical elements are either parts of the elementary trees, or the lemmas and morphological information are stored separately. Lemmas and inflected forms (morphological entries) are loaded via the command line with the `-l` and `-m` options, and with the Lemma and Morphological entries fields in the graphical interface. This procedure is described [here](https://github.com/spetitjean/TuLiPA-frames/wiki/Creation-Of-Resources#the-lexicon). 


### Feature structures


Syntactic information and the RRG-specific *operator projection* and *peripheral elements* are organized via feature structures on nodes and edges. 
For a detailed discussion, see Kallmeyer and Osswald (2017). 

The left and right feature structures of an edge are defined through features *l* and *r* on the daughter of that edge.

The description of feature structures in XMG is explained [here](https://github.com/spetitjean/XMG-2/wiki/3:-Dimensions#syn-a-tree-description-language).

In the bracketed resources, feature structures can also be added. The feature structure is defined immediately after the corresponding node label. 
Here is an example for bracketed descriptions of tree and feature structures and the resulting tree.
```
the(NP*[DEF=+] (DEF-OP[OP=NP,l=[DEF=+,OPS=[NP=+]],r=[DEF=-,OPS=[NP=-]]] <>))
```


![](./pic/RRG-fs.png)

## Input and Output

To perform RRG parsing with TuLiPA, please use the command line option `-rrg` or chose the RRG parser in the GUI.

For RRG parsing with TuLiPA, the **parse results are displayed** in a web browser by default. TuLiPA starts a local server on port 1612 and you can view the parsing results by going to `http://localhost:1612/` in your web browser. The display is tested on Mozilla Firefox and Chromium. To change the port, use the `-port` option. If you do not want to view the parse results graphically, please use the `-no-gui` command line option.

The standard **input format** is xml. If you choose the bracketed format, please use the command line option `-rrgbrin`. 
The console output is always printed. 
To create an xml file in the XMG format with all resulting parses, please use the command line option `-xg -o <outfile.xml>`. 

To convert a bracketed grammar in .tsv format to a grammar in the XMG/XML-format, use the option `-brack2XML`. Some other options have to be used, so the command will look like this:
```
java -jar TuLiPA-frames.jar -rrg -rrgbrin -s "bla bla" -brack2XML -g <infile.tsv> -xg -o <outfile.xml>
```



You can also use the batch processing option `-b <filewithsentences>` to parse more than one sentence at once.
Please note that you still have to specify the sentence option with an arbitrary value `-s "randomtext"`.

### Usage examples

The order of the command line options is irrelevant. 

Grammar compiled with XMG, one sentence, graphical output on default port and no xml output.
```
java -jar TuLiPA-frames.jar -g resources/test_rrg/test_sisadj.xml -v -rrg -s "Mary quickly entered theRoom"
```

Grammar compiled with XMG, one sentence, graphical output on non-default port and no xml output.
```
java -jar TuLiPA-frames.jar -g resources/test_rrg/test_sisadj.xml -v -rrg -s "Mary quickly entered theRoom" -port 2345
```

Grammar in bracketed format, one sentence, no graphical output, xml output to out.xml. If the part `xg -o out.xml` is left out, the xml is printed to the console.

```
java -jar TuLiPA-frames.jar -rrg -rrgbrin -g resources/test_rrg/smash.tsv -s "What does John think Bill smashed" -xg -o out.xml -no-gui
```

Grammar in bracketed format, parsing a list of sentences stored in `sentences-without-punct.txt`. The output format is still being developed.

```
java -jar TuLiPA-frames.jar -rrg -rrgbrin -g bracketedgrammar.tsv -s "blabla" -b sentences-without-punct.txt
```
## References

- David Arps (2018). Parsing Role and Reference Grammar. Bachelor thesis at Heinrich-Heine-Universität Düsseldorf.
- Laura Kallmeyer and Rainer Osswald (2017): Combining Predicate-Argument Structure and Operator Projection: Clause Structure in Role and Reference Grammar. Proceedings of the 13th International Workshop on Tree Adjoining Grammars and Related Formalisms, Umeå, Sweden. Pages 61-70.
- Robert D. Van Valin, Jr. (2005): Exploring the Syntax-Semantics Interface. Cambridge University Press.
