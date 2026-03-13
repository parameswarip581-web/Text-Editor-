# Text-Editor-
Practice program 
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
class Stack:
    def __init__(self):
        self.top = None
    def push(self, data):
        new_node = Node(data)
        new_node.next = self.top
        self.top = new_node
    def pop(self):
        if self.top is None:
            return None
        popped = self.top.data
        self.top = self.top.next
        return popped
    def peek(self):
        if self.top is None:
            return None
        return self.top.data
    def is_empty(self):
        return self.top is None
class TextEditor:
    def __init__(self):
        self.text = ""
        self.undo_stack = Stack()
        self.redo_stack = Stack()
    def write(self, new_text):        self.undo_stack.push(self.text)  
        self.text += new_text
        self.redo_stack = Stack()  
        print "Current Text:", self.text
    def undo(self):
        if self.undo_stack.is_empty():
            print "Nothing to undo"
            return      self.redo_stack.push(self.text)  
        self.text = self.undo_stack.pop()
        print "After Undo:", self.text
    def redo(self):
        if self.redo_stack.is_empty():
            print "Nothing to redo"
            return   self.undo_stack.push(self.text)
        self.text = self.redo_stack.pop()
        print "After Redo:", self.text
editor = TextEditor()
editor.write("Hello")
editor.write(" World")
editor.undo()
editor.redo()
editor.write("!!!")
editor.undo()
Output:
Current Text: Hello
Current Text: Hello World
After Undo: Hello
After Redo: Hello World
Current Text: Hello World!!!
After Undo: Hello World
