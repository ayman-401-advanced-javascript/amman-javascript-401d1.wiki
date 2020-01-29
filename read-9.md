# api server

API stands for Application Programming Interface. At some point or another, most large companies have built APIs for their customers, or for internal use.


# Sub-documents

Sub-documents are docs with schemas of their own which are elements of a parents document array.
Sub-documents enjoy all the same features as normal documents. The only difference is that they are not saved individually, they are saved whenever their top-level parent document is saved.
If an error occurs in a sub-documents' middleware, it is bubbled up to the save() callback of the parent, so error handling is a snap!
MongooseArray methods such as push, unshift, addToSet, and others cast arguments to their proper types transparently


