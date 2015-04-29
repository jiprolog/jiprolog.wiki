
html_append_attribute(Attribute, Tag, NewTag)

Appends Attribute to the attribute list of Tag and unifies the result with NewTag.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_append_child/3**

html_append_child(Child, Tag, NewTag)

Appends Child to the children of Tag and unifies the result with NewTag.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_attribute/3**

html_attribute(Name, Value, AttributeTerm)

Succeeds if AttributeTerm unifies with the term html_attribute(Name, Value).  

It can be used to create an attribute object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_child/1**

html_child(Element)  

Succeeds if Element can be a child of some element, that is: Comment, Text, Tag.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_comment/2**

html_comment(Content, CommentTerm)

Succeeds if CommentTerm unifies with the term html_comment(Content).  

It can be used to create a comment object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_document/3**

html_document(DocType, Root, DocumentTerm)

Succeeds if DocumentTerm unifies with the term: html_document(DocType, Root).  

It can be used to create a html document object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_doctype/3**

html_doctype(Name, Specs, DocTypeTerm)

Succeeds if DocTypeTerm unifies with the term: html_doctype(Name, Specs).  

It can be used to create a document type object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_doctype_specs/2**

html_doctype_specs(DocTypeTerm, Specs)

Succeeds if id unifies with the id specification of DocTypeTerm.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_document_root/2**

html_document_root(DocumentTerm, Root)

Succeeds if Root is the root of DocumentTerm

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_object/1**

html_object(Element)

Succeeds if Element is an html object, that is: Comment, Text, Tag, Document, DocumentType, Attribute

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_object_name/2**

html_object(Element, Name)

Succeeds if Name unifies with Element ‘s Name.   

Note: only Tag, Attribute, and DocumentType objects has a Name

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_object_type/2**

html_object_type(Element, Type)

Succeeds if Type unifies with Element ‘s type

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_object_value/2**

html_object_value(Element, Value)

Succeeds if Value unifies with Element ‘s Value  

Note: only Attribute, Text and Comment has a Value

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_read _document/1**

html_read_document(Term)

Reads an HTML document from the current input stream.  

Note: input stream cannot be the user input stream

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_read _document/2**

html_read_document(Handle, Term)

Reads an HTML document from the input stream pointed by Handle

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_remove_attribute/3**

html_remove_attribute(Attribute, Tag, NewTag)

Removes Attribute to the attribute list of Tag and unifies the result with NewTag.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_remove_child/3**

html_remove_child(Child, Tag, NewTag)

Removes Child from the children of Tag and unifies the result with NewTag.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_tag/4**

html_tag(Name, Attributes, Children, TagTerm)

Succeeds if TagTerm unifies with the term html_tag(Name, Attributes, Children)  

It can be used to create a tag object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_tag_attributes/2**

html_tag_attributes(Tag, Attributes)

Succeeds if Attributes is the attribute list of Tag

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_tag_attribute_by_name/2**

html_tag_attribute_by_name(Name, Tag, Attribute)

Succeeds if Tag has an attribute with Name and unifies Attribute with it

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_tag_children/2**

html_tag_children(Tag, Children)

Succeeds if Children is the children list of Tag

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_tag_child_by_name/2**

html_tag_child_by_name(Name, Tag, Attribute)

Succeeds if Tag has an attribute with Name and unifies Attribute with it

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_text/3**

html_text(Content, TextTerm)

Succeeds if TextTerm unifies with the term html_text(Content)  

It can be used to create a text object

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_write _document/1**

html_write_document(HTMLDoc)

Writes the HTML document in HTMLDoc to the current output stream.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**html_write _document/2**

html_write_document(Handle, Term)

Writes the HTML document in HTMLDoc to the output stream pointed by Handle

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

 
