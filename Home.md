/*
  Insert Node at a given position in a linked list 
  head can be NULL 
  First element in the linked list is at position 0
  Node is defined as 
  class Node {
     int data;
     Node next;
  }
*/
    

Node InsertNth(Node head, int data, int position) {
Node node = head;
    if (position == 0){
       Node node1 = new Node();
	   node1.next = head;
	   node1.data = data;
	   return node1;
    }
    else 
	{
	    int i=1;
		Node current=head;
        while(i < position && current!=null)
		{
		  current=current.next;
		  i=i+1;
		}
		Node node1 = new Node();
		node1.data=data;
		node1.next=current.next;
		current.next=node1;
		return head;
		
    }
}
