# `deleteNodeGivenData1()` - It's a function implementing my first approach for deleting a node in tree given a data stored in node
_(This approach will be pretty useful during node balancing)_

What I am trying to do is, when a node is identified as the one to be deleted,

1. I save the address of the pointer pointing to the identified node(i.e. either `root` or `node->left` or `node->right` in `**parent` pointer.
Then, I shift all the node on its left or right subtree (whichever available) up by one level

**Example**:

       In this we need to remove this->root node
       parent = &(this->root) // else we would have done something like parent=&(node->left)
   	                      *parent											 *parent
    					       |												|
    					       1	<= node to be deleted						2
    				    /            \									 /            \
    			       2              3					==>				4              3
    			     /   \         /    \						      /   \         /    \
    			    4     5       6      7					         8     5       6      7
    			   / \   / \    /  \   /  \					          \   / \    /  \   /  \
    			  8   9 10 11  12  13 14  15				           9 10 11  12  13 14  15
  