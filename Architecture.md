My code base is divided into four main modules: HTML AST builder, Render Tree builder (which also includes the main abstractions used when creating HTML tags), Render Result, which allows, for example, rendering to be separated into a separate goroutine without stopping the executable. Ready-made HTML tags and their parser could also be included here, as they are also part of the code base, but since they are presented as examples in my example, doing so would be redundant.

## HTML AST builder 

The first thing I did was write my own HTML parser in AST. Some might argue that it would have been enough to use ready-made implementations, but I needed maximum control and understanding of the code, and it's always easier and faster to navigate your own code.

## Render Tree builder

When creating logic and abstractions for parsing and building a tree for rendering, I used a basic algorithm that is widely used in similar projects: having ready-made data (in the form of tokens or, in my case, an HTML tree), we go through it and find custom tags, while packing the rest into so-called host nodes. In order to make it easy to extend, I used the NodeParse abstraction and map[string]NodeParse as a way to quickly find bindings for a tag.
With this action, we wrap the HTML tree with our logic, which essentially allows us to create our own DSL.

## Render Result

At the very beginning, I simply returned an array of HTML nodes. It was clunky, but it worked. This is sufficient if we want to write simple loop logic and functionality that does not require deferred actions, for example. You can also write some logic for building the tree itself into this result and not write it every time in the code. 