# `deleteNodeGivenData1()` - It's a function implementing my first approach for deleting a node in tree given a data stored in node
_(This approach will be pretty useful during node balancing)_

## Complexity

**Worst Case** = O(N)

 _Considering Complete Binary Tree_

 **Average Case** = O(Max(N,M)) (More like O(Max(N-(N-x),M-y),
 						where x is the id of node's parent & y is the level of node.)
  
 **Note** if subtree is heavily deep and one sided then, the time complexity will be very lower than M
 

 _Considering Complete Binary Tree_

 **Best Case** = O(M)

 where, **N**= Total Number of Nodes
        **M**= Total Number of Levels

***

What I am trying to do is, whenever a node is identified as the one to be deleted. I save the address of the pointer pointing to the identified node(i.e. either `root` or `node->left` or `node->right` in `**parent` pointer.
Then, I shift all the node on its left or right subtree (whichever available) up by one level

**Example**:

       In this example we need to remove the root of the tree i.e. this->root node.
       Thus,
       parent = &(this->root) // else we would have done something like parent = &(node->left)
   	                      *parent											 *parent
    					       |												|
    					       1	<= node to be deleted						2
    				    /            \									 /            \
    			       2              3					==>				4              3
    			     /   \         /    \						      /   \         /    \
    			    4     5       6      7					         8     5       6      7
    			   / \   / \    /  \   /  \					          \   / \    /  \   /  \
    			  8   9 10 11  12  13 14  15				           9 10 11  12  13 14  15
  

 The desired result is achieved by carrying out following generic steps
   
    		Assuming we have a left subtree available
   
    		a.> We save the right node of the left node of the identified
    			node in temp variable
   
    			temp = (*parent)->left->right
   
    				*parent
    					|
    					1
    				   /
    				  2							temp =>  5
    				   \			==> 			   /  \
    				    5							  10  11
    				   / \
    				  10 11
   
    		b.> Assign the right subtree of the identified node to the right of the left node of the identified node.
   
    			(*parent)->left->right = (*parent)->right
   
    				*parent								*parent
    					|									|
    					1									1
    				   /								   /
    				  2			   ==> 					  2
    				   \								   \
    				    x								    3
    				   									   / \
    													  6   7
   
    		c.> Now both (*parent)->left->right and (*parent)->right are pointing to
    			same subtree. While the old right subtree of node '2' i.e. (*parent)->left->right is saved in temp
   
    						  *parent
    							 |
    					    2----1
    					  /  \  /
    					 4    3
    					/ \  / \
    				   8  9 6   7
   
    		d.> Now delete the identified node & update the pointer(*parent)
    			pointing to identified node with the replaced node.
    
    			'node' pointer save the node decided to becaome new parent, in our case (*parent)->left i.e. node '2'.
    			To preserve the structural id as much as possible, identified node id is passed to new parent
    			i.e. node->id = (*parent)->id;
   
    			node = (*parent)->left; //where node is the pointer pointing to identified node as well
    			node->id = (*parent)->id;
    			delete *parent;
    			(*parent)=node;
   
    					*parent									temp
    						|									  |
    					    2									  5
    					  /  \  				&				 / \
    					 4    3									10 11
    					/ \  / \
    				   8  9 6   7
   
    		e.> We have a tree with identified node deleted. Now all we have to do is,
    			iterate on the left path and adjust the right subtree.
    			('node' pointer will be used to hold current node while traversing the tree.)
    
    			We do so by saving current right subtree of node->left i.e. node '4' in a temporary variable.
    			Since `temp` is already holding right subtree of node '2'. 
    			Thus, we save right subtree of node->left i.e. node '4' in 'temp1' variable
    			(temp1=node->left->right;)
    
    			Now replace the right subtree of node->left i.e node '4' with old right subtree of node '2'.
    			Which is saved in 'temp' variable. (node->left->right = temp);
    
    			'temp' variable have served its purpose of holding old right subtree of node '2'.
    			Now move the old right subtree of node '4' which is being hold by 'temp1` varible to 'temp' variable.
    			(temp=temp1;)
    
    			Since, an ancestor was deleted in this tree. Update the 'id' of node->left i.e node '4'.
    			(node->left->id = 2 *(node->id)
    
    			Now move down the left subtree (node = node->left) and repeate the above procedure
    			until there is no more old right subtree i.e. temp!= nullptr.
    			 			 			 			
    			while(temp != nullptr && node->left != nullptr)
    			{
    				temp1 = node->left->right;
    				node->left->right = temp;
    				temp = temp1;
    				node->left->id = 2 * (node->id);
    				node = node->left;
    			}
   
   							 *parent
   								|
   								2
   						 /            \
   						4              3
   				      /   \         /    \
   			         8     5       6      7
    			      \   / \    /  \   /  \
   			           9 10 11  12  13 14  15
    		
    		Since, we are repeating until there no more old right subtree to adjust 
    		that means, if there are nodes in left subtree with no right node
    		then, we won't be able to update id of those nodes. 
   
    		f.> Covering a corner case when temp != nullptr but node->left == nullptr
    					    *parent											 *parent
    					       |												|
    					       1	<= node to be deleted						2
    				    /            \									 /            \
    			       2              3					==>				4              3
    			     /   \         /    \						      /   \         /    \
    			    4     5       6      7					         9     5       6      7
    			     \   / \    /  \   /  \					              / \    /  \   /  \
    			      9 10 11  12  13 14  15					         10 11  12  13 14  15
   
    			if(temp != nullptr && node->left == nullptr)
    			{
    				node->left = temp;
    				node->left->id = 2 * (node->id);
    			}
   