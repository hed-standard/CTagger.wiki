## HED and BIDS
EEG event files are often organized in a format similar to a spreadsheet in which one column contains the event triggers and other columns contain modifying information about those events. An experiment often times has the same sets of events and thus metadata about experiment events, including their HED annotations, can be specified all in one place and only once. The Brain Imaging Data Structure (BIDS) format has become the *de facto* standard for sharing raw neuroimaging data and as such, HED is fully integrated with BIDS and data authors are highly recommended to organize and add HED annotation to their data in BIDS format. 

In BIDS, the event spreadsheets are stored in *events.tsv* files and metadata about event columns are specified in JSON objects of the *events.json* file. HED annotations can be added to both *events.tsv* (via the **HED** column) and *events.json* (by putting HED tags under the **HED** key of the JSON object). HED annotations should only be added to *events.tsv* if there are event-specific HED tags or the HED tags are inserted automatically by presentation software. We recommend adding HED annotations to _events.json_ especially when the event sets are common across the experiment, which is often the case. 

BIDS supports HED annotation in *events.json* for two types of event columns (also called fields): those with categorical values and those with numerical/continuous values. Categorical column annotations include a separate HED annotation for each category in the JSON sidecar. Value column annotations use a single HED string with a hash symbol (#) placeholder to annotate each column. When the complete annotation for an event is assembled, tools replace the hash symbol with the value in the respective column.

## Import BIDS event files to CTagger
CTagger currently supports the *events.json* form of annotation. We might add the ability to insert HED tags directly to *events.tsv* in the future should there proved to be a strong need for it. From the CTagger launcher window, users have the option to import either *events.tsv* or *events.json* file to start tagging. 

![tagger-launcher](CTaggerLauncher.png)

If **Import BIDS event dictionary** is selected, users will be prompted to select an *events.json* file. Any field (corresponding to event column) with the key "Levels" will be interpreted as having categorical column, and each of the sub levels will be considered as the categorical values of the field. All other fields will be considered as having continuous values. If users import an *events.tsv* file via **Import BIDS event spreadsheet**, CTagger will ask users to specify categorical fields. Unique categorical values of these fields will then be automatically extracted from the file.

![image-20210402162703964](/Users/dtyoung/Documents/HED/CTagger.wiki/events-tsv-categorical-fields.png)

<center>Example of the interface to select categorical fields after importing an <i>events.tsv</i> file. Here <i>trial_type</i> and <i>value</i> are selected. Their unique categorical values will be extracted automatically by CTagger</center>

Once importing is finished, users will see the main CTagger tagging interface. Users can toggle between different fields using the **Tagging field** dropdown. For non-categorical fields, the left panel will contain a single item **HED** to which the HED string containing the # symbol will be associated as explained above. For categorical fields, the **Field levels** panel on the left will contains a list of the categorical values of the field. Users can choose any item on the list to start tagging. Users specify HED tags on the right panel. CTagger will associated the HED string formed in the right panel with the list item selected in the left panel. It is important that an item is selected from the **Field levels** list, otherwise the HED string formed will not be saved. 

![image-20210402164611291](/Users/dtyoung/Documents/HED/CTagger.wiki/tagging-interface.png)

You are now ready to start tagging. Check out the [HED Annotation with CTagger](https://github.com/hed-standard/CTagger/wiki/HED-Annotation-with-CTagger) tutorial to see how CTagger can help you quickly form your HED annotations.



