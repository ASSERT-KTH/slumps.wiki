**papers related to superoptimization and randomization of WASM**

----------------

Moving GDocs notes on related works:

- 2018

  - [A Synthesizing Superoptimizer](https://arxiv.org/pdf/1711.04422.pdf)
  - [Wasabi](http://software-lab.org/publications/Wasabi_arXiv_1808.10652.pdf): A Framework for Dynamically Analyzing WebAssembly First tool for dynamic analysis of webassembly modules, implemented in RUST. Calling callbacks to JS context decrease performance. They show a decrement between  49x and 163x from the original execution time values. [Tool](https://github.com/danleh/wasabi)
- 2017

  - [Learning to super-optimize programs](https://arxiv.org/pdf/1611.01787.pdf)
- 2016 
  - [GREENTHUMB](http://pl.eecs.berkeley.edu/projects/greenthumb/papers/greenthumb-cc16.pdf): Superoptimizer Construction Framework
- 2013
  - [STOKE](http://stoke.stanford.edu/)

...
- 1987
  - [Superoptimizer](https://dl.acm.org/citation.cfm?id=36194): a look at the smallest program (Seed)

----------------

Make jit-spray great again
https://www.usenix.org/system/files/conference/woot18/woot18-paper-gawlik.pdf

"As the source code is shared between ASM.JS and WebAssembly, this defense scheme (also known as allocation randomization) is also used for WebAssembly code allocations in Mozilla Firefox"

----------------

[SOIL](https://soil-initiative.org/)  Single Open Intermediate Language project