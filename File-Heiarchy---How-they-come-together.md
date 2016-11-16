There are three different JSON files that are important to the Chisel Resource-Loading system.

#The Model - .JSON

The normal model`.json` file is referenced by the Blockstate `.json` file. To begin using the Chisel Resource Loading process, insert an extra bracket compound within the main model`.json` beginning with `ctm:{}`.

#The Texture Face - .CF - "Chisel Face"

The model will reference texture faces instead of directly referencing the textures themselves. The texture face file will instead reference an array of texture metadata. The array of textures is ordered with the first texture referenced at the bottom of the rendered stack, and last texture referenced at the top of the rendered stack.

#The Texture Data - .CTX - "Chisel Texture"

The texture face will reference a file that has the final set of extra data for the texture in the texture face stack. Here you can control the texture type, the render pass, and potentially and extra data a texture type may require. This is separate from the .mcmeta file, but it does not replace the functionality of the mcmeta file. They are still capable of existing side-by-side.