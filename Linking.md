An important feature is linking, because some programs need to be able to reuse existing code from other programs. In fact, linking support comprises the entirety of Phase 2. Implementing it is nontrivial, however, because it requires being able to merge multiple programs without breaking any code containing references to offsets (such as jumps). This page aims to detail thoughts and possible approaches.

## `#includes`
A program includes a library by including that library's path in its `#includes` section. For example, if the main program is in `main.wasm` and depends on libraries in `math.wlib` and `memory.wlib`, the main program might look like this:

	...
	
	#includes
	"math.wlib"
	"memory.wlib"
	
	...