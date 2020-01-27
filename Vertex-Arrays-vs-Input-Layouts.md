# Brief
I've seen a lot of people claim online that OpenGL's vertex arrays don't have an equivalent in DirectX, and more specifically, input layouts are an entirely different concept in DirectX. After spending a lot of time working with them, and abstracting them into a higher level API, I have come to the conclusion that that is completely inaccurate.

# Vertex Arrays
In OpenGL you use a Vertex Array Object to store a mapping of all of your buffers. After creating the initial object you have to set each attribute. This is done by binding the buffer, and then calling `glVertexAttribPointer` for each interlaced data type you have within that buffer. This function requires a few things:
1. The attribute index.
2. The number of components within its type.
3. The basic type of data in the buffer.
4. Whether or not the data is normalized.
5. The stride (the distance between one element and the next).
6. The offset (the distance from the start of the buffer to the first element of this type).

Along with that function you can also use `glVertexAttribDivisor` to specify whether the element is per vertex or per instance.

To render something you:
1. Bind the vertex array.
2. Enable each of its attributes with `glEnableVertexAttribArray`.
3. Bind the index buffer if you are using one.
4. Call a draw function

# Input Layouts
In DirectX you use an input layout to store a mapping of all of your buffers. You first describe each element with a `D3D10_INPUT_ELEMENT_DESC`. This structure requires a few things:
1. The name of the semantic (what the data is used for).
2. The semantic index (some semantics can only be used once).
3. The data type in the buffer (this is describes both the underlying type as well as how many elements there are.
4. The index of which buffer the data will be in.
5. The stride (the distance between one element and the next).
6. Whether the element is per vertex or per instance.
7. Some thing for instances.

From there you can create the actual input layout object. Along with that you also need an array of buffers, as well as an array describing the stride between each set of elements in the buffer, and an array storing the offset distance from the start of the buffer to the first element.

To render something you:
1. Bind the input layout.
2. Bind the arrays of buffers, strides, and offsets.
3. Bind the index buffer if you are using one.
4. Call a draw function

# Vertex Arrays vs Input Layouts
From those descriptions it is pretty easy to see how they are essentially the same thing. They both need to know strides and offsets. They both need to know the data type, OpenGL uses a matrix style selction (`GLFloat` x 3 components), whereas DirectX explicitly declares each type (`R32G32B32_FLOAT`). They both have to know which buffer those elements belong to. They both have to bind those buffers before they can be used, OpenGL just does it behind the scenes. They both require handling index buffers on your own.

So while the interface is drastically different, they both achieve the same underlying functionality. As such, I feel it is safe to say, that OpenGL's Vertex Arrays and DirectX's Input Layouts are the same exact thing; and thus they don't have their own distinct classes within this library.