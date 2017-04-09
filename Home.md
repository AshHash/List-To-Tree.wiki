Welcome to the List-To-Tree wiki!

I have defined a polymorphic _Tree_ data type with the help of three _constructors_, which are Nil, Leaf and Node data constructors. These constructor help me in defining a tree with following structure
    
        +
       / \
      1   +
         / \
        2   3

as follows:

           Node
          /    \
    (Leaf 1)   Node
              /    \
         (Leaf 2)(Leaf 3)

