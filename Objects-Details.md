# Objects Details

## Action:

**Example:**
<pre>
        ActionTypeId:3
        ConversationId:131
        Description:"Change to new modal paywall with no mention of ad block or email"
        Name:"Email sub paywall"
        Order:1
        What: 
                CSS:null
                Effect:"trim"
                Html:"&lt;div&gt; &lt;/div&gt;"
                NotClosable_paywall:"True"
                Position:"after"
                PrevChars:"250"
                SavedHtmlName:"9995"
                Selector:"#contentAccess"
                TemplateDeviceSettings:"Default"
                Terminator:" "
                Transparent_backdrop_paywall:"False"
                Type:"3" 
               
        When: 
                Time:{ Delay: "1", RepeatableConv: "1000", Repeatable: "1" }
              
        Who: 
                JavascriptCriteria:[{…}]
                ViewsCriteria:[{…}]
              
</pre>

### Child objects:

**ActionTypeId** <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Description:_ Id of Action’s type. Can be selected on Campaign page in admin. List of types:

1: Banner <br>
2: Modal <br>
3: Paywall <br>
4: Inline <br>
6: Small info box <br>
7: JS Call <br> 
11: Newsletter <br>


<br>**ConversationId** <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Description:_ Id of parent conversation for current action. <br>


<br>**id** <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Description:_ Id of current action. <br>

<br>**Description** <br>
_Type:_ STRING <br>
_Can be null:_ YES <br>
_Description:_ Description of current action. Can be set up in admin. <br>

<br>**Name** <br>
_Type:_ STRING <br>
_Can be null:_ NO <br>
_Description:_ Name of current action. Can be set up in admin. <br> 

<br>**Order** <br>
_Type:_ INT <br>
_Can be null:_ YES <br>
_Description:_ Order of current action in conversation.  <br>

<br>**What** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Description:_ This object contains all data under ‘What’ section of action on Campaign Page. <br>
**Example:** 
<pre>
        CSS:null
        Effect:"blur"
        Html:"&lt;div&gt;hello!&lt;/div&gt;"
        NotClosable_paywall:"False"
        Position:"after"
        PrevChars:"2"
        SavedHtmlName:"1055"
        Selector:"2"
        TemplateDeviceSettings:"Desktop"
        Terminator:"2"
        Transparent_backdrop_paywall:"False"
        Type:"3"
</pre>

### Child properties:
<br>
Common

|Name of property |    Type |   Can be null|  Can be not defined | 	Description                |	Possible values  |
|--------------   |---------|--------------|---------------------|---------------------------------|---------------------|
|CSS              |STRING   |	YES        | YES                 |Specific styles for action’s template|Any string / null| 
|Html             |STRING   |	YES        |YES                  |Html of action’s template        |Any string / null    |
|Type             |INT      |	NO         |NO                   |Action type id. See details |1 / 2 / 3 / 4 / 6 / 7 / 11|
|SavedHtmlName    |STRING   |   YES        |YES                  |Inner name of template. Usually it is an id of template in DB |	Any string / null|
|TemplateDeviceSettings|STRING |   NO      |NO                   |Type of device.   |Desktop / Mobile / Tablet / Default |
|UserDefinedData  |STRING   |  YES   |YES     |Value from UserDefinedData input in options of Action|	Any string / null|

<br>	
This section can contain additional properties in dependent of action type:

|Action Type (id)|  Name of property   |Type  |Can be null   |Can be not defined|Description             |Possible values|
|----------------|---------------------|------|--------------|------------------|------------------------|---------------|
|Banner (1)	 | Location	       |STRING|	NO           |  NO          |Location of banner on the page.|Top / Bottom|
|Modal (2)       |Transparent backdrop |STRING|	NO           |	NO	 |Is backdrop of modal transparent?|True / False |
|Paywall (3)     |Effect               |STRING|	NO           |  NO        |Name of option to hide template.| Blur / Trim |
||            NotClosable_paywall      |STRING|	NO           |  NO  |If it is true, user can’t close modal paywall. Makes sense for modal templates only|	True / False|
||                Position	       |STRING|	NO           |  NO   |Makes sense for inline templates only. Based on this value inline will appear before or after content.| after / before|
||                PrevChars           |STRING|	NO           |  NO  |Count of characters of article that plugin will not hide |	any string (should contain number as string)|
||                Selector            |STRING|	NO	     | NO |CSS selector of article plugin need to hide|Any string|
||                Terminator	      |STRING|	NO           | NO |This string plugin will insert in the end of article|	Any string|
||  Transparent_backdrop_paywall      |STRING|	NO           | NO |Is backdrop of modal transparent?      |True / False|
|Inline(4)      |Position             |STRING|	NO           | NO | Makes sense for inline templates only. Based on this value inline will appear before or after content.| after / before |
||               Selector	      |STRING|	NO           | NO |CSS selector of article 	          |Any string|
|JS Call (7)	|Javascript           |STRING|	NO           | NO |JS code as string. Plugin will execute this code| Any string|
|Newsletter(11) |Selector             |STRING|	NO           |NO  |CSS selector of article 	|Any string|



<br>**Who** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Description:_ This object contains all data under ‘Who’ section of action on Campaign Page. This data is conditions based of them plugin is showing actions or not <br>
**Example**

<pre>
Who:
        AdBlockCriteria:Array(1)
        0:
        Value:"Detected"
        GeoCriteria:Array(1)
        0:
        Type:"In"
        Zip:"22222"
        HiddenFieldCriteria:Array(1)
        0:
        Id:"234"
        Qualifier:"=="
        Val:"21341"
        JavascriptCriteria:Array(1)
        0:
        Eval:"12312"
        Qualifier:"=="
        Val:"123"
        MetaKeywordCriteria:Array(1)
        0:
        Qualifier:"=="
        Value:"12312"
        PromiseCriteria:Array(1)
        0:
        Name:"123123"
        Qualifier:"=="
        Value:"123123"
        ScreenSizeCriteria:Array(1)
        0:
        Qualifier:"=="
        Value:"Mobile"
        SubDomainCriteria:Array(1)
        0:
        Qualifier:"=="
        Value:"22222"
        URLMaskCriteria:Array(1)
        0:
        Qualifier:"=="
        Value:"123123"
        UrlCriteria:Array(1)
        0:
        Eval:"2123"
        Qualifier:"=="
        Value:"123123"
        UserStateCriteria:Array(1)
        0:
        Qualifier:"=="
        Value:"Logged Out"
</pre>

### Child properties:

**ViewsCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by current count of viewed articles. Can have one or more items. <br>

Item details:

|Name of property      |Type	|Can be null	|Can be not defined	|Description	|Possible values   |
|----------------------|--------|---------------|-----------------------|---------------|------------------|
|Qualifier	       |STRING	|NO	        |NO                     |Qualifier 	|== \| >= \| <= \| < \| > \| <> |
|Val 	               |STRING	|NO	        |NO 	                |Value to compare|       Any string| 


<br>**AdBlockCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by AdBlock extension of browser. Can have one or more items.

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values         |
|-----------------------|-------|---------------|-----------------------|----------------|------------------------|
|Value	                |STRING	|NO	        |NO	                |Value to compare|Detected \| Not Detected|


<br>**GeoCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES  <br>
_Description:_ Array of conditions by current zip code of user. Can have one or more items.  <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	  |Possible values|
|-----------------------|-------|---------------|-----------------------|-----------------|---------------|
|Type	                |STRING	|NO	        |NO	                |Qualifier	  |In \|  Out     |
|Zip	                |STRING	|NO	        |NO	                |List of zip codes| Any string    |


<br>**HiddenFieldCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by value of hidden filed html element on current page. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	           |Possible values  |
|-----------------------|-------|---------------|-----------------------|--------------------------|-----------------|
|Id	                |STRING	|NO	        |NO	           |If of hidden field on the page |Any string       |
|Qualifier	        |STRING	|NO	        |NO	                |Qualifier  | == \| >= \| <= \| < \| > \| <> |
|Val	                |STRING	|NO	        |NO	                |Value to compare	   |Any string       | 


<br>**JavascriptCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by any available JS code. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description         	|Possible values     |
|-----------------------|-------|---------------|-----------------------|--------------------------|-----------------|
|Eval 	                |STRING |NO	        |NO	                |JS code as string	|Any string          |
|Qualifier	        |STRING	|NO	        |NO	        |Qualifier| == \| >= \| <= \| < \| > \| <> \| In \| NotIn|
|Val	                |STRING	|NO	        |NO	                |Value to compare	|Any string          | 


<br>**MetaKeywordCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by meta element on the page. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values|
|-----------------------|-------|---------------|-----------------------|----------------|---------------|
|Qualifier	        |STRING	|NO	        |NO	                |Qualifier 	 | == \| <>      | 
|Value	                |STRING	|NO	        |NO	                |Value to compare| Any string    | 


<br>**PromiseCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by JS promise. Can have one or more items.<br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	          |Possible values |
|-----------------------|-------|---------------|-----------------------|-------------------------|----------------|
|Name	                |STRING	|NO	        |NO	                |JS code – name of promise| Any string     |
|Qualifier	        |STRING	|NO	        |NO	                |Qualifier| == \| >= \| <= \| < \| > \| <> | 
|Value	                |STRING	|NO	        |NO	                |Value to compare	  |Any string      | 


<br>**ScreenSizeCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by type of device. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	|Possible values             |
|-----------------------|-------|---------------|-----------------------|---------------|----------------------------|
|Qualifier	        |STRING	|NO	        |NO	                |Qualifier 	| == \| <>                   | 
|Value	                |STRING	|NO	        |NO	             |Value to compare	|Desktop \| Mobile \| Tablet |


<br>**SubDomainCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by subdomain in URL of the page. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	   |Possible values|
|-----------------------|-------|---------------|-----------------------|------------------|---------------|
|Qualifier	        |STRING	|NO 	        |NO	                |Qualifier 	   | == \| <>      | 
|Value	                |STRING	|NO	        |NO	                |Value to compare  | Any string    |


<br>**URLMaskCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by URL of the page. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values|
|-----------------------|-------|---------------|-----------------------|----------------|---------------|
|Qualifier	        |STRING	|NO	        |NO	                |Qualifier 	 | == \| <>      |
|Value	                |STRING	|NO	        |NO	                |Value to compare| Any string    |


<br>**UrlCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES  <br>
_Description:_ Array of conditions by URL GET parameters. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	     |Possible values|
|-----------------------|-------|---------------|-----------------------|--------------------|---------------|
|Eval	                |STRING	|NO	        |NO	                |Key of get parameter| Any string    |
|Qualifier	        |STRING	|NO	        |NO	                |Qualifier 	     | == \| <>      |
|Value	                |STRING	|NO	        |NO	                |Value to compare    | Any string    |


<br>**UserStateCriteria** <br>
_Type:_ ARRAY <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Array of conditions by current authentication status of user. Can have one or more items. <br>

Item details:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	|Possible values      |
|-----------------------|-------|---------------|-----------------------|---------------|---------------------|
|Qualifier	        |STRING	|NO	        |NO	                |Qualifier 	| == \| <>            | 
|Value	                |STRING	|NO	        |NO	                |Value to compare| Logged Out \| Logged In \| Subscribed \| No Active Subscription \| Subscribed Not Entitled|


<br>**When** <br>
_Type:_ OBJECT  <br>
_Can be null:_ NO <br>
_Description:_ This object contains all data under ‘When’ section of action on Campaign Page. This data is triggers. Based of them plugin knows when it should show action.  <br>

**Example:**
<pre>
When:
Hover:
      Delay:"2"
      IncludeChildren:"False"
      Repeatable:"1"
      RepeatableConv:"1"
      Selector:"2"
Time:
      Delay:"0"
      Repeatable:"1"
      RepeatableConv:"100"
</pre>

### Child properties:

**Time** <br>
_Type:_ OBJECT  <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ This object contains details of delay before showing the action <br>

Properties of object:

|Name of property  |Type	|Can be null |Can be not defined	|Description	|Possible values               |
|------------------|------------|------------|--------------------------|---------------|------------------------------|
|Delay	           |STRING	|NO	     |NO	                |Time in ms 	|Any string                    |  
|Repeatable	   |STRING	|NO	     |NO |How many times plugin can show this action on one article.|Any string|
|RepeatableConv	   |STRING	|NO	     |NO |How many times plugin can show this action on one conversation. | Any string|

<br>**Hover** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ Based on this data plugin will show action only when the user places the cursor on a certain element on the page <br>

Properties of object:

|Name of property  |Type  |Can be null |Can be not defined |Description	                                 |Possible values|
|------------------|------|------------|-------------------|---------------------------------------------|---------------|
|Delay	           |STRING| NO	       |NO	           |Time in ms                                   |Any string     |  
|Repeatable	   |STRING| NO	       |NO  |How many times plugin can show this action on one article.  |Any string     |
|RepeatableConv	   |STRING| NO	       |NO  |How many times plugin can show this action on one conversation. |Any string |
|IncludeChildren   |STRING| NO	       |NO  |Should plugin analyze child elements on the page 	         |True \| False  |
|Selector	   |STRING| NO	       |NO  |CSS selector of element on the page	                 |Any string |


<br>**EOS** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES  <br>
_Description:_ Based on this data plugin will show action only when user will see some element of page on screen.  <br>

Properties of object:

|Name of property  |Type  |Can be null |Can be not defined |Description	                                 |Possible values|
|------------------|------|------------|-------------------|---------------------------------------------|---------------|
|Delay	           |STRING| NO	       |NO	           |Time in ms                                   |Any string     |  
|Repeatable	   |STRING| NO	       |NO |How many times plugin can show this action on one article. 	 |Any string     |
|RepeatableConv	   |STRING| NO	       |NO |How many times plugin can show this action on one conversation.| Any string  |
|Selector	   |STRING| NO	       |NO                 |CSS selector of element on the page	         |Any string     |

## Conversation

**Example:** 
<pre>
        Actions:(6) [{…}, {…}, {…}, {…}, {…}, {…}]
        CampaignId:70
        MeterLevelId:2
        Name:"fgd"
        Options:
                Expirations:
                        Activate:
                                ActivationFormHtml:"&lt;div&gt;hello&lt;/div&gt;"
                                ActivationFormName:"Activate"
                        JSVar:
                                nextConversation:"117"
                        Register:
                                nextConversation:"117"
                        Time:
                                nextConversation:"117"
                        UserState:
                                nextConversation:"117"
        Order:null
        Props:
                ArticleLeft:0
                Date:
                        ended:null
                        expiration:null
                        started:"2018-03-27T13:28:04.706Z"
                expiredReason:null
                isExpired:false
                paywallLimit:"1"
                views:7
        id:117
</pre>

## Child options: 

<br>**Actions** <br>
_Type:_ ARRAY  <br>
_Can be null:_ NO <br>
_Description:_ array of actions <br>


<br>**CampaignId**  <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Description:_ Id of parent Campaign object <br>

<br>**Name**
_Type:_ STRING <br>
_Can be null:_ NO <br>
_Description:_ Name of conversation  <br>


<br>**Options** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Description:_ This object contains options of conversation. <br>

**Example:** 
<pre>
        Options:
                Expirations:
                        Activate:
                                ActivationFormHtml:"
                                ↵&lt;div data-display-type="modal" tabindex="-1" data-connext-dynamic-size data-width="420"                                                                         
                                class="Mg2-connext modal fade in x-editable-text↵"...&gt;
                                ActivationFormName:"Activate"
                        JSVar:
                                JSVarName:"12345"
                                JSVarQualifier:"&gt;"
                                JSVarValue:"123"
                                nextConversation:"117"
                        Time:
                                key:"h"
                                nextConversation:"117"
                                val:"1"
                        UserState:
                                User State:"Logged Out"
                                nextConversation:"117"
</pre>

### Child objects

**Expirations** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Description:_ This object contains expiration types of conversation. <br>


_Child properties:_

**Time**  <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ This object contains details of time when conversation expires <br>
Properties of object:

|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values             |
|-----------------------|-------|---------------|-----------------------|----------------|----------------------------|
|key	                |STRING	|YES	        |YES	                |Key of time unit| m \| h \| d \| w \| M \| y |
|nextConversation	|STRING	|YES	        |YES	                |Id of next conversation| Any string          |
|val	                |STRING	|YES	        |YES	                |Value of time   | Any string                 |


<br>**UserState** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ This object contains condition for expiration of conversation based on status of user <br>

Properties of object:
	
|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values             |
|-----------------------|-------|---------------|-----------------------|----------------|----------------------------|
|User State	        |STRING	|YES	        |YES	                |Status of user	 |Logged Out \| Logged In \| No Active Subscription \| Subscribed Not Entitled \| Subscribed |
|nextConversation	|STRING	|YES	        |YES	                |Id of next conversation|   Any string        |


<br>**JSVar** <br>
_Type:_ OBJECT  <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ This object contains condition for expiration of conversation based on JavaScript variable <br>

Properties of object:	

|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values             |
|-----------------------|-------|---------------|-----------------------|----------------|----------------------------|
|JSVarName	        |STRING	|YES	        |YES	                |JS code as string|	Any string            |
|JSVarQualifier	        |STRING	|YES	        |YES	                |Qualifier| == \| >= \| <= \| < \| > \| <> \| In \| NotIn|
|JSVarValue	        |STRING	|YES	        |YES	                |Value to compare |     Any string            |
|nextConversation       |STRING	|YES	        |YES	                |Id of next conversation| Any string          |


<br>**Activate** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ This object contains data for activation flow.  <br>

Properties of object:
	
|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values             |
|-----------------------|-------|---------------|-----------------------|----------------|----------------------------|
|ActivationFormHtml 	|STRING	|YES	        |YES	    |Html of activation template |	Any string            |
|ActivationFormName	|STRING	|YES	        |YES	    |Name of activation template |	Any string            |


<br>**Order** <br>
_Type:_ INT <br>
_Can be null:_ YES <br>
_Can be not defined:_ YES <br>
_Description:_ Order number of conversation in campaign <br>


<br>**Props**  <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ YES <br>
_Description:_ This object contains properties of conversation <br>

_Child properties:_

**ArticleLeft**  <br>
_Type:_ INT/STRING <br>
_Can be null:_ YES <br>
_Can be not defined:_ YES <br>
_Description:_ Count of articles user can read before paywall. Usually it is a number (INT), but this value can have string value ‘unlimited’ <br>

<br>**Date**  <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ This object contains information about dates. <br>

Properties of object:
	
|Name of property	|Type	|Can be null	|Can be not defined	|Description	 |Possible values             |
|-----------------------|-------|---------------|-----------------------|----------------|----------------------------|
|ended	                |STRING	|YES	        |NO |When this conversation was expired last time |Any string (can be converted to date time)|
|expiration	       |STRING	|YES	        |NO |When this conversation should expire| Any string (can be converted to date time)|
|started	       |STRING	|YES	        |NO |When this conversation was started|Any string (can be converted to date time)|


<br>**paywallLimit** <br>
_Type:_ STRING <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Number of first article plugin will block. <br> 
 
<br>**views** <br>
_Type:_ INT <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Count of viewed articles. <br>

<br>**id** <br>
_Type:_ INT <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Id of conversation. <br>


## Campaign

**Example:**

<pre>
        Conversations:{Metered: Array(2)} 
        Name:"test"
        id:70
</pre>

### Child objects:

**Conversations:** <br>
_Type:_ ARRAY <br>
_Can be null:_ YES <br>
_Can be not defined:_ YES <br>
_Description:_ array of conversations. <br>


<br>**Name:** <br>
_Type:_ STRING <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Name of campaign. <br>

<br>**id:** <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of campaign. <br>


## Segment

**Example:**

<pre>
        Options:{Type: "34", User State: "Logged Out", Qualifier: "Equals"}
        Order:100
        RuleId:27
        SegmentType:"UserState"
        id:29
</pre>

### Child objects:

**Options** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ This object contains details of segment’s criteria <br>

_Child properties:_
These properties can be different in dependent of type of Segment

|Segment Type 	|Name of property	|Type	|Can be null	|Can be not defined |Description   |Possible values      |
|---------------|-----------------------|-------|---------------|-------------------|--------------|---------------------|
|UserState	|Qualifier	        |STRING	|NO	        |YES	            |Qualifier 	   |Equals \| Not Equals |
||               Type	                |STRING	|NO	        |NO	       |Id of segment type |	Any string       |
||               User State	        |STRING	|NO	        |NO	       |Value to compare |Logged Out \| Logged In \| Subscribed \| No Active Subscription \| Subscribed Not Entitled|
|Geo	       |GeoQalifier	        |STRING	|NO	        |NO	            |Qualifier	    |In \| NotIn         |
||	        Zipcodes	        |STRING	|NO	       |NO |String with Zip codes separated by comma| Any string |
||	        Type	                |STRING	|NO	        |NO	            |Id of segment type| Any string      |
|ArticleAge    |Type	                |STRING	|NO	        |NO	            |Id of segment type| Any string      |
||	        Format	                |STRING	|YES	        |NO	            |Format of date    | Any string      |
||	        Qualifier	        |STRING	|NO	        |YES	        |Qualifier| = \| != \| > \| < \| <= \| >=|
||	        Selector	        |STRING	|NO	        |NO |CSS selector of date element on the page| Any string|
||	        Val	                |STRING	|NO	        |NO |Value to compare	             |Any string         |
|Subdomain     |Qualifier	        |STRING	|NO	        |NO |Qualifier	                     |In \| NotIn        |
||	        Val	                |STRING	|NO	        |NO |Value to compare	             |Any string         |
||	        Type	                |STRING	|NO	        |NO |Id of segment type 	     |Any string         |
|HiddenField   |Qualifier	        |STRING	|NO	        |YES| Qualifier 	            |Equals \| Not Equals|
||	        Selector	        |STRING	|NO	        |NO |CSS selector of date element on the page|Any string |
||	        Val	                |STRING	|NO	        |NO |Value to compare	             |Any string         |
||	        Type	                |STRING	|NO	        |NO |Id of segment type              |Any string         |
|Url	       |ParamName	        |STRING	|NO	        |NO |Name of get parameter	     |Any string         |	||              Qualifier	        |STRING	|NO	        |YES|Qualifier 	                    |Equals \| Not Equals|
||	        Val	                |STRING	|NO	        |NO |Value to compare	            |Any string          |
|| 	        Type	                |STRING	|NO	        |NO |Id of segment type              |Any string         |
|JSVar         |Qualifier	        |STRING	|NO	        |YES|Qualifier |Equals \| Not Equals \| More Than \| Less Than \| More Than or Equals To \| Less Than or Equals To \| Contains \| Does Not Contain| 
||	        Val	                |STRING	|NO	        |NO |Value to compare	              |Any string        |
||	        Type	                |STRING	|NO	        |NO |Id of segment type 	      |Any string        |
||	        VarName	                |STRING	|NO	        |NO |JS code as string	              |Any string        |
|Meta	       |Qualifier	        |STRING	|NO	        |YES|Qualifier                      |Equals |\ Not Equals|
||	        Val	                |STRING	|NO	        |NO |Value to compare	              |Any string        |
||	        Type	                |STRING	|NO	        |NO |Id of segment type 	      |Any string        |
|AdBlock       |Type	                |STRING	|NO	        |NO |Id of segment type 	      |Any string        |
||	        Ad Block	        |STRING	|NO	        |NO |Detected or not	       |Detected \| Not Detected |
|URLMask       |Qualifier	        |STRING	|NO	        |YES|Qualifier  	           |Equals \| Not Equals |
||	        Val	                |STRING	|NO	        |NO |Value to compare	              |Any string        |
||	        Type	                |STRING	|NO	        |NO |Id of segment type 	      |Any string        |


<br>**RuleId** <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of parent Rule object <br>

<br>**SegmentType** <br>
_Type:_ STRING <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Type of segment. Can be : UserState | Geo | ArticleAge | Subdomain | HiddenField | Url |  JSVar  | Meta | AdBlock | URLMask <br>

<br>**Id** <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of segment <br>


## Rule

**Example:**
<pre>
        Description:""
        DynamicMeterId:11
        MeterLevelId:2
        Name:"TestDD_DM_Rule"
        Priority:1
        Segments:(10) [{…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}]
        id:27
</pre>

### Child objects:

**Description** <br>
_Type:_ STRING	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Description of rule <br>

<br>**DynamicMeterId** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of parent Dynamic meter <br>


<br>**MeterLevelId** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of meter level  <br>

<br>**Name** <br>
_Type:_ STRING	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Name of rule <br>

<br>**Priority** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Priority of rule <br>

<br>**Segments** <br>
_Type:_ ARRAY	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Array of segments <br>

<br>**Id** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of rule  <br>


## DynamicMeter

**Example:**
<pre>
        Active:true
        Description:""
        Name:"TestDD_DM"
        Rules:(2) [{…}, {…}]
        SiteId:10
        id:11
</pre>

### Child objects:

**Active** <br>
_Type:_ BOOLEN	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ is this dynamic meter active <br>

<br>**Description** <br>
_Type:_ STRING	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Description of dynamic meter <br>

<br>**Name** <br>
_Type:_ STRING	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Name of dynamic meter <br>

<br>**Rules** <br>
_Type:_ ARRAY	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Array of rules <br>

<br>**SiteId** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of current site <br>

<br>**id** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of current dynamic meter <br>


 
## Client

**Example:**
<pre>
        Active:true
        Code:"Newsday"
        Name:"Newsday"
        id:8
</pre>

### Child objects: 

**Active** <br>
_Type:_ BOOLEN	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ is this client active <br>

<br>**Code** <br>
_Type:_ STRING	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ code of this client <br>

<br>**Name** <br>
_Type:_ STRING	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Name of this client <br>

<br>**id** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of this client <br>

 
## Site

**Example:**
<pre>
       Active:true
       Client:{id: 8, Name: "Newsday", Code: "Newsday", …}
       ClientId:8
       RegistrationTypeId:5
       SiteCode:"NSDY"
       id:10
</pre>

### Child objects: 


**Active**  <br>
_Type:_ BOOLEN	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ is this site active <br>

<br>**Client** <br>
_Type:_ OBJECT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Client object <br>

<br>**ClientId** <br>
_Type:_ INT <br>		
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of current client <br>

<br>**RegistrationTypeId** <br>
_Type:_ INT	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Id of site’s registration type <br>

<br>**SiteCode** <br>
_Type:_ STRING	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Code of current site <br>

<br>**id** <br>
_Type:_ INT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of this site <br>


## Settings  <br>
_Type:_ OBJECT	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ This object contains settings of current configuration <br>

**Example:**
<pre>
        ActivationTemplate:null
        Active:true
        CampaignId:70
        Code:"NSDY"
        DefaultMeterLevel:2
        DefaultProduct:null
        DynamicMeterId:11
        LastPublishDate:"2018-04-03T17:23:11+03:00"
        LoginModal:"&lt;div data-mg2-alert="login"&gt;LOGIN &lt;/div&gt;"
        Name:"Test"
        ReturnUrl:null
        Site:{Client: {…}, SiteTheme: {…}, id: 10, SiteCode: "NSDY", Active: true, …}
        UseActivationFlow:false
        UseParentDomain:false
</pre>

### Child objects: 

<br>**ActivationTemplate** <br>
_Type:_ STRING	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ HTML of activation template <br>

<br>**Active** <br>
_Type:_ BOOLEN	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ is this configuration active <br>

<br>**CampaignId** <br>
_Type:_ INT <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Id of campaign. <br>

<br>**Code** <br>
_Type:_ STRING <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Code of configuration <br>

<br>**DefaultMeterLevel** <br>
_Type:_ INT <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of default meter level <br>

<br>**DefaultProduct** <br>
_Type:_ STRING <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Value of default product <br>

<br>**DynamicMeterId** <br>
_Type:_ INT <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ If of dynamic meter <br>

<br>**LastPublishDate** <br>
_Type:_ STRING <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Date of latest publish of current configuration <br>

<br>**LoginModal** <br>
_Type:_ STRING <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ HTML of login modal window <br>

<br>**Name** <br>
_Type:_ STRING <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Name of current configuration <br>

<br>**ReturnUrl** <br>
_Type:_ STRING <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Default return URL value <br>

<br>**Site** <br>
_Type:_ OBJECT <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Site object <br>

<br>**UseActivationFlow** <br>
_Type:_ BOOLEAN <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Is it activation only configuration <br>

<br>**UseParentDomain** <br>
_Type:_ BOOLEAN <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Is cross domain logic turned on <br>


 
## WhitelistSets

_Type:_ ARRAY  <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ array of allowed IP lists <br>

**Example:**
<pre>
        0:
        Active:true
        CodesAreNotRequired:false
        IPs:Array(2)
        0:{id: 1106, WhitelistSetId: 3, IP: "178.124.197.196"}
        1:{id: 1107, WhitelistSetId: 3, IP: "208.67.120.196/32"}
        InfoBoxHtml:"&lt;div data-display-type="info-box" data-width="" tabindex="-1"&gt; &lt;/div&gt;"
        ModalHtml:"&lt;div data-display-type="modal" tabindex="-1" data-width="380"&gt;&lt;/div&gt;"
        Name:"178.124.197.196"
        id:3
        1:{id: 9, Name: "dgjdfhjkdfh", Active: true, ModalHtml: "&lt;div "…}
</pre>


### Details of item of array: 

<br>**Active** <br>
_Type:_ BOOLEN	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ is this allowed IP list active <br>

<br>**CodesAreNotRequired** <br>
_Type:_ BOOLEN	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ is this allowed require codes <br>

<br>**IPs** <br>
_Type:_ ARRAY 	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ array of IP addresses  <br>

_Details of one IP item:_

|Name of property	|Type	|Can be null	|Can be not defined	|Description	|Possible values|
|-----------------------|-------|---------------|-----------------------|---------------|---------------|
|IP                     |STRING	|NO	        |NO	                |IP address 	|Any string     |
|WhitelistSetId	        |INT	|NO	        |NO	            |Id of Allow IP list|Any number     |
|Id	                |INT	|NO	        |NO	                |Id of IP address| Any number   |

<br>**InfoBoxHtml** <br>
_Type:_ STRING  <br>	
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ HTML of info box template <br><br>

**ModalHtml** <br>
_Type:_ STRING 	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ HTML of modal template <br><br>

**Name** <br>
_Type:_ STRING 	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Name of allow IP list set <br><br>

**id** <br>
_Type:_ INT 	 <br>
_Can be null:_ NO <br>
_Can be not defined:_ NO <br>
_Description:_ Id of allow IP list set <br>

 
## Configuration

**Example:**
<pre>
        Campaign:{id: 70, Name: "test", Conversations: {…}}
        DynamicMeter:{Rules: Array(2), id: 11, SiteId: 10, Name: "TestDD_DM", Description: "", …}
        Settings:{EnforceUniqueArticles: false, AccessRules: "{"IsAuthorized":true}", Active: true, Code: "NSDY",                                 
        DefaultMeterLevel: 2, …}
        Site:{Client: {…}, SiteTheme: {…}, id: 10, SiteCode: "NSDY", Active: true, …}
        WhitelistSets:(2) [{…}, {…}]
</pre>

### Child objects:

**Campaign** <br>
_Type:_ OBJECT 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Campaign object <br><br>

**DynamicMeter** <br>
_Type:_ OBJECT 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ DynamicMeter object <br><br>

**Settings** <br>
_Type:_ OBJECT 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Settings object <br><br>

**Site** <br>
_Type:_ OBJECT 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Site object <br><br>

**WhitelistSets** <br>
_Type:_ ARRAY 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ WhitelistSets array <br><br>


## UserProfile  <br>
_Type:_ OBJECT 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Profile of user from 3rd party authentication system <br>

**Example:**
### Auth0:
<pre>
        app_metadata:
                mg2_id:234425
        source:"MG2"
        clientID:"WNSui5Uiq7JrIVDzJ75LPTCx9nV4T0rk"
        created_at:"2017-08-08T02:26:22.464Z"
        email:"sergey_volynec@tut.by"
        email_verified:true
        identities:Array(1)
                0:
                connection:"Username-Password-Authentication"
                isSocial:false
                provider:"auth0"
                user_id:"5989214e5d52fe3707baaa7a"
        mg2_id:234425
        name:"sergey_volynec@tut.by"
        nickname:"mktestregister@test.com"
        picture:"https://s.gravatar.com/avatar/6e2c5969a4c7aa2e212b5fdefbf58cef?                
        s=480&r=pg&d=https%3A%2F%2Fcdn.auth0.com%2Favatars%2Fse.png"
        source:"MG2"
        sub:"auth0|5989214e5d52fe3707baaa7a"
        updated_at:"2018-03-29T08:21:58.223Z"
        user_id:"auth0|5989214e5d52fe3707baaa7a"
        user_metadata:
                date_of_birth:""
                gender:""
                mg2:
                      has_subscription:false
        zip_code:""
</pre>


### Janrain: 

<pre>
        null
</pre>
													
### MG2: 
<pre>
        null
</pre>	
												
### Custom: 
<pre>
        DisplayName:"TESTTSET123@MAILINATOR.COM"
        MasterId:"bc76c14b05a5f9ef734dc50152e48aa2"
</pre>

### Details:

This object plugin is returned from 3rd party system and storing in Local Storage. 
Structure of auth0 profile: https://auth0.com/docs/user-profile/user-profile-structure

For Janrain and MG2 authentication systems plugin is not storing profile of user. 
For Custom authentication system plugin can store any custom data.<br>


**UserData** <br>
_Type:_ OBJECT 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Profile of user from account services <br>


**Example:**
<pre>
        AuthSystem:"Auth0"
        DigitalAccess:
                AccessLevel:
                        AccessLevelCode:"Premium"
                        AccessLevelDescription:"Premium"
                        AccessLevelId:1
                        IsPremium:true
                        IsPurchase:false
                        IsUpgrade:false
                Errors:null
                IsAuthorized:true
                ProductURL:null
                Subscription:
                        AccountNumber:"93960023"
                        BillingAddress:""
                        BillingCity:"SOUTHAMPTON"
                        BillingCycle:""
                        BillingMethod:""
                        BillingState:"PA"
                        BillingZipCode:"18966"
                        CCExpiremm:""
                        CCExpireyyyy:""
                        CCLast4:""
                        CCName:""
                        CCType:""
                        CompanionAccountNumber:""
                        CountryCode:""
                        CurrentBalance:0
                        CurrentRate:""
                        CustomSettings:{}
                        DatePaidThru:"0001-01-01T00:00:00"
                        DateStop:"2018-04-06T04:22:11"
                        EEAccess:false
                        FirstName:"LYNN"
                        HouseHoldSubscriptionLevel:2
                        HouseNum:""
                        IsEZPay:false
                        LastBillAmount:0
                        LastName:"SMALL"
                        LastPaymentAmount:0
                        LastPaymentDate:"0001-01-01T00:00:00"
                        LoadStatus:1
                        LoginName:""
                        Loyalty_Level:""
                        Mailsub_Flag:false
                        NewspaperPublication:{PaperCode: "", NewspaperPaperCode: "", NewspaperId: 0, Name: "", NPSettings: {…}, …}
                        PaperCode:"1"
                        PlanCode:""
                        PlanDescription:"The Philadelphia Inquirer"
                        PromoCredit:null
                        PromoSource:""
                        RateCode:""
                        RedeliveryFlag:""
                        RegistrationId:0
                        Route:""
                        ServiceTypeCode:""
                        ServiceTypeName:""
                        SmartOfferSegment:"NonDigHH25"
                        StartDate:""
                        StopReason:""
                        StreetName:""
                        StreetSuffix:""
                        Sub3Code:""
                        SubscriberMasterId:0
                        SubscriberNumber:""
                        SubscriberStatus:"L"
                        SubscriptionLevel:99
                        SubscriptionType:0
                        WeeklyRate:0
                        Zip:""
                        Zip4:""
                        Zip5:""
                        accttype:""
                        b_company_name:""
                        b_phone_ac:"215"
                        b_phone_ex:"322"
                        b_phone_ext:"4151"
                        baddress1:"125 SHELLEY RD"
                        baddress2:""
                        company_name:""
                        dadd1:""
                        daddress2:""
                        dcity:""
                        district:""
                        dstate:""
                        eBillEmail:""
                        eBill_Flag:false
                        email:""
                        phone_ac:""
                        phone_ex:""
                        phone_ext:""
                        ssDate_Last_Renewal_Sent:"0001-01-01T00:00:00"
                Success:true
                SuccessCode:null
        IgmContent:null
        IgmRegID:null
        MasterId:"auth0|5989214e5d52fe3707baaa7a"
        Subscriptions:Array(1)
                0:
                        AccountId:"93960023"
                        Address1:"125 SHELLEY RD"
                        Address2:""
                        City:"SOUTHAMPTON"
                        EmailAddress:""
                        ExpirationDate:"4/6/2018 4:22:11 AM"
                        EzPayFlag:"N"
                        FirstName:"LYNN"
                        LastName:"SMALL"
                        PaperCode:"1"
                        PhoneNumber:"2153224151"
                        PlanDescription:null
                        PostalCode:"18966"
                        ProductDescription:"The Philadelphia Inquirer"
                        PublicationName:"The Philadelphia Inquirer"
                        SmartOfferSegment:"NonDigHH25"
                        StartDate:""
                        State:"PA"
                        SubscriberMasterId:218673
                        SubscriberStatus:"L"
                        SubscriptionLevel:99
                        SubscriptionLevelHousehold:2
        UserToken:null
</pre>

### Child objects:

**AuthSystem** <br>
_Type:_ STRING  <br>	
_Can be null:_ YES <br>
_Can be not defined:_ YES <br>
_Description:_ Type of authentication system. <br> 
_Possible values:_ MG2  | Auth0 |  Janrain | Custom <br><br>

**DigitalAccess**  <br>
_Type:_ OBJECT | STRING  <br>	
_Can be null:_ YES <br>
_Can be not defined:_ YES <br>
_Description:_ Object contains response from DigitalAccess endpoint of Account services API.   <br>

**Examples:**
<pre>
        DigitalAccess:
                AccessLevel:
                        AccessLevelCode:"Premium"
                        AccessLevelDescription:"Premium"
                        AccessLevelId:1
                        IsPremium:true
                        IsPurchase:false
                        IsUpgrade:false
                Errors:null
                IsAuthorized:true
                ProductURL:null
                Subscription:
                        AccountNumber:"93960023"
                        BillingAddress:""
                        BillingCity:"SOUTHAMPTON"
                        BillingCycle:""
                        BillingMethod:""
                        BillingState:"PA"
                        BillingZipCode:"18966"
                        CCExpiremm:""
                        CCExpireyyyy:""
                        CCLast4:""
                        CCName:""
                        CCType:""
                        CompanionAccountNumber:""
                        CountryCode:""
                        CurrentBalance:0
                        CurrentRate:""
                        CustomSettings:{}
                        DatePaidThru:"0001-01-01T00:00:00"
                        DateStop:"2018-04-06T04:22:11"
                        EEAccess:false
                        FirstName:"LYNN"
                        HouseHoldSubscriptionLevel:2
                        HouseNum:""
                        IsEZPay:false
                        LastBillAmount:0
                        LastName:"SMALL"
                        LastPaymentAmount:0
                        LastPaymentDate:"0001-01-01T00:00:00"
                        LoadStatus:1
                        LoginName:""
                        Loyalty_Level:""
                        Mailsub_Flag:false
                        NewspaperPublication:{PaperCode: "", NewspaperPaperCode: "", NewspaperId: 0, Name: "", NPSettings: {…}, …}
                        PaperCode:"1"
                        PlanCode:""
                        PlanDescription:"The Philadelphia Inquirer"
                        PromoCredit:null
                        PromoSource:""
                        RateCode:""
                        RedeliveryFlag:""
                        RegistrationId:0
                        Route:""
                        ServiceTypeCode:""
                        ServiceTypeName:""
                        SmartOfferSegment:"NonDigHH25"
                        StartDate:""
                        StopReason:""
                        StreetName:""
                        StreetSuffix:""
                        Sub3Code:""
                        SubscriberMasterId:0
                        SubscriberNumber:""
                        SubscriberStatus:"L"
                        SubscriptionLevel:99
                        SubscriptionType:0
                        WeeklyRate:0
                        Zip:""
                        Zip4:""
                        Zip5:""
                        accttype:""
                        b_company_name:""
                        b_phone_ac:"215"
                        b_phone_ex:"322"
                        b_phone_ext:"4151"
                        baddress1:"125 SHELLEY RD"
                        baddress2:""
                        company_name:""
                        dadd1:""
                        daddress2:""
                        dcity:""
                        district:""
                        dstate:""
                        eBillEmail:""
                        eBill_Flag:false
                        email:""
                        phone_ac:""
                        phone_ex:""
                        phone_ext:""
                        ssDate_Last_Renewal_Sent:"0001-01-01T00:00:00"
                Success:true
                SuccessCode:null
</pre>

<pre>
        DigitalAccess:"{"Errors":[{"Message":"There is no product access record that matches product WebAccessCCT and master id 176551","Code":400}],"StatusCode":400,"Result":null}"
</pre>

### **IMPORTANT NOTE: Plugin is providing data from account services as it is. We can’t guarantee account services’ response to be stable.  So check please that property or object is defined before using it in your code**<br>


**IgmContent** <br>
_Type:_ STRING 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Value of cookie for supporting SSO (for MG2 authentication system) <br><br>


**IgmRegID** <br>
_Type:_ STRING 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ Value of cookie for supporting SSO (for MG2 authentication system) <br><br>


**MasterId** <br>
_Type:_ STRING 	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ customer registration id <br><br>


**Subscriptions** <br>
_Type:_ ARRAY	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ NO <br>
_Description:_ array of subscription objects <br>

**Example of structure:**
<pre>
        Subscriptions:Array(2)
                0:
                        AccountId:"109119837"
                        Address1:"16 RAWLINS ST"
                        Address2:""
                        City:"BERLIN"
                        EmailAddress:""
                        ExpirationDate:"11/16/2014 12:00:00 AM"
                        EzPayFlag:"N"
                        FirstName:"MARY ANN"
                        LastName:"RUGGERIO"
                        PaperCode:"1"
                        PhoneNumber:"6094175638"
                        PlanDescription:null
                        PostalCode:"08009"
                        ProductDescription:"The Philadelphia Inquirer"
                        PublicationName:"The Philadelphia Inquirer"
                        SmartOfferSegment:""
                        StartDate:""
                        State:"NJ"
                        SubscriberMasterId:1217442
                        SubscriberStatus:"S"
                        SubscriptionLevel:99
                        SubscriptionLevelHousehold:99
                1:{AccountId: "112192163", SubscriberMasterId: 1379259, SubscriberStatus: "S", StartDate: "", ExpirationDate: "10/19/2014 12:00:00 AM", …}
                length:2
</pre>

### **IMPORTANT NOTE: Plugin is providing data from account services as it is. We can’t guarantee account services’ response to be stable.  So check please that property or object is defined before using it in your code** <br>


**UserToken** <br>
_Type:_ STRING	 <br>
_Can be null:_ YES <br>
_Can be not defined:_ YES <br>
_Description:_ Authentication token of user. <br>
