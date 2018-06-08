
# Creation of resources
All resources can be created using XMG-2. More detailed information on how to create resources in different XMG-dimensions can be found [here](http://dokufarm.phil.hhu.de/xmg/#dimensions).
You can create resources by installing XMG-2 on your local device, or compile resources [online](http://xmg.phil.hhu.de/index.php/upload/workbench).

## Creating a Grammar
Syntactic trees make up the 'Grammar' file in TuLiPA. They are created using the `syn` dimension in XMG-2, which is compiled in the `synsem` or `synframe` compilers. Providing a grammar to TuLiPA is obligatory, and is achieved via the `-g` command line option or in the graphical interface.

## Creating Frames
Semantic information is optional and can be provided in two ways.
1. Inside a XMG class that describes a tree in the grammar in the `syn` dimension, you add a frame in the 'frame' dimension. When doing so, use the `synframe` compiler to compile the metagrammar. Here is an example:

```
class propernoun
declare ?NP ?N ?X0 ?X1
{
  <syn>{
    node ?NP [cat=np, i=?X0];
    node ?N (mark=anchor) [cat=n, i=?X1];
    ?NP -> ?N
  };
    <frame>{?X0[person,
	name: ?X1]}
}
```

2. You create a separate file, a 'Frame Grammar' that contains frame descriptions in the 'frame' dimension, and compile it with the `synframe` compiler.
Here is an example:
```class FramePizza
declare ?X0
{
  <frame>{
    ?X0[pizza]
  };
  <iface>{
    [i=?X0]
  }
}
```

The frame is referred to by the variable `?X0`. The description of the types, here `pizza` is provided in the type hierarchy. The linking of a semantic description to a syntactic tree takes places via the interface dimension `iface` and the lemmas. Both are described below.

## Creation of the type hierarchy

The type hierarchy is described in the same file as the frames. Its creation is documented [here](http://dokufarm.phil.hhu.de/xmg/#framedescribing_semantics_using_typed_feature_structures).

## The Lexicon 1: Lemmas

The lemma entries are described in the `lemma` dimension, and compiled using the `lex` converter. This is what a lemma entry might look like: 
```
class LemmaEat
{
  <lemma> {
    entry <- "eat";
    sem   <- FrameEat; 
    cat   <- v;
    fam   <- n0Vn1
   }
}
```

The name of the entry is represented as a string, all others are represented as types. `sem <- FrameEat` states that the lemma is linked to frames of the class 'FrameEat'. The syntactic category of the lemma is 'v' and the tree family the lemma can anchor to is 'n0Vn1'. Thus, the parser will try to anchor this lemma to anchor nodes with category v in trees of the family 'n0Vn1'. The XMG file containing this lemma entry must also provide the following information in its header:
```
type CAT = {v}
type FAM = {n0Vn1}
type SEM = {FrameEat}

feature entry: string
feature cat  : CAT
feature fam  : FAM
```
## The Lexicon 2: Inflected forms

The morphological entries are described in the `morpho` dimension and compiled in the `mph` compiler. 
A typical morphological entry looks like this:
```
type CAT = {v, n, p, adj}
feature morph: string
feature lemma: string
feature cat  : CAT

class MorphEats
{
  <morpho> {
    morph <- "eats";
    lemma <- "eat";
    cat   <- v;
    mode <- ind;
    pers <- 3;
    num <- sg
   }
}
```
The entry describes several features: The surface form 'eats' maps to the lemma 'eat', and is an indicative verb  in 3rd person singular. The inflected form and lemma are string values, the value for 'cat' is specified in a type.
