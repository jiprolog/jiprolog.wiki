xml_append_attribute(Attribute, Element, NewElement)

Appends Attribute to the attribute list of Element and unifies the result with NewElement.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_append_child/3  

xml_append_child(Child, Element, NewElement)

Appends Child to the children of Element and unifies the result with NewElement.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_attribute/3  

xml_attribute(Name, Value, AttributeTerm)

Succeeds if AttributeTerm unifies with the term xml_attribute(Name, Value).
It can be used to create an attribute object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_cdata/2  

xml_cdata(Content, CDataTerm)

Succeeds if CDataTerm unifies with the term xml_cdata(Content).
It can be used to create a CDATA object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_child/1  

xml_child(Element)

Succeeds if Element can be a child of some element, that is: CDATA, Comment, Text, Element, Processing Instruction.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_comment/2  

xml_comment(Content, CommentTerm)

Succeeds if CommentTerm unifies with the term xml_comment(Content).
It can be used to create a comment object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_document/5  

xml_document(Version, Encoding, DocType, Root, DocumentTerm)

Succeeds if DocumentTerm unifies with the term:
xml_document([[version = Version, encoding = Encoding]([version = Version, encoding = Encoding), DocType], Root).
It can be used to create a document object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_doctype/4  

xml_doctype(Name, Id, Content, DocTypeTerm)

Succeeds if DocTypeTerm unifies with the term:
xml_doctype(Name, Id, Content).
It can be used to create a document type object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_doctype_id/2  

xml_doctype_id(DocTypeTerm, Id)
Succeeds if id unifies with the id of DocTypeTerm.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_document_encoding/2  

xml_document_encoding(DocumentTerm, Encoding)

Succeeds if Encoding is the encoding of DocumentTerm

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_document_root/2  

xml_document_root(DocumentTerm, Root)

Succeeds if Root is the root of DocumentTerm

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_document_version/2  


xml_document_version(DocumentTerm, Version)
Succeeds if Version is the root of DocumentTerm

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_element/4  

xml_element(Name, Attributes, Children, ElementTerm)

Succeeds if ElementTerm unifies with the term xml_element(Name, Attributes, Children)
It can be used to create a element object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_element_attributes/2  

xml_element_attributes(Element, Attributes)

Succeeds if Attributes is the attribute list of Element

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_element_attribute_by_name/2  

xml_element_attribute_by_name(Name, Element, Attribute)

Succeeds if Element has an attribute with Name and unifies Attribute with it

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_element_children/2  

xml_element_children(Element, Children)

Succeeds if Children is the children list of Element

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_element_child_by_name/2  

xml_element_child_by_name(Name, Element, Attribute)

Succeeds if Element has an attribute with Name and unifies Attribute with it

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_object/1  

xml_object(Element)

Succeeds if Element is an xml object, that is: CDATA, Comment, Text, Element, Processing Instruction, Document, DocumentType, Attribute

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_object_name/2  

xml_object(Element, Name)

Succeeds if Name unifies with Element ‘s Name. 
Note: only Element, Attribute, Processing Instruction and DocumentType objects has a Name

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_object_type/2  

xml_object_type(Element, Type)

Succeeds if Type unifies with Element ‘s type

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_object_value/2  

xml_object_value(Element, Value)

Succeeds if Value unifies with Element ‘s Value
Note: only Attribute CDATA, Text, Comment, and Processing Instruction has a Value

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_pi/3  

xml_pi(Name, Content, PITerm)

Succeeds if PITerm unifies with the term xml_pi(Name, Content)
It can be used to create a processing instruction object 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_read _document/1  

xml_read_document(Term)

Reads an XML document from the current input stream.
The document is validated if it specifies a DTD.
Note: input stream cannot be the user input stream

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_read _document/2  

xml_read_document(Handle, Term)

Reads an XML document from the input stream pointed by Handle
The document is validated if it specifies a DTD.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_remove_attribute/3  

xml_remove_attribute(Attribute, Element, NewElement)

Removes Attribute to the attribute list of Element and unifies the result with NewElement.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_remove_child/3  

xml_remove_child(Child, Element, NewElement)

Removes Child from the children of Element and unifies the result with NewElement.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_text/3  

xml_text(Content, TextTerm)

Succeeds if TextTerm unifies with the term xml_text(Content)
It can be used to create a text object

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_write _document/1  

xml_write_document(XMLDoc)

Writes the XML document in XMLDoc to the current output stream.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xml_write _document/2  

xml_write_document(Handle, Term)

Writes the XML document in XMLDoc to the output stream pointed by Handle
