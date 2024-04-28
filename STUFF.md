```
""" Node is defined as
class node:
  def __init__(self, data):
      self.data = data
      self.left = None
      self.right = None
"""
def check_binary_search_tree_(root):
    node = root
    if(node and no4de.left and node.left.data < node.data):
        return False
    if(node and node.right and node.right.data  > node.data):
        return False
    
    while(node):
        nodeLeftRes = check_binary_search_tree_(node.left)
        nodeRightRest =  check_binary_search_tree_(node.right)
        if not nodeLeftRes or not nodeRightRest:
                 return False
               
    
        return True
```