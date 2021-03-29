Helping users construct HED annotation easily and quickly is the main goal of CTagger. Search capacity, schema-browsing view, and dynamic formatting are three main features that help users quickly compose their HED tags. 

The HED schema is organized in a hierarchical structure in which each node is a defined term. Some nodes in the schema takes values, e.g. *ID*, in which case the children of such node in the schema will be termed _#_. A **HED tag** is a hierarchical, slash-separate path string in the HED schema that maps to a schema node. Starting with HED 3G, schema node names are unique and thus user can tag in short form using just a single node (for example, of an Item hierarchy, e.g., Circle), rather than spelling out the full hierarchical path string (e.g. Item/Object/Geometric/2D-Shape/Ellipse/Circle). We call this **short-form** tag, and the full path version of the tag the **long-form** tag. We recommend only using the short-form for your tag as it made the HED annotation much more readable. During search and analysis, HED tools will automatically expand tags to their full-form, thus allowing search and manipulation of the HED string using any level of semantic annotation.

When user type into the tag editor in CTagger, the character sequence will be compared to all schema nodes. Nodes whose any parts of their long-form tag match the input sequence (case-insensitive) will be displayed (in long form) in the search result box right below the input cursor. Users can scroll through the search results by pressing the down-arrow key and hit Enter/return to select a tag to add to the HED annotation. Users can also scroll by mouse and click on the tag to select it. CTagger will always add the short-form tag, replacing the input sequence, and the search result box will disappear. At any point user can make the search result box disappear by pressing esc key or clicking on the text area outside the search result box. 

<img src="search.gif" style="zoom:70%;" />

User can also open up the HED schema to browse for tag in a more exploratory way, following the hierarchical structure of the schema. Clicking on **Show HED schema** button brings up the schema. Any schema node that contains children is expandable/collapsible. Clicking on a node will add its short-form tag to the current annotation. For take-value nodes, clicking on **#** underneath the node will add the node name, followed by a forward-slash **/** to the annotation. User will then continue typing in the value for that node. 

<img src="show-schema.gif" style="zoom:70%;" />



In HED, tags can be grouped together to indicate that they modify each other and should be interpreted (e.g. during search) as a whole unit. Tag group is specified by surrounding tags of the same group by parentheses. For example, the tag group *(Triangle, Green)* indiciate annotate a green triangle. HED also allows nested tag groups, for example to annotate something contains the other. Often time having multiple levels of nested tag groups (hence lots of parentheses pairs) can be difficult to parse visually. CTagger allows users to go to new line and use tab to make their annotation more readable. Once users finish annotating, a final HED string is formed. CTagger will automatically strip new lines and tabs from the HED string to produce a HED string format compatible with any destination annotation file. In CTagger, at any time during the annotation process, user can view their final HED string by going to *File > Review all tags*.

<img src="tag-group.gif" style="zoom:70%;" />



Once done with their annotation, users can then copy the HED string and paste to their intended location, or save the HED annotation as a JSON dictionary file. Click **Done > Save to file** and give a name to your json file and select where you want to save it. You're done!